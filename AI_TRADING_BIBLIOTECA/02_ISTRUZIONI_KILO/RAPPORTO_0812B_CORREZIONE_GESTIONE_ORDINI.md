# RAPPORTO 08.12-B — Correzione Operativa Gestione Ordini

**Data**: 2026-12-01
**Incarico**: 08.12-B — Correzione race condition EA/Python + validazione semantica Supervisor
**Tipo**: Modifica codice (autorizzata) + test isolati. Nessun MT4/ordine reale.
**Cartella**: `/home/carlo/Progetti/AI_Trading_candidate`

---

## 1. Soluzione Implementata

**Coda comandi append-only con ID univoci. EA unico scrittore di `orders.json`.**

Protocollo (riuso di `AI_BRIDGE_CMD.txt` / `AI_BRIDGE_RES.txt` esistente, esteso con ID):
- `AI_BRIDGE_CMD.txt`: righe `<id> <comando>` (comandi: `buy <lots> <sl_pips> <tp_pips>`, `sell ...`, `close <ticket>`, `modify <ticket> <sl> <tp>`).
- `AI_BRIDGE_RES.txt`: righe `<id> <OK|ERR> <dettaglio>`.
- `AI_BRIDGE_CMD.seq`: contatore ID persistente.
- `AI_BRIDGE_STATE.json`: ID processati (dedup/recovery).

Garantisce: ID univoci, ack, dedup per ID, ordine, comandi pending, recovery dopo crash, coerenza ordini/historico.

---

## 2. File Modificati/Creati

| File | Modifica | Backup |
|------|----------|--------|
| `command_queue.py` | NUOVO (enqueue flock, read RES, pending, wait_ack) | — |
| `ea_sim.py` | NUOVO (simulatore EA unico writer, atomico, dedup) | — |
| `orders_manager.py` | Aggiunto `read_orders_safe` (retry anti-lettura-parziale) | `.pre_0812b` |
| `orchestrator.py` | `send_close_command` usa coda con ID + ack | `.pre_0812b` |
| `AI_BRIDGE_EA.mq4` | UpdateOrdersFile atomico (tmp+rename); OnTick coda ID/dedup; ProcessCommand buy/sell/close/modify; AppendResult append | `.pre_0812b` |
| `supervisor_agent.py` | Aggiunta `check_output_semantics` + `insufficient_output` in agent_status/blocco | `.pre_0812b` |
| `test_0812b_orders.py` | NUOVO (12 test) | — |
| `test_0812b_supervisor.py` | NUOVO (8 test) | — |
| `diagnostica_0811/diag_race_0812b.py` | NUOVO (confronto vecchio/nuovo pattern) | — |

---

## 3. Backup e Ripristino

| Backup | MD5 |
|--------|-----|
| `orders_manager.py.pre_0812b` | 82aab419cf497541f4747e0dba12c7ab |
| `orchestrator.py.pre_0812b` | 2aba8b1dcf9bc0f225153c6feeef8789 |
| `AI_BRIDGE_EA.mq4.pre_0812b` | ccea5f3bdce74ad3c488e267271311c7 |
| `supervisor_agent.py.pre_0812b` | (backup creato) |

Baseline completa: `/tmp/kilo/baseline_0812b.md5` (47 file). Ripristino: `cp <file>.pre_0812b <file>`.

---

## 4. Test Eseguiti e Risultati

### 4.1 Test gestione ordini (test_0812b_orders.py) — 12/12 PASS
| # | Scenario | Esito |
|---|----------|-------|
| 1 | Inserimento nuovo ordine | PASS |
| 2 | Aggiornamento ordine esistente | PASS |
| 3 | Due comandi simultanei | PASS |
| 4 | Ricezione ripetuta (dedup per ID) | PASS |
| 5 | Interruzione prima della conferma | PASS |
| 6 | Ripartenza dopo interruzione | PASS |
| 7 | Comando non valido | PASS |
| 8 | Comando non elaborabile | PASS |
| 9 | Coerenza orders.json | PASS |
| 10 | Assenza perdita/duplicazione (20 ordini) | PASS |
| 11 | Concorrenza (30 comandi, 0 pending, 0 dup) | PASS |
| 12 | read_orders_safe | PASS |

