# AUDIT 08.11 — Race Condition EA/Python su orders.json

**Data**: 2026-12-01
**Incarico**: 08.11 — Audit diagnostico (FASE B)
**Tipo**: SOLA LETTURA + simulazione su file temporanei. Nessun lock implementato.

---

## 1. Punti di Lettura/Scrittura di orders.json

| Componente | File:riga | Operazione | Modalità | Lock |
|------------|-----------|------------|----------|------|
| `AI_BRIDGE_EA.mq4` | 77 | SCRITTURA | `FILE_WRITE` (truncate, non atomico) | NESSUNO |
| `AI_BRIDGE_EA.mq4` | 257,270,284 | SCRITTURA (timer 5s) | `FILE_WRITE` | NESSUNO |
| `orders_manager.py` | 43 | SCRITTURA | tempfile + `os.replace` (atomico) | NESSUNO |
| `orders_manager.py` | 32 | LETTURA | `open().read()` | NESSUNO |
| `orchestrator.py` | 79,176,381 | LETTURA | `open()` diretto | NESSUNO |
| `risk_manager.py` | 100 | LETTURA | `open()` diretto | NESSUNO |
| `supervisor_agent.py` | 358,385 | LETTURA | `open()` diretto | NESSUNO |
| `reflection_agent.py` | 129 | LETTURA | `open()` diretto (path MT4) | NESSUNO |
| `web_app.py` | 417 | LETTURA | `open()` diretto | NESSUNO |
| `replay/replay_bridge.py` | 109,118,172,174 | LETTURA/SCRITTURA | via OrdersManager (atomico) | NESSUNO |
| `backtest_sim/sim_bridge.py` | 137,139 | LETTURA/SCRITTURA | via OrdersManager (atomico) | NESSUNO |
| `nzt_agent.py` | 28,45 | LETTURA | `BASE/data/orders.json` (path DIVERSO) | NESSUNO |
| `kronos_agent.py` | 19 | LETTURA | `BASE/data/orders.json` (path DIVERSO) | NESSUNO |

---

## 2. Problema Dimostrato

**Due writer senza lock**:
- EA: `FileOpen(FILE_WRITE)` tronca e riscrive ogni 5s (non atomico).
- Python: `orders_manager` scrive atomico (temp+rename) ma senza lock.

**Conseguenze**:
1. **Lost update**: EA riscrive i suoi ordini e sovrascrive le modifiche Python (o viceversa).
2. **Lettura parziale/vuota**: Python legge mentre EA tronca → file vuoto/incompleto.
3. **Corruzione**: crash EA durante scrittura → file troncato.
4. **Duplicazione**: se Python legge prima della scrittura EA e reinserisce ordini già presenti.

---

## 3. Scenari Verificati (diagnostica_0811/diag_race_0811.py)

### Scenario 1 — Lost Update
- EA scrive 2 ordini (ticket 1,2).
- Python legge (2), aggiunge ticket 3, riscrive (3).
- EA riscrive (timer) con i suoi 2 ordini.
- **Risultato**: ordini finali = 2, ticket 3 PERSO. **Lost update dimostrato.**

### Scenario 2 — Lettura durante scrittura non-atomica
- Writer EA-like e reader Python in thread concorrenti per 1s.
- **Risultato**: 928 letture VUOTE, 284 corrette (su 1212).
- **Esito**: Python legge file vuoto/parziale durante la scrittura EA. Rischio confermato.

---

## 4. Rischio Concreto

- **Perdita ordini**: un ordine aperto da Python può sparire alla successiva scrittura EA.
- **Duplicati**: ordini già esistenti reinseriti.
- **Decisioni errate**: `count_open_orders()`=0 per lettura vuota → rischio aperture duplicate.
- **Perdita storico**: ordini chiusi persi in caso di race.
- **Frequenza**: EA scrive ogni 5s → finestra di race ampia in produzione.

---

## 5. Soluzioni Tecniche Possibili

### Soluzione A — Lock inter-processo (`fcntl.flock`)
- **Vantaggi**: serializza accessi EA↔Python; standard Unix; basso overhead.
- **Svantaggi**: richiede modifica MQL4 (FileOpen con lock non supportato nativamente in MT4) + Python; coordinamento non banale; test su Wine.
- **Modifiche**: `orders_manager.read_orders/write_orders` con `flock`; EA deve rispettare lock (difficile in MQL4).

### Soluzione B — Lock file separato (sentinel)
- **Vantaggi**: EA può creare/leggere lock file; più semplice in MQL4.
- **Svantaggi**: lock file può restare stale (crash); serve timeout/recovery.
- **Modifiche**: nuovo `orders.lock`; EA e Python acquisiscono/rilasciano.

### Soluzione C — Single writer (solo EA scrive, Python legge)
- **Vantaggi**: elimina lost update; Python non scrive più orders.json.
- **Svantaggi**: Python non può aggiungere ordini (cambio architetturale); richiede che EA gestisca tutto.
- **Modifiche**: refactor Python per non scrivere; EA unico writer.

### Soluzione D — Coda comandi (già parziale: AI_BRIDGE_CMD.txt)
- **Vantaggi**: Python scrive comandi, EA esegue e aggiorna; disaccoppiamento.
- **Svantaggi**: richiede che EA processi coda; latenza; refactor.
- **Modifiche**: estendere protocollo comandi.

---

## 6. Raccomandazione Tecnica (NON applicata)

Soluzione **B (lock file separato)** come compromesso: implementabile sia in MQL4 che Python, con timeout e recovery. In alternativa **D (coda comandi)** se si vuole eliminare la scrittura Python su orders.json.

**Richiede autorizzazione architetturale e modifica MQL4/Python. Non applicata in 08.11.**

---

## 7. Classificazione

- **Gravità**: ALTA.
- **Stato**: FAIL (race condition dimostrata).
- **Impatto**: perdita/duplicazione ordini, decisioni errate.
- **Prove**: diagnostica_0811/diag_race_0811.py (Scenario 1 e 2).
- **Autorizzazione necessaria**: Sì (modifica architetturale + MQL4).

---
**Firma**: Kilo (esecutore tecnico)