# AUDIT_0735_DETTAGLI_CR1

## Riepilogo dettagli CR1 (estratto esclusivamente da AUDIT_0734_VERIFICA_FINALE_CR1.md)

Sandbox: `/home/carlo/Progetti/AI_Trading_sandbox`
Vincoli rispettati: nessun file modificato, nessun processo, nessun accesso all'originale, nessun commit.

---

## 1. OTTO AGENTI COINVOLTI (writer)

| # | Agente | File |
|---|--------|------|
| 1 | news_agent | news_agent.py |
| 2 | cycle_agent | cycle_agent.py |
| 3 | reflection_agent | reflection_agent.py |
| 4 | technical_agent | technical_agent.py |
| 5 | volume_agent | volume_agent.py |
| 6 | social_agent | social_agent.py |
| 7 | event_risk | event_risk.py |
| 8 | trigger_engine | trigger_engine.py |

Nota: AUDIT_0734 §8 elenca "8 file da modificare" includendo orchestrator.py ed escludendo trigger_engine.py (già B3). Gli 8 agenti writer sopra sono distinti dai 3 componenti del punto 3.

---

## 2. PERCORSO ATTUALE E B3 PER CIASCUN AGENTE

| Agente | Riga | Percorso attuale | Percorso B3 previsto |
|--------|------|------------------|----------------------|
| news_agent | r.9 | B1 `/home/carlo/AI_Trading/news_context.txt` | `/home/carlo/Progetti/AI_Trading_sandbox/news_context.txt` |
| cycle_agent | r.4 | B1 `/home/carlo/AI_Trading/cycles_context.txt` | `/home/carlo/Progetti/AI_Trading_sandbox/cycles_context.txt` |
| reflection_agent | r.6 | B1 `/home/carlo/AI_Trading/trading_memory.md` | `/home/carlo/Progetti/AI_Trading_sandbox/trading_memory.md` |
| reflection_agent | r.7 | B1 `/home/carlo/AI_Trading/decision_log.jsonl` | `/home/carlo/Progetti/AI_Trading_sandbox/decision_log.jsonl` |
| technical_agent | r.13 | B2 `/home/carlo/Progetti/AI_Trading/technical_context.txt` | `/home/carlo/Progetti/AI_Trading_sandbox/technical_context.txt` |
| volume_agent | r.6 | B2 `/home/carlo/Progetti/AI_Trading/volume_context.txt` | `/home/carlo/Progetti/AI_Trading_sandbox/volume_context.txt` |
| volume_agent | r.7 | B2 `/home/carlo/Progetti/AI_Trading/volume_history.json` | `/home/carlo/Progetti/AI_Trading_sandbox/volume_history.json` |
| social_agent | r.5 | B2 `/home/carlo/Progetti/AI_Trading/social_context.txt` | `/home/carlo/Progetti/AI_Trading_sandbox/social_context.txt` |
| social_agent | r.6 | B2 `/home/carlo/Progetti/AI_Trading/social_history.json` | `/home/carlo/Progetti/AI_Trading_sandbox/social_history.json` |
| event_risk | r.8 | B2 `/home/carlo/Progetti/AI_Trading/event_risk.json` | `/home/carlo/Progetti/AI_Trading_sandbox/event_risk.json` |
| trigger_engine | r.26 | B3 `/home/carlo/Progetti/AI_Trading_sandbox/triggers.json` | B3 (nessuna modifica; writer già B3) |

---

## 3. ALTRI 3 COMPONENTI

| Componente | Ruolo | Percorso attuale | B3 previsto |
|------------|-------|------------------|-------------|
| Orchestrator (orchestrator.py) | Lettore (r.6,18,92,106,149,213,227,273,310,321,332,354,365,732,759,777) | B2 `/home/carlo/Progetti/AI_Trading/...` | B3 `/home/carlo/Progetti/AI_Trading_sandbox/...` |
| start_all (start_all.sh) | Avvio (r.3,6-26 `cd B2`) | B2 `/home/carlo/Progetti/AI_Trading` | B3 `/home/carlo/Progetti/AI_Trading_sandbox` |
| supervisor (supervisor_agent.py) | Supervisione (r.14 BASE, r.19 RISK_CONFIG, r.60-74 START_COMMANDS, r.192) | B2 `/home/carlo/Progetti/AI_Trading` | B3 `/home/carlo/Progetti/AI_Trading_sandbox` |

