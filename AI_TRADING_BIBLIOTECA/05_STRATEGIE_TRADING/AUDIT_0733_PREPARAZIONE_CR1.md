# AUDIT_0733_PREPARAZIONE_CR1

## Pre وبينazione correzione CR1 — Disallineamento percorsi scrittura/lettura

Sandbox: `/home/carlo/Progetti/AI_Trading_sandbox`
Fonti: codice sorgente diretto della Sandbox (non il rapporto 07.32), ispezione filesystem.
Vincoli rispettati: nessun file di progetto modificato, nessun processo avviato/arrestato, nessun accesso all'originale `/home/carlo/Progetti/AI_Trading`, nessuna operazione MT4, nessuna installazione, nessun commit, nessuna correzione applicata.

---

## 1. SINTESI

CR1 non è un semplice disallineamento "home vs Progetti". Il codice sorgente mostra **tre path base distinti** più il path MT4 e `/tmp`:

| Base | Percorso | Chi la usa |
|------|----------|------------|
| B1 | `/home/carlo/AI_Trading/` (home) | news_agent, cycle_agent, reflection_agent, experience_agent |
| B2 | `/home/carlo/Progetti/AI_Trading/` (ORIGINALE) | technical_agent, volume_agent, social_agent, event_risk, orchestrator (letture), supervisor, risk_manager, forecast, news_sentiment, market_anomaly, signal_observer, report, scouting, strategy_validator |
| B3 | `/home/carlo/Progetti/AI_Trading_sandbox/` (SANDBOX) | trigger_engine (scrittura), nzt_agent, kronos_agent |
| MT4 | `/home/carlo/Scrivania/XM MT4/MQL4/Files/` | orchestrator, risk_manager, supervisor, reflection, technical_agent, volume_agent, trigger_engine (allineati) |
| TMP | `/tmp/*.txt` | nzt_agent, kronos_agent (score, non letti da orchestrator) |

**Reperto critico aggiuntivo (non in 07.32):** `/home/carlo/AI_Trading/` esiste ma è **root:root, modalità 755, vuoto**. Gli agenti girano come utente `carlo`, quindi **non possono scrivere** in B1. Le scritture di news/cycle/reflection falliscono in silenzio (eccezioni catturate). Il dato non viene prodotto affatto.

**Percorso coerente con la struttura effettiva della Sandbox:** B3 = `/home/carlo/Progetti/AI_Trading_sandbox`. La Sandbox contiene già i file canonici storici `decision_log.jsonl` (848 KB) e `trading_memory.md` (3489 B). `trigger_engine.py`, `nzt_agent.py`, `kronos_agent.py` usano già B3.

---

## 2. PROVE — SCRITTORI (agenti)

Per ogni scrittore: file sorgente, funzione, riga, percorso calcolato, destinazione prevista, destinazione effettiva, componente destinatario.

| # | File | Funzione | Riga | Percorso calcolato | Dest. prevista | Dest. effettiva | Destinatario |
|---|------|----------|------|--------------------|----------------|-----------------|--------------|
| W1 | news_agent.py | `save_context()` | 9 (cost), 79/92 (open) | `~/AI_Trading/news_context.txt` → `/home/carlo/AI_Trading/news_context.txt` | orchestrator | `/home/carlo/AI_Trading/` (root, non scrivibile) | orchestrator.get_signal() r.310 |
| W2 | cycle_agent.py | `analyze_cycles()` | 4 (cost), 15 (open) | `~/AI_Trading/cycles_context.txt` → `/home/carlo/AI_Trading/cycles_context.txt` | orchestrator | `/home/carlo/AI_Trading/` (root, non scrivibile) | orchestrator.get_signal() r.332 |
| W3 | reflection_agent.py | `save_memory()` | 6 (cost), 60 (open) | `~/AI_Trading/trading_memory.md` → `/home/carlo/AI_Trading/trading_memory.md` | orchestrator | `/home/carlo/AI_Trading/` (root, non scrivibile) | orchestrator.get_signal() r.365 |
| W4 | reflection_agent.py | `load_decision_context()`/`process_pending()` | 7 (cost), 67/115 (open) | `~/AI_Trading/decision_log.jsonl` → `/home/carlo/AI_Trading/decision_log.jsonl` | orchestrator (log) | `/home/carlo/AI_Trading/` (root, non scrivibile) | orchestrator.write_decision() r.18/685 (scrive altrove) |
| W5 | trigger_engine.py | `main()` | 26 (cost), 181 (open) | `os.path.join(BASE,"triggers.json")`, BASE=B3 → `/home/carlo/Progetti/AI_Trading_sandbox/triggers.json` | orchestrator | SANDBOX (corretto, ma orchestrator legge B2) | orchestrator.check_triggers() r.149, get_ema_volume_signal() r.213 |
| W6 | technical_agent.py | `process()` | 13 (cost), 189 (open) | `/home/carlo/Progetti/AI_Trading/technical_context.txt` | orchestrator | B2 (ORIGINALE) | orchestrator r.92,106,227,759,777 |
| W7 | volume_agent.py | `process()` | 6 (cost), 68/94 (open) | `/home/carlo/Progetti/AI_Trading/volume_context.txt` | orchestrator | B2 (ORIGINALE) | orchestrator.get_signal() r.354 |
| W8 | social_agent.py | `save_context()` | 5 (cost), 104 (open) | `~/Progetti/AI_Trading/social_context.txt` | orchestrator | B2 (ORIGINALE) | orchestrator r.321,273 |
| W9 | event_risk.py | `main()` | 8 (cost), 83 (open) | `/home/carlo/Progetti/AI_Trading/event_risk.json` | orchestrator | B2 (ORIGINALE) | orchestrator.main() r.732 |

