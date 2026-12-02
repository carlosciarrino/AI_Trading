# RAPPORTO 08.19 — CONTROLLO CICLO OPERATIVO (AVVIA/SPEGNI/RESET/EMERGENZA/STATO)

**Data**: 2026-12-01
**Tipo**: Implementazione e test. Modifiche al codice della candidata.
**Repository di lavoro**: `/home/carlo/Progetti/AI_Trading_candidate/` (sola lettura per audit su originale)
**Rapporto salvato in**: `/home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0819_CONTROLLO_CICLO_OPERATIVO.md`

---

## 1. OBIETTIVO

Implementare un sistema di controllo ciclo operativo (incarico 08.19) che permetta di avviare, spegnere, resettare e mettere in emergenza l'intero sistema AI Trading dalla candidata, con stato persistente in `stato.json`, comandi da shell e da dashboard web, e test automatizzati di regressione.

---

## 2. COMPONENTI MODIFICATI O CREATI

### 2.1 Nuovi file

| File | Funzione |
|------|----------|
| `controllo_ciclo/gestisci_ciclo.sh` | Script centrale: AVVIA, SPEGNI, RESET, EMERGENZA, STATO |
| `controllo_ciclo/stato.json` | Stato generale del sistema (OFF, STARTING, ACTIVE, MAINTENANCE, STOPPING, ERROR) |
| `controllo_ciclo/lock.pid` | Lock file per prevenire operazioni concorrenti |
| `test_simulato/agente_simulato.py` | Agente fittizio per test di simulazione |
| `test_simulato/start_test_all.sh` | Avvio agenti simulati in tmux (via `AI_TRADING_START_SCRIPT`) |
| `test_simulato/test_ciclo_operativo.py` | 12 test automatizzati di regressione |

### 2.2 File modificati

| File | Modifica |
|------|----------|
| `web_app.py` | Endpoint `/api/system/start\|stop\|reset\|emergency\|status`, stato in home page, pulsanti controllo globale |
| `start_all.sh` | Percorso aggiornato alla candidata |

---

## 3. IMPLEMENTAZIONE `gestisci_ciclo.sh`

### Comandi supportati

| Comando | Funzione | Stato finale |
|---------|----------|--------------|
| `AVVIA` | Avvia componenti essenziali, esegue `start_all.sh`, verifica componenti | ACTIVE |
| `SPEGNI` | Ferma supervisor, agenti, ai_workforce, web_app; pulizia orfani; stato OFF | OFF |
| `RESET` | SPEGNI + attesa + AVVIA; stato OFF → ACTIVE | ACTIVE |
| `EMERGENZA` | Arresto immediato tutti i componenti; stato OFF | OFF |
| `STATO` | Mostra stato generale, componenti, sessioni tmux | (lettura) |

### Caratteristiche

- **Lock file**: previene operazioni concorrenti su `stato.json`
- **Rilevamento processi ristretto**: solo `python3.*AI_Trading_candidate` (esclude editor, language server)
- **Pulizia orfani**: `kill -KILL` diretto su processi sopravvissuti a `tmux kill-session`; esclusione del PID genitore (`$PPID`) per evitare di uccidere il chiamante
- **Stato persistente**: scritto in `stato.json` via Python (JSON sicuro)
- **Variabile d'ambiente**: `AI_TRADING_START_SCRIPT` per percorso dello script di avvio (default: `start_all.sh`)

---

## 4. TEST AUTOMATIZZATI (`test_ciclo_operativo.py`)

### 12 test, tutti PASS

| # | Test | Risultato |
|---|------|-----------|
| 1 | Avvio da sistema spento | PASS |
| 2 | Secondo avvio senza duplicati | PASS |
| 3 | Spegnimento completo | PASS |
| 4 | Spegnimento con dashboard chiusa | PASS |
| 5 | Spegnimento con web app non disponibile | PASS |
| 6 | Reset completo | PASS |
| 7 | Arresto componente durante funzionamento | PASS |
| 8 | Rilevamento processi residui | PASS |
| 9 | Nessun riavvio automatico | PASS |
| 10 | Ripetizione cicli avvia/spegni/reset | PASS |
| 11 | Persistenza stato generale | PASS |
| 12 | Assenza interferenze esterni | PASS |

**Totale: 12/12 PASS, 0 FAIL, 0 ERROR**

### Esecuzione

```
/home/carlo/AI_Trading_Agents/venv/bin/python3 test_simulato/test_ciclo_operativo.py
```

Ogni test chiama `pulizia_iniziale()` (`tmux kill-server` + reset `stato.json` a OFF) per isolamento completo.

---

## 5. PROBLEMI RISOLTI DURANTE LO SVILUPPO

| Problema | Causa | Soluzione |
|----------|-------|-----------|
| SPEGNI hang via `subprocess.run` | `stdin=subprocess.DEVNULL` fa hangare `tmux kill-session` | Rimosso `stdin=DEVNULL`, stdin ereditato |
| SPEGNI uccide il processo chiamante | `ps \| grep python3.*AI_Trading_candidate` include il PID del test Python | Esclusione di `$PPID` da `pids_orfani` e `lista_processi_progetto` |
| Test 2 dipendeva da stato di test 1 | "Sistema già attivo dal test precedente" | Test 2 ora chiama `pulizia_iniziale()` + AVVIA prima del check duplicati |
| `conta_processi_simulati` conta il test stesso | `ps` include il processo Python del test | Esclusione di `os.getpid()` dal conteggio |
| Pipe deadlock su output verboso | `capture_output=True` riempie il pipe | Output ereditato (stdout/stderr al terminale) |
| Orphan cleanup con TERM + KILL + wait | `wait()` può hangare su processi zombie | `kill -KILL` diretto, nessun `wait`, sleep ridotto a 1s |

---

## 6. INTEGRAZIONE WEB APP

`web_app.py` espone endpoint REST:

| Endpoint | Metodo | Funzione |
|----------|--------|----------|
| `/api/system/start` | POST | Esegue `gestisci_ciclo.sh AVVIA` |
| `/api/system/stop` | POST | Esegue `gestisci_ciclo.sh SPEGNI` |
| `/api/system/reset` | POST | Esegue `gestisci_ciclo.sh RESET` |
| `/api/system/emergency` | POST | Esegue `gestisci_ciclo.sh EMERGENZA` |
| `/api/system/status` | GET | Legge `stato.json` |

La home page mostra il stato generale e pulsanti di controllo globale.

---

## 7. LIMITAZIONI E NOTA

- I test usano agenti simulati (`agente_simulato.py`), non componenti reali di trading
- Nessun accesso a MT4 reale, nessuna operazione finanziaria
- La candidata rimane NON promossa (decisione del proprietario)
- Il repository originale `/home/carlo/AI_Trading/` non è stato modificato

---

## 8. CONCLUSIONE

Il sistema di controllo ciclo operativo è implementato e verificato. Tutti i 12 test automatizzati passano. Il sistema può essere avviato, spento, resettato e messo in emergenza sia da shell che da dashboard web, con stato persistente e protezione contro operazioni concorrenti.

**Prossimo aggiornamento**: PIANO_GENERALE v1.18 con sezione 08.19.