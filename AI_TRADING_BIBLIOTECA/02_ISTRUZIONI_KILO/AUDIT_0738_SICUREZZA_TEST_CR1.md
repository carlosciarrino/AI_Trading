# AUDIT_0738_SICUREZZA_TEST_CR1

## Verifica sicurezza test T1-T9 (nessun effetto su storici/esterni)

Sandbox: `/home/carlo/Progetti/AI_Trading_sandbox`
Vincoli rispettati: nessun file di progetto modificato/creato (solo il presente rapporto), nessun agente/processo eseguito, nessun MT4/EA/Orchestrator/Supervisor/start_all, nessun ordine/commit/installazione, nessun accesso all'originale.

---

## 1. T1 — FUNZIONI AGENTI E SCRITTURE

| Agente | Funzione | File letti | File scritti | HTTP | Ordini |
|--------|----------|-----------|--------------|------|--------|
| news_agent | `save_context()` r.74-98 | — | `CONTEXT_PATH` r.79,92 (B1→B3) | SÌ `requests.get` investing r.40 | NO |
| cycle_agent | `analyze_cycles()` r.6-21 | — | `CYCLES_PATH` r.15 (B1→B3) | SÌ `yf.download` r.8 | NO |
| technical_agent | `process()` r.174-208 | `VOLUME_JSON` MT4 r.20 | `CONTEXT_PATH` r.189 (B2→B3) | SÌ `yf.download` r.176 | NO |
| volume_agent | `process()` r.65-103 | `VOLUME_JSON` MT4 r.27, `HISTORY_PATH` r.12 | `CONTEXT_PATH` r.68,94; `HISTORY_PATH` r.21 (B2→B3) | NO | NO |
| social_agent | `save_context()` r.82-112 | `HISTORY_PATH` r.55 | `CONTEXT_PATH` r.104; `HISTORY_PATH` r.65 (B2→B3) | SÌ `requests.get` google news r.20 | NO |
| event_risk | `main()` r.57-86 | — | `OUTPUT_JSON` r.83 (B2→B3) | SÌ `requests.get` forexfactory r.15 | NO |

Nessuna funzione T1 invia ordini (nessun accesso a `AI_BRIDGE_CMD.txt`). HTTP solo read-only.

---

## 2. T2 — get_signal() SOLA LETTURA

`orchestrator.get_signal()` r.307-430:
- **File letti:** news_context r.310, social_context r.321, cycles_context r.332, volume_context r.354, trading_memory r.365, orders.json MT4 r.382.
- **File scritti:** NESSUNO (solo `print`).
- **HTTP:** NESSUNO.
- **Ordini:** NESSUNO.
- **Conferma:** funzione di sola lettura.

---

## 3. T3 — trigger_engine.main() SCRITTURE

`trigger_engine.main()` r.169-185 → `check_conditions()` r.94-167:
- **File letti:** `TECH_CONTEXT` r.98, `VOLUME_JSON` MT4 r.46, `VOLUME_HISTORY_FILE` r.57.
- **File scritti:** `VOLUME_HISTORY_FILE` r.63 (B3/volume_history.json), `OUTPUT_JSON` r.181 (B3/triggers.json).
- **HTTP:** SÌ `yf.download` r.77,129 (read-only).
- **Ordini:** NESSUNO.
- **Isolamento:** `TRIGGER_VOLUME_JSON` = temp; B3 temp; no loop.

---

## 4. T4 — process_pending() SCRITTURE

`reflection_agent.process_pending()` r.109-186:
- **File letti:** `DECISION_LOG` r.67,115; `ORDERS_PATH` MT4 r.128; `MEMORY_PATH` r.43 (load_memory); `/proc/meminfo` r.26 (check_ram).
- **File scritti:** `MEMORY_PATH` r.60 (trading_memory.md) **solo se `generated>0`** (r.182).
- **HTTP:** NESSUNO (`ask_reflection` deterministico r.80-106, no LLM).
- **Ordini:** NESSUNO.
- **Sovrascrittura storica:** condizionata a nuovi ordini chiusi; senza nuovi closed → nessuna scrittura.

---

## 5. T5-T8 — SOLA LETTURA

| ID | Operazione | Scritture | HTTP | Ordini |
|----|-----------|-----------|------|--------|
| T5 | md5sum storici | NESSUNA | NO | NO |
| T6 | grep start_all/supervisor | NESSUNA | NO | NO |
| T7 | grep path residui | NESSUNA | NO | NO |
| T8 | `ls config.json` + `load_config()` (non main) | NESSUNA (load_config legge e ritorna dict) | NO | NO |