---

## 4. CONFIG.JSON — CONTENUTO E FONTE

- **Contenuto previsto:** `{"session":"all"}` (esempio da AUDIT_0734 §2 e §5 step 2).
- **Chi lo richiede:** solo orchestrator.py r.6 `CONFIG_PATH`, usato da `load_config()` r.30-32, chiamato in `main()` r.706; unico valore letto è `session` (`config.get("session","all")`).
- **Fonte dei valori:** **NON DOCUMENTATA** in AUDIT_0734. Il rapporto fornisce solo l'esempio `{"session":"all"}` e la chiave `session`; non indica origine dei valori né altri campi. Dichiarato esplicitamente: fonte non documentata.
- **Nota:** `config/risk_budget.json` (B3, 157 B) è file diverso, non contiene `session`, non sostituisce config.json.

---

## 5. TEST T1-T9 E RISULTATO ATTESO

| ID | Obiettivo | Test | Atteso |
|----|-----------|------|--------|
| T1 | Agente scrive in B3 | Esegui news/cycle/technical/volume/social/event_risk in clone; `ls B3/*_context.txt B3/event_risk.json` | File creati in B3; B1/B2 non scritti |
| T2 | Orchestrator legge quei dati | `orchestrator.get_signal()` con file B3 | `scores` news/social/cycle/volume/experience non tutti 0.0 |
| T3 | triggers allineato | trigger_engine → `B3/triggers.json`; `check_triggers()` | Legge B3; no fallback `True` |
| T4 | decision_log allineato | orchestrator scrive; reflection legge | Stesso `B3/decision_log.jsonl` |
| T5 | Storici integri | md5 `trading_memory.md`/`decision_log.jsonl` prima/dopo | trading_memory invariato (backup); log solo append |
| T6 | Avvio/Supervisor stessa root | `grep "cd /home/carlo/Progetti/AI_Trading\b" start_all.sh supervisor_agent.py` | Nessun `cd` a B2; BASE=B3 |
| T7 | Nessun accesso B1/B2 | `grep -rn "AI_Trading/" *.py` (esclusi MT4, commenti, guardie, replay) | Zero `~/AI_Trading` e zero `/home/carlo/Progetti/AI_Trading` residui |
| T8 | config.json presente | `ls B3/config.json` + avvio orchestrator | Orchestrator parte senza FileNotFoundError |
| T9 | Catena end-to-end | Ciclo completo con file B3 | `decision_log` con punteggi variabili; nessun dato neutro forzato |

---

## 6. BACKUP E VERIFICA STORICI

- **File storici B3:** `trading_memory.md` (3489 B, rischio ALTO sovrascrittura), `decision_log.jsonl` (848 KB, rischio BASSO append), `data/**` (~67 MB, nessun rischio), `config/risk_budget.json` (157 B, nessun rischio).
- **Metodo:** copia byte-per-byte `cp -p` + md5 prima; nessun `mv`/`rm`; verifica md5 identico dopo i test.
- **Backup obbligatorio:** `trading_memory.md` (reflection apre in "w" e riscrive).
- **Verifica:** md5 prima/dopo; `decision_log.jsonl` solo append (non sovrascritto).

---

## 7. ROLLBACK

1. Ripristino file da `.pre_CR1` (md5 verificato).
2. Ripristino `trading_memory.md` e `decision_log.jsonl` B3 dai backup.
3. Rimozione `B3/config.json` se creato.
4. Verifica: `grep` path tornati B2/B1; orchestrator/load_config come originali.
5. Nessun commit, nessuna modifica MT4: rollback limitato ai file Python/B3.

---

## 8. FILE DA MODIFICARE E FILE DA CREARE

**File da modificare (10):**
1. news_agent.py
2. cycle_agent.py
3. reflection_agent.py
4. orchestrator.py
5. technical_agent.py
6. volume_agent.py
7. social_agent.py
8. event_risk.py
9. start_all.sh
10. supervisor_agent.py

**File da creare (1):**
- `config.json` in B3 (`/home/carlo/Progetti/AI_Trading_sandbox/config.json`).

**Non modificare:** trigger_engine.py (già B3), path MT4, `/tmp`.

---

**Fine riepilogo. Nessuna modifica applicata. Attendere autorizzazione del proprietario.**