### Scrittori "orfani" (nessun lettore in orchestrator — non CR1, ma documentati)
| File | Riga | Percorso | Nota |
|------|------|----------|------|
| news_sentiment.py | 7 | B2/news_sentiment.json | orchestrator non lo legge |
| forecast_agent.py | 8 | B2/forecast.json | orchestrator non lo legge |
| nzt_agent.py | 7 | `/tmp/nzt_score.txt` | orchestrator non lo legge |
| kronos_agent.py | 5 | `/tmp/kronos_score.txt` | orchestrator non lo legge |
| market_anomaly_agent.py | 7,8 | B2/report_anomalie.txt, B2/dati_storici_eurusd.csv | orchestrator non li legge |
| signal_observer_agent.py | 6,7,8 | B2/signals/*.json | orchestrator non li legge |
| experience_agent.py | 7 | `~/AI_Trading/experiences.json` | logger only, non scrive più |

### Scrittori fuori catena decisionale (docs/strategie — non CR1)
report_agent.py r.4 (B2/docs), scouting_agent.py r.7 (B2/docs), strategy_validator.py r.5,6 (B2/strategie_*), scout_github/hf/arxiv (B2/docs/SCOUT_*), social_scout.py r.8,9 (B2/social_context.txt).

---

## 3. PROVE — LETTORI (orchestrator.py)

| Riga | Costante/variabile | Percorso calcolato | Dest. effettiva | Componente |
|------|--------------------|--------------------|-----------------|------------|
| 6 | `CONFIG_PATH` | `~/Progetti/AI_Trading/config.json` | B2 (ORIGINALE) | load_config() |
| 18 | `DECISION_LOG` | `/home/carlo/Progetti/AI_Trading/decision_log.jsonl` | B2 (ORIGINALE) | write_decision() r.685 |
| 92,106,227,759,777 | letterale | `/home/carlo/Progetti/AI_Trading/technical_context.txt` | B2 | get_technical_trend/get_rsi/get_ema_volume_signal/main |
| 149,213 | `triggers_path` | `/home/carlo/Progetti/AI_Trading/triggers.json` | B2 | check_triggers/get_ema_volume_signal |
| 273,321 | letterale | `/home/carlo/Progetti/AI_Trading/social_context.txt` | B2 | get_ema_volume_signal/get_signal |
| 310 | letterale | `/home/carlo/Progetti/AI_Trading/news_context.txt` | B2 | get_signal |
| 332 | letterale | `/home/carlo/Progetti/AI_Trading/cycles_context.txt` | B2 | get_signal |
| 354 | letterale | `/home/carlo/Progetti/AI_Trading/volume_context.txt` | B2 | get_signal |
| 365 | letterale | `/home/carlo/Progetti/AI_Trading/trading_memory.md` | B2 | get_signal |
| 732 | letterale | `/home/carlo/Progetti/AI_Trading/event_risk.json` | B2 | main |
| 13,14,15,16,176,382 | MT4 | `/home/carlo/Scrivania/XM MT4/MQL4/Files/*` | MT4 (allineato) | vari |
| 17 | `LOCK_FILE` | `/tmp/orchestrator.lock` | TMP | main |

---

## 4. CONFRONTO E DISCORDANZE

### 4.1 Discordanti strette (CR1 core) — 5
| ID | Dato | Scrittore | Lettore | Esito |
|----|------|-----------|---------|-------|
| D1 | news_context.txt | W1 → B1 (root, fail) | r.310 → B2 | dato mai prodotto; orchestrator legge B2 vuoto → `news=0.0` |
| D2 | cycles_context.txt | W2 → B1 (root, fail) | r.332 → B2 | dato mai prodotto → `cycle=0.0` |
| D3 | trading_memory.md | W3 → B1 (root, fail) | r.365 → B2 | memoria mai aggiornata → `experience=0.0` |
| D4 | decision_log.jsonl | W4 legge B1 | orchestrator scrive B2 (r.18) | reflection legge log diverso da quello scritto |
| D5 | triggers.json | W5 → B3 (sandbox) | r.149,213 → B2 | orchestrator non vede il trigger; `check_triggers` except → `True` (fail-open) |

### 4.2 Allineate ma verso l'ORIGINALE (B2) — 4
| ID | Dato | Scrittore | Lettore | Esito |
|----|------|-----------|---------|-------|
| A1 | technical_context.txt | W6 → B2 | r.92… → B2 | allineate, ma leggono/scrivono ORIGINALE (viola "no original access") |
| A2 | volume_context.txt | W7 → B2 | r.354 → B2 | allineate verso ORIGINALE |
| A3 | social_context.txt | W8 → B2 | r.321 → B2 | allineate verso ORIGINALE |
| A4 | event_risk.json | W9 → B2 | r.732 → B2 | allineate verso ORIGINALE |

### 4.3 Allineate ed esterne (MT4) — non CR1
orders.json, account.json, sl_commands.json, open_time.json, volume_data.json, ea_params.json, max_orders.txt: usati con lo stesso path da orchestrator, risk_manager, supervisor, reflection, technical_agent, volume_agent, trigger_engine. Nessuna discordanza.

---

## 5. TIPO DI PERCORSO (assoluti/relativi/env/dinamici)

- **Assoluti hardcoded:** orchestrator (tutti i letterali B2 e MT4), technical_agent r.13, volume_agent r.6,7, event_risk r.8, forecast r.8, market_anomaly r.7,8, signal_observer r.6,7,8, news_sentiment r.6,7, strategy_validator r.5,6, scout_* r.15, report_agent r.4, scouting_agent r.7, social_scout r.8.
- **`os.path.expanduser("~/...")`:** news_agent r.9, cycle_agent r.4, reflection_agent r.6,7, social_agent r.5,6, experience_agent r.7, orchestrator r.6,10, nzt_agent r.6,8, kronos_agent r.6,7, supervisor r.14, risk_manager (via costanti), backtest_sim.
- **Variabili d'ambiente:** trigger_engine `TRIGGER_BASE` (r.11), `TRIGGER_VOLUME_JSON` (r.24); nzt_agent `NZT_CONFIG`/`NZT_ORDERS`; kronos_agent `KRONOS_CONFIG`/`KRONOS_ORDERS`. Default = B3.
- **Dinamici (`os.path.join`):** trigger_engine (TECH_CONTEXT, VOLUME_HISTORY_FILE, OUTPUT_JSON), orchestrator (MT4_FILES joins), social_scout (OUTPUT_FILE).
- **Relativi:** nessuno nei file di progetto attivi (solo `cd` in start_all.sh/supervisor/web_app).

---

## 6. COERENZA CON LA STRUTTURA DELLA SANDBOX

La Sandbox contiene già:
- `decision_log.jsonl` (848 KB, storico) — file canonico del log decisioni.
- `trading_memory.md` (3489 B, storico) — memoria canonica.
- `config/risk_budget.json` (presente).
- `data/` (CSV/parquet storici di backtest).
- `triggers.json` **assente** (verrà creato da trigger_engine).
- `config.json` **assente** (impedimento, vedi §11).

`trigger_engine.py` (r.9-26) e `nzt_agent.py`/`kronos_agent.py` usano già B3 con guardia di sicurezza. Quindi **B3 è il percorso coerente** con la struttura effettiva della Sandbox.

---

## 7. IMPATTO DELLA MODIFICA SU ALTRI COMPONENTI

- `start_all.sh` (r.3,6-26) e `supervisor_agent.py` (r.60-74) avviano gli agenti con `cd /home/carlo/Progetti/AI_Trading` (ORIGINALE). Poiché i path sono assoluti, il `cd` non cambia la I/O, ma per rispettare "no original access" andrebbe portato a B3.
- `web_app.py` (r.423,426,438,441) avvia script da B2: non è nella catena decisionale ma va allineato per coerenza.
- `risk_manager.py` r.6 legge `B2/config/risk_budget.json`: se si migra a B3, serve `config/risk_budget.json` in B3 (già presente) e `config.json` (assente).
- `reflection_agent.py` leggendo `decision_log.jsonl` in B3 conterà anche il log storico (848 KB): il conteggio "already" deve restare corretto (append-only).
- I path MT4 non sono toccati: nessun impatto su EA/bridge.

---

## 8. FILE STORICI DA NON SOVRASCRIVERE

1. `/home/carlo/Progetti/AI_Trading_sandbox/trading_memory.md` (3489 B, nov 11) — **backup prima** di puntare reflection_agent a B3 (reflection scrive in "w" → sovrascrive).
2. `/home/carlo/Progetti/AI_Trading_sandbox/decision_log.jsonl` (848 KB, nov 11) — orchestrator apre in "a" (append): non sovrascrive ma **mescola** storico e nuovo; backup prima.
3. `/home/carlo/Progetti/AI_Trading_sandbox/data/**` (CSV/parquet) — non toccati dalla correzione; nzt/kronos leggono `data/orders.json` (assente).
4. `config/risk_budget.json` — non toccato.

---

## 9. MODIFICA MINIMA PROPOSTA PER OGNI PERCORSO DISCORDANTE

Principio: un unico `BASE_PATH = "/home/carlo/Progetti/AI_Trading_sandbox"` (B3), coerente con la Sandbox e già usato da trigger_engine/nzt/kronos. Non richiede accesso all'originale.

| ID | File | Riga | Modifica minima |
|----|------|------|-----------------|
| D1 | news_agent.py | 9 | `CONTEXT_PATH = os.path.join(os.path.expanduser("~/Progetti/AI_Trading_sandbox"), "news_context.txt")` (o costante BASE) |
| D2 | cycle_agent.py | 4 | `CYCLES_PATH = .../AI_Trading_sandbox/cycles_context.txt` |
| D3 | reflection_agent.py | 6 | `MEMORY_PATH = .../AI_Trading_sandbox/trading_memory.md` (+ backup storico) |
| D4 | reflection_agent.py | 7 | `DECISION_LOG = .../AI_Trading_sandbox/decision_log.jsonl` |
| D5 | orchestrator.py | 149,213 | `triggers_path = "/home/carlo/Progetti/AI_Trading_sandbox/triggers.json"` (allinea al writer W5 già sandbox) |
| A1 | orchestrator.py + technical_agent.py | orch 92,106,227,759,777; tech 13 | portare entrambi a B3 |
| A2 | orchestrator.py + volume_agent.py | orch 354; vol 6,7 | portare entrambi a B3 |
| A3 | orchestrator.py + social_agent.py | orch 273,321; soc 5,6 | portare entrambi a B3 |
| A4 | orchestrator.py + event_risk.py | orch 732; ev 8 | portare entrambi a B3 |
| — | orchestrator.py | 18 | `DECISION_LOG = .../AI_Trading_sandbox/decision_log.jsonl` (coerente con W4) |
| — | orchestrator.py | 6 | `CONFIG_PATH`: B3/config.json (richiede creazione config.json, §11) |

Nota: D5 è l'unica in cui si modifica il **lettore** (orchestrator) perché il writer (trigger_engine) è già corretto in B3. Tutte le altre D1-D4 e A1-A4 richiedono modifica del **writer** (e del lettore per A1-A4, già allineato ma verso B2).

---

## 10. TEST DI ACCETTAZIONE

| ID | Test | Azione | Atteso |
|----|------|--------|--------|
| T1 | Scrittura news | Esegui news_agent (in clone) | `B3/news_context.txt` creato; `/home/carlo/AI_Trading/` non usato |
| T2 | Lettura news | `orchestrator.get_signal()` | `scores['news']` riflette il sentiment del file B3 (non 0.0) |
| T3 | Scrittura/lettura trigger | trigger_engine → `B3/triggers.json`; `check_triggers()` | legge lo stesso file; no fallback `True` per file assente |
| T4 | decision_log | reflection legge `B3/decision_log.jsonl` | legge lo stesso file scritto da orchestrator (r.18) |
| T5 | Nessun path residuo | `grep -rn "AI_Trading/" *.py` (esclusi MT4, commenti, guardie) | nessun `~/AI_Trading` né `/home/carlo/Progetti/AI_Trading` residuo nei file attivi |
| T6 | Storici preservati | md5 di `trading_memory.md` e `decision_log.jsonl` prima/dopo | memoria invariata (backup); log solo append |
| T7 | Catena completa | ciclo orchestrator con tutti i file B3 | `news/social/cycle/volume/experience` non tutti 0.0; `decision_log` con punteggi variabili |
| T8 | No original access | `strace`/`grep` su path | nessun accesso a `/home/carlo/Progetti/AI_Trading` |

---

## 11. IMPEDIMENTI

1. **B1 non scrivibile:** `/home/carlo/AI_Trading` è root:root 755 → gli agenti non possono scrivere. La correzione risolve spostando i writer a B3.
2. **`config.json` assente in B3:** orchestrator.load_config() e CONFIG_PATH (r.6) fallirebbero. Va creato `B3/config.json` (con `session`, ecc.) prima di attivare. `config/risk_budget.json` è già presente.
3. **`triggers.json` assente in B3:** creato da trigger_engine al primo avvio; nessun problema.
4. **Storici da preservare:** `trading_memory.md` e `decision_log.jsonl` in B3 vanno backuppati prima di puntare reflection/orchestrator.
5. **start_all.sh/supervisor/web_app** puntano a B2 per `cd` e avvio script: non bloccanti per la I/O (path assoluti) ma da allineare per "no original access".
6. **Impedimento non da Sandbox:** orario server MT4, venv, produzione EA — fuori scope CR1.

---

## 12. ELENCO ESATTO FILE DA MODIFICARE (in fase di applicazione, non ora)

1. `news_agent.py` (r.9)
2. `cycle_agent.py` (r.4)
3. `reflection_agent.py` (r.6,7)
4. `orchestrator.py` (r.6,18,92,106,149,213,227,273,310,321,332,354,365,732,759,777)
5. `technical_agent.py` (r.13)
6. `volume_agent.py` (r.6,7)
7. `social_agent.py` (r.5,6)
8. `event_risk.py` (r.8)
9. (collegati, per "no original access") `start_all.sh` (r.3,6-26), `supervisor_agent.py` (r.14,60-74,192), `web_app.py` (r.423,426,438,441)
10. (da creare) `config.json` in B3

`trigger_engine.py` **non richiede modifica** (già B3 con guardia).

---

## 13. RISCHI

1. **Sovrascrittura memoria storica:** reflection in "w" su `trading_memory.md` B3 → backup obbligatorio.
2. **Refactoring incompleto:** 8+ file con path multipli → rischio path residui (mitiga T5).
3. **config.json mancante:** orchestrator non parte senza (impedimento 2).
4. **Log storico nel conteggio reflection:** 848 KB di decisioni storiche possono alterare il calcolo "already"/bad_words (verificare T4/T7).
5. **A1-A4 non strettamente CR1:** migrarle allarga il perimetro; se si vuole strettamente CR1, limitarsi a D1-D5 e documentare A1-A4 come debito.
6. **Avvio da B2:** `cd` originale in start_all/supervisor non blocca la I/O ma resta accesso all'originale (impedimento 5).

---

## 14. ROLLBACK

1. Backup con md5 di ogni file modificato in `<file>.pre_CR1` prima dell'applicazione.
2. Backup di `trading_memory.md` e `decision_log.jsonl` B3.
3. In caso di regressione: ripristinare i file da `.pre_CR1` e verificare md5.
4. Verifica post-rollback: `grep` path tornati allo stato precedente; orchestrator legge B2 come prima.
5. Nessun commit, nessuna modifica MT4: rollback limitato ai file Python/B3.

---

**Fine rapporto. Nessuna modifica applicata. Nessuna correzione autorizzata. Attendere l'approvazione del proprietario.**