Conferma: T5-T8 di sola lettura.

---

## 6. T9 — FUNZIONI E EFFETTI

`get_signal()` + `check_triggers()` + `get_ema_volume_signal()`:
- `get_signal()`: sola lettura (vedi §2).
- `check_triggers()` r.145-171: legge `triggers.json` B3; nessuna scrittura; no HTTP; no ordini.
- `get_ema_volume_signal()` r.207-304: legge `triggers.json` B3, `technical_context` B3, `social_context` B3; `yf.download` r.236 (HTTP read-only); **nessuna scrittura file** (solo `global _EMA_VOL_LAST_TIME` in memoria); no ordini.
- **Effetto collaterale:** nessuno su file/esterni. L'invio ordini è solo in `main()` r.904 (`AI_BRIDGE_CMD.txt`), **mai** chiamato in T9.
- **Conferma:** T9 sicuro se non si chiama `main()`.

---

## 7. SICUREZZA PER TEST (riepilio)

| ID | File letti | File scritti | HTTP | Accessi esterni | Ordini | Isolamento |
|----|-----------|--------------|------|-----------------|--------|------------|
| T1 | MT4 volume_data | B3 context/history/event | SÌ read-only | investing/google/forexfactory/yfinance | NO | clone B3 temp, 1 call/funzione, no loop |
| T2 | B3 context, MT4 orders | — | NO | — | NO | funzione pura |
| T3 | B3 tech, MT4 volume, B3 hist | B3 volume_history, triggers | SÌ read-only | yfinance | NO | TRIGGER_VOLUME_JSON temp, B3 temp |
| T4 | B3 decision_log, MT4 orders, B3 memory | B3 memory (cond) | NO | — | NO | B3 temp, backup memory |
| T5 | storici | — | NO | — | NO | hashing |
| T6 | start_all/supervisor | — | NO | — | NO | lettura |
| T7 | *.py | — | NO | — | NO | lettura |
| T8 | config.json | — | NO | — | NO | load_config isolato |
| T9 | B3 triggers/tech/social, MT4 orders | — | SÌ read-only | yfinance | NO | no main(), B3 temp |

---

## 8. RISK_MANAGER — SOLO B3

`risk_manager.py`:
- r.6 `CONFIG_PATH=/home/carlo/Progetti/AI_Trading/config/risk_budget.json` (B2) → **da cambiare** in `B3/config/risk_budget.json` (presente, 157 B).
- r.7 `ACCOUNT_PATH` MT4 (esterno, non B1/B2).
- r.97 `orders_path` MT4 (esterno).
- **Sì:** dopo cambio r.6, risk_manager usa esclusivamente B3 per i dati di progetto; i path MT4 restano esterni (non originale progetto). `load_config()` ha try/except default → nessun crash.

---

## 9. TEST CON COPIE TEMPORANEE DEGLI STORICI

Procedura di isolamento (nessun tocco agli originali B3):
1. Creare clone temporaneo: `cp -rp /home/carlo/Progetti/AI_Trading_sandbox /tmp/kilo/cr1_test` (copia, non modifica originale).
2. Copiare gli storici nel clone: `cp -p trading_memory.md decision_log.jsonl /tmp/kilo/cr1_test/` (già nel clone).
3. Eseguire i test nel clone con `BASE`/`TRIGGER_BASE` puntati a `/tmp/kilo/cr1_test`, `TRIGGER_VOLUME_JSON=/tmp/kilo/cr1_test/volume_data.json` (temp).
4. Verifica storici originali B3: `md5sum` prima/dopo identici.
5. Pulizia: `rm -rf /tmp/kilo/cr1_test` (solo temp).

Gli originali B3 non vengono mai aperti in scrittura dai test.

---

## CONCLUSIONE

- **Test T1-T9 sicuri: SÌ** (nessun main(), no ordini, HTTP read-only, B3 temp).
- **Storici protetti: SÌ** (backup md5 + cloni temporanei; sovrascrittura memory condizionata).
- **Dipendenze B1/B2 eliminate: SÌ** (dopo cambio r.6 risk_manager + 10 file; MT4 esterno consentito).
- **Impedimenti residui:** (1) `config.json` hard dependency da creare (default `"all"`); (2) T1/T3/T9 con HTTP read-only (accettabile in clone); (3) MT4 `volume_data.json`/`orders.json` richiesti in lettura → usare temp nel clone.

**Fine rapporto. Nessuna modifica applicata. Attendere autorizzazione del proprietario.**