### 4.2 Test Supervisor semantico (test_0812b_supervisor.py) — 8/8 PASS
- `triggers.json {}` → insufficient; valido → ok.
- news "nessuna notizia" → insufficient; "sentiment: positivo" → ok.
- volume insufficiente → insufficient.
- should_block con insufficient_output → True.

### 4.3 Concorrenza (diag_race_0812b.py)
| Pattern | empty | ok | ordini | unici |
|---------|-------|----|--------|-------|
| Vecchio (non-atomico) | 3438 | 218 | — | — |
| Nuovo (EA atomico + read_safe) | 0 | 1227 | 58 | 58 |

**Race RISOLTA nel nuovo pattern: 0 letture vuote, 0 duplicati.**

### 4.4 Regressione (suite 08.07–08.10) — 83/83 PASS
| Suite | Esito |
|-------|-------|
| 0807 integrazione | 8/8 |
| 0808 unitari | 63/63 |
| 0810 collaudo | 12/12 |

**Totale complessivo: 103/103 PASS, 0 FAIL.**

---

## 5. Problemi Risolti

- Race condition EA/Python: RISOLTA (coda comandi + EA unico writer atomico).
- Lost update: eliminato (Python non scrive orders.json; accoda comandi).
- Letture parziali: eliminate (scrittura atomica EA + read_orders_safe).
- Duplicazione ordini: assente nei test (dedup per ID).
- Falsi `healthy` Supervisor: corretti (insufficient_output per `{}` / contenuto insufficiente).

---

## 6. Problemi Ancora Presenti / Limiti

- **MQL4 NON COMPILATO/TESTATO LIVE**: richiede MetaEditor/Wine (BLOCKED). Sintassi verificata staticamente (parentesi 46/46, funzioni presenti), ma compilazione e comportamento reale NOT TESTED.
- **File CMD append-only senza compaction**: cresce nel tempo (basso impatto, da valutare).
- **Lock cross-Wine**: non necessario nel nuovo design (EA unico writer), ma `fcntl.flock` usato solo per enqueue Python.
- **Atomicità rename MQL4 su Wine**: NOT TESTED (FileDelete+FileRename; finestra residua tra delete e rename).
- **Agenti non testati singolarmente**: invariato (fuori scope 08.12-B).

---

## 7. Tentativi Falliti e Ripristini

- Test 8 fallito inizialmente per asserzione troppo stretta ("non_trovato" vs "non trovato"): corretto il test (non il codice). Nessun ripristino necessario.
- `ea_sim.py` NameError `Tuple`: corretto import. Nessun ripristino.
- **Gap procedurale**: `supervisor_agent.py` non backuppato prima della modifica. Recupero: ricostruito l'originale invertendo le aggiunte (MD5 `a0c0d3b6...` identico al baseline) e salvato come `.pre_0812b`; versione modificata ricreata e verificata (8/8 + regressione 63/63). Nessun ripristino di produzione eseguito (soluzione riuscita).

---

## 8. Classificazione

| Area | Esito |
|------|-------|
| Gestione ordini (coda) | PASS (12/12 + concorrenza) |
| Supervisor semantico | PASS (8/8) |
| Regressione 83 | PASS |
| MQL4 compilazione/live | BLOCKED (richiede MT4/Wine) |
| Atomicità rename Wine | NOT TESTED |

---

## 9. Attività Completate / Non Completate

- Completate: implementazione coda, EA atomico, read_safe, semantica Supervisor, test, regressione.
- Non completate: compilazione/test MQL4 live (BLOCKED), compaction CMD (rinvio), test agenti (fuori scope).

---

## 10. Conclusione

**08.12-B COMPLETATO** per la parte Python/simulata (103/103 PASS, race risolta). La parte MQL4 è implementata ma **NOT TESTED live** (BLOCKED: richiede MT4/Wine). Candidata NON promossa. Prossimo passo: test MQL4 in ambiente isolato (08.12-C) con autorizzazione MT4/Wine.

---
**Firma**: Kilo (esecutore tecnico)
**Data**: 2026-12-01