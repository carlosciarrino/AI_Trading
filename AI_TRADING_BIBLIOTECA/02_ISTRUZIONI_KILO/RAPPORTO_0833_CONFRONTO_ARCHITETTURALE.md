# RAPPORTO 08.33 — CONFRONTO ARCHITETTURALE AI_TRADING ORIGINALE vs CANDIDATA

**Data**: 2026-12-02  
**Tipo**: Analisi in sola lettura. Nessuna modifica eseguita.  
**Repository confrontati:**
- ORIGINALE: `/home/carlo/Progetti/AI_Trading/` (protetto, solo lettura)
- CANDIDATA: `/home/carlo/Progetti/AI_Trading_candidate/` (solo lettura per questo incarico)
- VECCHIA SANDBOX: `/home/carlo/Progetti/AI_Trading_sandbox/` (solo lettura, fonte di confronto)

**Regole rispettate:** nessuna modifica a nessun file, nessun avvio di agenti/MT4, nessun commit/push/promozione, nessuna operazione finanziaria.

---

## 1. INTRODUZIONE E SCOPO

Il presente rapporto confronta l'architettura del repository operativo originale (`AI_Trading`) con quella della candidata (`AI_Trading_candidate`) per ricostruire le differenze tra le due versioni e identificare funzioni, agenti, comunicazioni e componenti mancanti. La vecchia Sandbox (`AI_Trading_sandbox`) è usata solo come fonte di confronto in lettura.

Il rapporto non corregge nulla, non promuove la candidata e non modifica alcun documento esistente.

---

## 2. FASE 1 — INVENTARIO COMPARATIVO

### 2.1 File principali presenti per repository

| Categoria | ORIGINALE | CANDIDATA | SANDBOX |
|-----------|-----------|-----------|---------|
| File .py principali | 26 | 26 (+ command_queue, orders_manager, ea_sim, backtest_finale) | 38 (inclusi sweep_*) |
| File .sh | 1 (start_all.sh) | 2 (start_all.sh, controllo_ciclo/gestisci_ciclo.sh) | 1 (start_all.sh) |
| File .mq4 | 2 (AI_BRIDGE_EA.mq4 v3.3, AI_BRIDGE_EA.v3.3.mq4) | 2 (AI_BRIDGE_EA.mq4 v3.4, AI_BRIDGE_EA.v3.3.mq4) | 2 |
| file .json root | 0 | 4 (audit_status, kilo, social_history, triggers, volume_history) | 0 |

### 2.2 Agenti e componenti per repository

#### ORIGINALE (`/home/carlo/Progetti/AI_Trading/`) — 16 sessioni tmux da start_all.sh

| # | Componente | File sorgente | Modalità avvio | Frequenza | Dipendenze | File letti | File prodotti | API usate | Destinatari |
|---|------------|---------------|----------------|-----------|------------|------------|---------------|-----------|-------------|
| 1 | ai_workforce (orchestrator) | orchestrator.py | tmux (start_all.sh riga 6) | loop 300s | risk_manager, yfinance, requests | MT4 Files (account, orders, volume, ea_params, max_orders, open_time, sl_commands, AI_BRIDGE_CMD/RES), technical_context, news_context, social_context, cycles_context, volume_context, triggers.json, event_risk.json, config.json, trading_memory.md | decision_log.jsonl, AI_BRIDGE_CMD.txt, sl_commands.json | Ollama (costante, non chiamata nel main) | MT4 (via file comando) |
| 2 | supervisor | supervisor_agent.py | tmux | loop 300s | tmux, subprocess | audit_status.json, restart_log.json, docs/ALERT.md, config/risk_budget.json, MT4 account.json/orders.json | audit_status.json, docs/ALERT.md, restart_log.json | — | — |
| 3 | news_agent | news_agent.py | tmux | 600s | requests, bs4 | RSS investing.com | news_context.txt | RSS Investing.com | orchestrator |
| 4 | social_agent | social_agent.py | tmux | 300s | requests, bs4 | Google News RSS | social_context.txt, social_history.json | Google News RSS | orchestrator |
| 5 | cycle_agent | cycle_agent.py | tmux | 86400s | yfinance | — | cycles_context.txt | — | orchestrator |
| 6 | volume_agent | volume_agent.py | tmux | 60s | — | MT4 volume_data.json | volume_context.txt, volume_history.json | — | trigger_engine, orchestrator, technical_agent |
| 7 | experience_agent | experience_agent.py | tmux | 3600s | — | ~/AI_Trading/experiences.json | — | — | — (deprecato) |
| 8 | kronos_agent | kronos_agent.py | tmux | 60s | requests | config.json, ~/mt4_shared/orders.json | /tmp/kronos_score.txt | — | — |
| 9 | nzt_agent | nzt_agent.py | tmux | 60s | pytz | config.json, ~/mt4_shared/orders.json | /tmp/nzt_score.txt | — | — |
| 10 | market_anomaly | market_anomaly_agent.py | tmux | 3600s | requests, csv | dati_storici_eurusd.csv | report_anomalie.txt | — | — |
| 11 | signal_observer | signal_observer_agent.py | tmux | 300s | requests | signals/signals.json | signals/verified_signals.json, signals/report.json | — | — |
| 12 | strategy_validator | strategy_validator.py | tmux | 3600s | subprocess | strategie_trovate.txt | strategie_valide.json | — | — |
| 13 | reflection_agent | reflection_agent.py | tmux | 1800s | requests | trading_memory.md, decision_log.jsonl, MT4 orders.json | trading_memory.md | Ollama (tinyllama) | orchestrator (indiretto) |
| 14 | technical_agent | technical_agent.py | tmux | 900s | yfinance, pandas, numpy | MT4 volume_data.json, yfinance | technical_context.txt | — | orchestrator, trigger_engine |
| 15 | scouting_agent | scouting_agent.py | tmux | 86400s | requests | — | docs/NOVITA_ESTERNE.md | GitHub API, HF API, arXiv API | report_agent |
| 16 | web_app | web_app.py | tmux | servizio | flask | MT4 account.json/orders.json, audit_status.json | — | Flask HTTP (porta 5000) | browser utente |

Componenti aggiuntivi non in start_all.sh (cron/systemd/manuali): `report_agent` (cron sab 08:00), `forecast_agent` (cron */15 min), `social_scout` (cron */30 min), `controllo_remoto` (systemd), `event_risk` (non avviato), `news_sentiment` (orfano).

#### CANDIDATA (`/home/carlo/Progetti/AI_Trading_candidate/`) — 16 sessioni tmux da start_all.sh + controllo_ciclo

| # | Componente | File sorgente | Modalità avvio | Frequenza | Dipendenze | File letti | File prodotti | API usate | Destinatari |
|---|------------|---------------|----------------|-----------|------------|------------|---------------|-----------|-------------|
| 1 | trigger_engine | trigger_engine.py | tmux | 15s | yfinance, pandas | volume_data.json, technical_context.txt, volume_history.json | triggers.json, volume_history.json | — | orchestrator |
| 2 | ai_workforce (orchestrator) | orchestrator.py | tmux | loop 300s | risk_manager, command_queue, yfinance, requests | MT4 Files, technical_context, news_context, social_context, cycles_context, volume_context, triggers.json, event_risk.json, config.json, trading_memory.md | decision_log.jsonl, AI_BRIDGE_CMD.txt (via command_queue), sl_commands.json | Ollama (costante) | MT4 (via command_queue) |
| 3 | supervisor | supervisor_agent.py | tmux | loop 300s | tmux, subprocess | audit_status.json, restart_log.json, docs/ALERT.md, config/risk_budget.json, MT4 account.json/orders.json | audit_status.json, docs/ALERT.md, restart_log.json | — | — |
| 4–16 | (agenti specialisti identici all'originale, con path BASE parametrizzato via AI_TRADING_BASE) | vedi dettaglio | tmux | varie | varie | varie | varie | varie | varie |
| 17 | orders_manager | orders_manager.py | libreria | — | — | orders.json (path da costruttore) | orders.json (scrittura atomica) | — | orchestrator, ea_sim |
| 18 | command_queue | command_queue.py | libreria | — | fcntl | AI_BRIDGE_CMD.txt, AI_BRIDGE_RES.txt, .seq | AI_BRIDGE_CMD.txt, AI_BRIDGE_RES.txt | — | orchestrator, ea_sim |
| 19 | ea_sim | ea_sim.py | simulatore | — | orders_manager, command_queue | AI_BRIDGE_CMD.txt, AI_BRIDGE_RES.txt, orders.json, account.json | AI_BRIDGE_STATE.json, account.json | — | test |
| 20 | web_app | web_app.py | tmux/gestisci_ciclo | servizio Flask | flask | MT4 account.json/orders.json, stato.json, gestisci_ciclo.sh | — | Flask HTTP (porta 5000), API /api/system/* | browser utente, gestisci_ciclo |

Componenti in TUTTI_AGENTI ma non in start_all.sh: `report_agent`, `forecast_agent`, `social_scout`, `event_risk`, `news_sentiment`, `controllo_remoto`, `web_app`.

#### SANDBOX (`/home/carlo/Progetti/AI_Trading_sandbox/`) — 19 sessioni tmux da start_all.sh (puntano tutte all'ORIGINALE, non alla sandbox)

| Componente | File sorgente | Nota |
|------------|---------------|------|
| trigger_engine, ai_workforce, supervisor, news_agent, social_agent, cycle_agent, volume_agent, experience_agent, kronos_agent, nzt_agent, market_anomaly, signal_observer, strategy_validator, reflection_agent, technical_agent, scouting_agent, scout_github, scout_hf, scout_arxiv | vedi root sandbox | start_all.sh punta a `/home/carlo/Progetti/AI_Trading` (originale protetto) |

### 2.3 Componenti presenti in un solo repository

**Presenti in CANDIDATA, assenti in ORIGINALE:**
- `command_queue.py` — coda comandi append-only con ID univoci e dedup (riga 19-110, `/home/carlo/Progetti/AI_Trading_candidate/command_queue.py`)
- `orders_manager.py` — gestione ordini con scrittura atomica temp+rename (riga 14-321, `/home/carlo/Progetti/AI_Trading_candidate/orders_manager.py`)
- `ea_sim.py` — simulatore EA per test (riga 20-146, `/home/carlo/Progetti/AI_Trading_candidate/ea_sim.py`)
- `backtest_finale.py` — script backtest (riga 4-125, `/home/carlo/Progetti/AI_Trading_candidate/backtest_finale.py`)
- `controllo_ciclo/gestisci_ciclo.sh` — ciclo operativo AVVIA/SPEGNI/RESET/EMERGENZA/STATO (631 righe)
- `controllo_ciclo/stato.json` — stato persistente
- `web_app.py` con API `/api/system/*` (start/stop/reset/emergency/status)

**Presenti in ORIGINALE, assenti/rimossi in CANDIDATA:** nessuno tra i file .py principali. La candidata contiene tutti i .py dell'originale più i nuovi.

**File .mq4:**
- ORIGINALE: `AI_BRIDGE_EA.mq4` (v3.4, con queue/dedup/FileRename) + `AI_BRIDGE_EA.v3.3.mq4` (v3.3 semplice)
- CANDIDATA: stessi due file (v3.4 + v3.3)
- SANDBOX: `AI_BRIDGE_EA.v3.3.mq4` + `AI_BRIDGE_EA.mq4`

---

## 3. FASE 2 — MAPPA DELLE COMUNICAZIONI

Di seguito le comunicazioni effettive, ricostruite leggendo il codice (non solo la documentazione). Ogni collegamento indica mittente, destinatario, canale, dati, motivo e prova nel codice (percorso file + numero riga).

### 3.1 Comunicazioni ORIGINALE

| Mittente | Destinatario | Canale | Dati trasferiti | Motivo | Prova (file:riga) |
|----------|--------------|--------|-----------------|--------|-------------------|
| trigger_engine | orchestrator | triggers.json (file) | `{trade_allowed, reason, timestamp}` | Gate mercato | orchestrator.py:140 `check_triggers()` legge triggers.json |
| technical_agent | orchestrator, trigger_engine | technical_context.txt (file) | close, ema9, ema21, rsi, adx, atr, signal, bull, bear | Indicatori tecnici | orchestrator.py:113 legge technical_context.txt; trigger_engine.py:23 legge technical_context.txt |
| news_agent | orchestrator | news_context.txt (file) | titoli macro, sentiment | Sentiment news | orchestrator.py legge news_context.txt (get_ema_volume_signal) |
| social_agent | orchestrator | social_context.txt (file) | sentiment, intensità | Sentiment social | orchestrator.py legge social_context.txt |
| volume_agent | orchestrator, trigger_engine, technical_agent | volume_context.txt (file) + volume_data.json (MT4) | divergenza prezzo-volume, score volume | Analisi volumi | orchestrator.py legge volume_context.txt; trigger_engine.py:24 legge volume_data.json; technical_agent.py:16 legge volume_data.json |
| cycle_agent | orchestrator | cycles_context.txt (file) | cicli stagionali | Stagionalità | orchestrator.py:90 `get_technical_trend` legge cycles_context.txt |
| orchestrator | MT4 (EA) | AI_BRIDGE_CMD.txt → AI_BRIDGE_RES.txt (file) | comando close/buy/sell, ticket | Esecuzione ordine | orchestrator.py:123-133 `send_close_command` scrive cmd, legge res |
| orchestrator | decision_log | decision_log.jsonl (file append) | esito decisione, ticket, motivo | Registrazione | orchestrator.py:677 `write_decision()` |
| orchestrator | risk_manager | import modulo (memoria) | atr_value, action → `{lots, halt, reason}` | Calcolo size e limiti | orchestrator.py:4 `import risk_manager`; main() chiama `risk_manager.get_risk_decision()` |
| supervisor | audit | audit_status.json (file) | stato agenti, financial ok, has_issue | Supervisione | supervisor_agent.py:498 `write_audit()` |
| web_app | MT4 Files | account.json, orders.json (lettura) | saldo, equity, ordini | Visualizzazione dashboard | web_app.py:21-22 legge account.json/orders.json da MT4 Files |
| web_app | utente | HTTP Flask porta 5000 | pagine HTML, API JSON | Interfaccia utente | web_app.py:549-550 `app.run(port=5000)` |
| reflection_agent | memory | trading_memory.md (file) | riflessioni LLM su decisioni | Memoria trading | reflection_agent.py:60 `save_memory()` scrive trading_memory.md |
| reflection_agent | decision_log | decision_log.jsonl (lettura) | storico decisioni | Input per riflessione | reflection_agent.py:66 `load_decision_context()` |
| scouting_agent | report_agent | docs/NOVITA_ESTERNE.md (file) | novità esterne GitHub/HF/arXiv | Ricerca | scouting_agent.py:76 `write_report()`; report_agent.py legge SCOUT_*.md |
| report_agent | docs | RICERCA_SETTIMANALE.md (file) | report settimanale | Documentazione | report_agent.py:42 `main()` |
| event_risk | orchestrator | event_risk.json (file) | `{block: true, reason}` | Blocco eventi alto impatto | orchestrator.py legge event_risk.json |
| forecast_agent | — | forecast.json (file) | direzione BULLISH/BEARISH/NEUTRAL | Previsione TimesFM | forecast_agent.py scrive forecast.json (non letto da nessuno) |
| news_sentiment | — | news_sentiment.json (file) | sentiment FinBERT | Sentiment news alternativo | news_sentiment.py scrive news_sentiment.json (non letto da nessuno) |
| social_scout | — | social_context.txt (file) | sentiment Reddit | Sentiment social alternativo | social_scout.py scrive social_context.txt (sovrascrive social_agent) |

### 3.2 Comunicazioni CANDIDATA

| Mittente | Destinatario | Canale | Dati trasferiti | Motivo | Prova (file:riga) |
|----------|--------------|--------|-----------------|--------|-------------------|
| trigger_engine | orchestrator | triggers.json (file) | `{trade_allowed, reason, timestamp}` | Gate mercato | orchestrator.py:140 `check_triggers()` legge triggers.json |
| technical_agent | orchestrator, trigger_engine | technical_context.txt (file) | close, ema9, ema21, rsi, adx, atr, signal, bull, bear | Indicatori tecnici | orchestrator.py:113 legge technical_context.txt; trigger_engine.py:23 legge technical_context.txt |
| news_agent | orchestrator | news_context.txt (file) | titoli macro, sentiment | Sentiment news | orchestrator.py legge news_context.txt |
| social_agent | orchestrator | social_context.txt (file) | sentiment, intensità | Sentiment social | orchestrator.py legge social_context.txt |
| volume_agent | orchestrator, trigger_engine, technical_agent | volume_context.txt + volume_data.json | divergenza, score volume | Analisi volumi | orchestrator.py legge volume_context.txt; trigger_engine.py:24 legge volume_data.json; technical_agent.py:16 legge volume_data.json |
| cycle_agent | orchestrator | cycles_context.txt (file) | cicli stagionali | Stagionalità | orchestrator.py:90 `get_technical_trend` |
| orchestrator | MT4 (EA) | AI_BRIDGE_CMD.txt → AI_BRIDGE_RES.txt + .seq (command_queue) | comando con ID univoco, dedup | Esecuzione ordine atomica | orchestrator.py:117-137 `send_close_command` usa `CommandQueue.enqueue`/`wait_ack` |
| orchestrator | command_queue | import modulo (memoria) | `CommandQueue(cmd_path, res_path, seq_path)` | Coda comandi dedup | orchestrator.py:118 `from command_queue import CommandQueue` |
| orchestrator | orders_manager | import modulo (memoria) | `OrdersManager` (scrittura atomica) | Gestione ordini | orchestrator.py importa orders_manager (PARTE 2 inventario) |
| orchestrator | decision_log | decision_log.jsonl (file append) | esito decisione | Registrazione | orchestrator.py:656 `write_decision()` |
| orchestrator | risk_manager | import modulo (memoria) | atr_value, action → `{lots, halt, reason}` | Calcolo size e limiti | orchestrator.py:4 `import risk_manager` |
| supervisor | audit | audit_status.json (file) | stato agenti, financial ok | Supervisione | supervisor_agent.py:498 `write_audit()` |
| web_app | MT4 Files | account.json, orders.json (lettura) | saldo, equity, ordini | Visualizzazione | web_app.py:21-22 |
| web_app | gestisci_ciclo | API /api/system/* → gestisci_ciclo.sh | comando AVVIA/SPEGNI/RESET/EMERGENZA | Controllo ciclo da dashboard | web_app.py:414-433 `api_system_start/stop/reset/emergency` |
| web_app | utente | HTTP Flask porta 5000 | pagine, API | Interfaccia utente | web_app.py:550 `app.run(port=5000)` |
| reflection_agent | memory | trading_memory.md (file) | riflessioni LLM | Memoria trading | reflection_agent.py:60 `save_memory()` |
| reflection_agent | decision_log | decision_log.jsonl (lettura) | storico decisioni | Input riflessione | reflection_agent.py:66 `load_decision_context()` |
| scouting_agent | report_agent | docs/NOVITA_ESTERNE.md (file) | novità esterne | Ricerca | scouting_agent.py:76 `write_report()` |
| report_agent | docs | RICERCA_SETTIMANALE.md (file) | report settimanale | Documentazione | report_agent.py:42 |
| event_risk | orchestrator | event_risk.json (file) | `{block: true}` | Blocco eventi | orchestrator.py legge event_risk.json |
| controllo_ciclo | stato | stato.json (file) | stato OFF/ACTIVE, autorizzazione 0/1 | Controllo ciclo | gestisci_ciclo.sh:35 `scrivi_stato()`, riga 17 `AUTH_FILE=esecuzione_consentita` |
| gestisci_ciclo | agenti | tmux kill-session/new-session | avvio/arresto sessioni | Ciclo operativo | gestisci_ciclo.sh:296-597 cmd_spegni/cmd_avvia |

### 3.3 Differenze comunicazioni ORIGINALE vs CANDIDATA

| Canale | ORIGINALE | CANDIDATA | Differenza |
|--------|-----------|-----------|------------|
| Comando MT4 | scrittura diretta `f.write("close {ticket}")` su AI_BRIDGE_CMD.txt (orchestrator.py:131) | `CommandQueue.enqueue()` con ID univoco + `.seq` (orchestrator.py:118-124) | Candidata usa coda dedup, originale scrittura diretta (rischio lost update) |
| Gestione ordini | nessun orders_manager (orchestrator gestisce direttamente) | `orders_manager.OrdersManager` con scrittura atomica temp+rename | Candidata centralizza e atomicizza scrittura ordini |
| Config risk | `CONFIG_PATH = "/home/carlo/Progetti/AI_Trading/config/risk_budget.json"` (hardcoded originale) | `BASE = os.environ.get("AI_TRADING_BASE", ...)` + `os.path.join(BASE, "config", "risk_budget.json")` (parametrizzato) | Candidata usa variabile d'ambiente AI_TRADING_BASE |
| Controllo ciclo | assente (nessun gestisci_ciclo.sh) | `gestisci_ciclo.sh` con AVVIA/SPEGNI/RESET/EMERGENZA/STATO + stato.json | Candidata ha controllo ciclo centralizzato |
| Dashboard controllo | solo start/stop singolo agente via `/api/agent/<name>/<action>` | aggiunge `/api/system/*` globali + pulsanti controllo globale | Candidata ha controllo globale |

---

## 4. FASE 3 — CONFRONTO TRA REPOSITORY

### 4.1 Agenti presenti nell'originale e assenti nella candidata

Nessuno. Tutti i 16 componenti tmux dell'originale sono presenti nella candidata con lo stesso nome e script sorgente.

### 4.2 Agenti presenti nella candidata e assenti nell'originale

| Componente | File | Funzione |
|------------|------|----------|
| command_queue | `/home/carlo/Progetti/AI_Trading_candidate/command_queue.py` | Coda comandi append-only con ID univoci, dedup, flock per atomicità |
| orders_manager | `/home/carlo/Progetti/AI_Trading_candidate/orders_manager.py` | Gestione ordini con scrittura atomica (temp+rename), validazione, query |
| ea_sim | `/home/carlo/Progetti/AI_Trading_candidate/ea_sim.py` | Simulatore EA per test di concorrenza e recovery |
| backtest_finale | `/home/carlo/Progetti/AI_Trading_candidate/backtest_finale.py` | Script di backtest su dati storici |
| controllo_ciclo | `/home/carlo/Progetti/AI_Trading_candidate/controllo_ciclo/gestisci_ciclo.sh` | Ciclo operativo AVVIA/SPEGNI/RESET/EMERGENZA/STATO con stato.json |

### 4.3 Funzioni mantenute (identiche o quasi)

Tutte le funzioni principali degli agenti specialisti (news_agent, social_agent, cycle_agent, volume_agent, experience_agent, kronos_agent, nzt_agent, market_anomaly, signal_observer, strategy_validator, reflection_agent, technical_agent, scouting_agent, report_agent, forecast_agent, event_risk, news_sentiment, social_scout, scout_github, scout_hf, scout_arxiv) sono mantenute nella candidata con path parametrizzati via `AI_TRADING_BASE` o hardcoded sui MT4 Files.

### 4.4 Funzioni modificate

| Funzione | File | Modifica originale → candidata |
|----------|------|-------------------------------|
| `send_close_command` | orchestrator.py | Originale: scrittura diretta su AI_BRIDGE_CMD.txt (riga 131). Candidata: `CommandQueue.enqueue()` + `wait_ack()` con ID univoco e .seq (riga 117-137) |
| `risk_manager.CONFIG_PATH` | risk_manager.py | Originale: hardcoded `/home/carlo/Progetti/AI_Trading/config/risk_budget.json` (riga 6). Candidata: `AI_TRADING_BASE` env var (riga 6-7) |
| `risk_manager.ACCOUNT_PATH` | risk_manager.py | Originale: env `ORCHESTRATOR_FILES_DIR` + `~/Scrivania/...` (riga 7). Candidata: hardcoded `/home/carlo/Scrivania/XM MT4/MQL4/Files/account.json` (riga 8) |
| `supervisor.MAIN_LOOP` | supervisor_agent.py | Candidata aggiunge `check_output_semantics()`, `_semantic_ok()`, `should_block_orchestrator()`, cooldown restart 600s (righe 311-564) |
| `web_app.py` | web_app.py | Candidata aggiunge API `/api/system/*`, `leggi_stato_sistema()`, `esegui_comando_ciclo()`, `STATO_FILE`, `GESTISCI_CICLO` (righe 23-24, 58-82, 407-434) |
| `start_all.sh` | start_all.sh | Originale avvia `web_app` (riga 28). Candidata NON avvia `web_app` (gestita da gestisci_ciclo.sh) |

### 4.5 Funzioni mancanti (nel confronto diretto)

| Funzione | Presente in | Assente in | Nota |
|----------|-------------|------------|------|
| Controllo ciclo globale (AVVIA/SPEGNI/RESET/EMERGENZA/STATO) | Candidata | Originale | Originale non ha comando globale di spegnimento |
| Scrittura atomica ordini (temp+rename) | Candidata (orders_manager) | Originale | Originale ha rischio lost update su orders.json |
| Coda comandi dedup (command_queue) | Candidata | Originale | Originale ha scrittura diretta comando (rischio duplicati) |
| API sistema globali `/api/system/*` | Candidata (web_app) | Originale | Originale ha solo `/api/agent/<name>/<action>` |
| Stato persistente stato.json | Candidata | Originale | Originale non ha file di stato generale |

### 4.6 Componenti non collegati (output non consumati)

| Componente | File prodotto | Letto da | Stato |
|------------|---------------|----------|-------|
| forecast_agent | forecast.json | nessuno | **Non collegato** (in entrambi i repo) |
| news_sentiment | news_sentiment.json | nessuno | **Orfano** (in entrambi i repo) |
| market_anomaly | report_anomalie.txt | nessuno | **Non collegato** |
| signal_observer | signals/verified_signals.json | nessuno | **Non collegato** |
| strategy_validator | strategie_valide.json | nessuno | **Non collegato** |

### 4.7 Differenze nelle strategie

Non modificate (per incarico). Documentate per completezza:

| Elemento | ORIGINALE | CANDIDATA |
|----------|-----------|-----------|
| Soglie decisione (get_signal) | news 0.1, social 0.15, cycle 0.15, volume 0.30, experience 0.30 (per AUDIT_0807) | identiche |
| Soglie documentazione | news 0.20, social 0.20, cycle 0.15, volume 0.25, experience 0.20 | identiche |
| MAIN_LOOP_SLEEP | 300s | 300s |
| COOLDOWN_MINUTES | 240 | 240 |
| MAX_OPEN_ORDERS | 1 | 1 |
| BREAK_EVEN_PIP | 20 | 20 |
| MAX_DRAWDOWN_PCT (supervisor) | 8.0% | 8.0% |
| MAX_DAILY_LOSS_PCT (supervisor) | 3.0% | 3.0% |

**Discrepanza pesi doc/codice:** presente in entrambi (FAIL in AUDIT_0807/08.11).

### 4.8 Differenze nel protocollo MT4

| Elemento | ORIGINALE (AI_BRIDGE_EA.mq4) | CANDIDATA (AI_BRIDGE_EA.mq4) |
|----------|------------------------------|------------------------------|
| Versione | v3.4 (420 righe, con queue/dedup/FileRename) | v3.4 (420 righe, stessa) |
| Protocollo comando | AI_BRIDGE_CMD.txt → AI_BRIDGE_RES.txt (semplice) | AI_BRIDGE_CMD.txt → AI_BRIDGE_RES.txt + .seq (coda dedup) |
| FileRename | presente (v3.4) | presente (v3.4) |
| AI_BRIDGE_EA.v3.3.mq4 | v3.3 semplice, senza queue/dedup/FileRename | v3.3 semplice, senza queue/dedup/FileRename |

**Nota:** l'EA operativo in MT4 reale (`/home/carlo/Scrivania/XM MT4/`) è v3.5 con protocollo semplice ReadCommand/ExecuteCommand/WriteResponse, **incompatibile** con il protocollo v3.4+08.12-B della candidata (command queue, ID univoci, dedup, FileRename). Vedere RAPPORTO_0816.

### 4.9 Differenze supervisione e gestione rischio

| Elemento | ORIGINALE | CANDIDATA |
|----------|-----------|-----------|
| Supervisor agenti critici | ai_workforce, news_agent, social_agent, cycle_agent | ai_workforce, supervisor (essenziali), tutti i TUTTI_AGENTI |
| Supervisor output freshness | NO (solo `ps`, gap semantico) | SÌ (`check_output_freshness`, `check_output_semantics`, `_semantic_ok`) |
| Supervisor restart cooldown | assente | 600s |
| Supervisor blocco orchestrator | NO | SÌ (`should_block_orchestrator`) |
| Risk manager side limit | max 2 per direzione | max 2 per direzione |
| Risk manager margin check | SÌ | SÌ |
| Risk manager daily loss | SÌ | SÌ |
| Risk manager drawdown | SÌ | SÌ |
| Atomicità scrittura ordini | NO (FILE_WRITE truncate) | SÌ (temp+rename via orders_manager) |
| Lock orchestrator | `/tmp/orchestrator.lock` | `/tmp/orchestrator.lock` |

---

## 5. FASE 4 — CATENA DECISIONALE

Ricostruzione separata per ciascun passaggio, con indicazione di ciò che è dimostrato dal codice vs previsto.

### 5.1 Produzione delle informazioni

| Agente | Produce | File | Letto da | Dimostrato |
|--------|---------|------|----------|------------|
| technical_agent | indicatori (close, ema21, rsi, adx, atr, signal) | technical_context.txt | orchestrator, trigger_engine | SÌ (orchestrator.py:113, trigger_engine.py:23) |
| volume_agent | divergenza prezzo-volume, score volume | volume_context.txt | orchestrator, trigger_engine, technical_agent | SÌ |
| news_agent | titoli macro, sentiment | news_context.txt | orchestrator | SÌ |
| social_agent | sentiment social | social_context.txt | orchestrator | SÌ |
| cycle_agent | cicli stagionali | cycles_context.txt | orchestrator | SÌ |
| trigger_engine | gate mercato | triggers.json | orchestrator | SÌ |
| event_risk | blocco eventi alto impatto | event_risk.json | orchestrator | SÌ |

### 5.2 Trigger Engine

| Passaggio | Codice | Dimostrato |
|-----------|--------|------------|
| Legge volume_data.json (MT4 tick volume) | trigger_engine.py:43 `read_volume_mt4()` | SÌ |
| Aggiorna volume_history.json (ultimi 5) | trigger_engine.py:52 `update_volume_history()` | SÌ |
| Legge ATR da technical_context.txt o yfinance | trigger_engine.py:67 `read_atr()` | SÌ |
| Verifica volume spike (>1.5x media) | trigger_engine.py:93 `check_conditions()` | SÌ |
| Scrive triggers.json `{trade_allowed, reason}` | trigger_engine.py:160 `main()` | SÌ |
| Orchestrator legge triggers.json | orchestrator.py:140 `check_triggers()` | SÌ |
| Orchestrator rispetta trade_allowed=False | orchestrator.py main() (continua se False) | SÌ |

### 5.3 Orchestrator

| Passaggio | Codice | Dimostrato |
|-----------|--------|------------|
| Lock `/tmp/orchestrator.lock` | orchestrator.py main() (riga 677) | SÌ |
| check_time_stop, break_even, trailing_stop, friday | orchestrator.py:428-627 | SÌ |
| Legge triggers.json (gate mercato) | orchestrator.py:140 | SÌ |
| Legge event_risk.json (blocco eventi) | orchestrator.py main() | SÌ |
| Calcola signal (get_signal, get_ema_volume_signal) | orchestrator.py:207, 299 | SÌ |
| Filtri: venerdì, candela, trend, P055, RSI | orchestrator.py main() | SÌ |
| Calcola ATR, SL, TP | orchestrator.py:458-504 | SÌ |
| Chiama risk_manager.get_risk_decision() | orchestrator.py main() | SÌ |
| Social confirmation (dimezza size se contraddetto) | orchestrator.py main() | SÌ |
| Scrive AI_BRIDGE_CMD.txt (o command_queue) | orchestrator.py:117-137 (cand.), :123-133 (orig.) | SÌ |
| Polling AI_BRIDGE_RES.txt (read_bridge_result) | orchestrator.py:630 | SÌ |
| Scrive decision_log.jsonl | orchestrator.py:656 `write_decision()` | SÌ |

### 5.4 Supervisor e controlli di rischio

| Passaggio | Codice | Dimostrato |
|-----------|--------|------------|
| Verifica sessioni tmux agenti | supervisor_agent.py:197 `agent_alive()` | SÌ |
| Verifica freshness output agenti | supervisor_agent.py:216 `check_output_freshness()` (cand. solo) | SÌ (cand.), NO (orig. gap semantico) |
| Verifica semantica output | supervisor_agent.py:326 `check_output_semantics()` (cand. solo) | SÌ (cand.), NO (orig.) |
| Controllo finanziario (drawdown, daily loss) | supervisor_agent.py:393 `check_financial_limits()` | SÌ |
| Riavvio agenti critici con cooldown | supervisor_agent.py:544 `restart_agent()` (cand. solo) | SÌ (cand.), NO (orig.) |
| Blocca orchestrator se critici down | supervisor_agent.py:564 `should_block_orchestrator()` (cand. solo) | SÌ (cand.), NO (orig.) |
| Scrive audit_status.json | supervisor_agent.py:498 `write_audit()` | SÌ |
| Scrive ALERT.md se blocco | supervisor_agent.py:482 `write_alert()` | SÌ |

### 5.5 Bridge (MT4)

| Passaggio | Codice | Dimostrato |
|-----------|--------|------------|
| EA legge AI_BRIDGE_CMD.txt | AI_BRIDGE_EA.mq4 `ReadCommand()` | SÌ (codice MQL4) |
| EA esegue ordine con SL/TP | AI_BRIDGE_EA.mq4 `ExecuteCommand()` | SÌ |
| EA scrive AI_BRIDGE_RES.txt | AI_BRIDGE_EA.mq4 `WriteResponse()` | SÌ |
| Orchestrator polling res (timeout 8s) | orchestrator.py:630 `read_bridge_result()` | SÌ |
| Candidata: command_queue con dedup | command_queue.py:19-110 | SÌ |
| Originale: scrittura diretta comando | orchestrator.py:131 | SÌ |

### 5.6 MT4

| Passaggio | Codice | Dimostrato |
|-----------|--------|------------|
| MT4 terminal.exe in esecuzione | — | NO (non in esecuzione, vedi RAPPORTO_0816) |
| EA v3.5 operativo su MT4 reale | — | SÌ (presente, protocollo semplice) |
| Protocollo compatibile con candidata | — | NO (incompatibile v3.5 vs v3.4+queue) |
| Ordini reali inviati | — | NO (nessuna operazione reale) |

### 5.7 Registrazione dei risultati

| Passaggio | Codice | Dimostrato |
|-----------|--------|------------|
| Orchestrator scrive decision_log.jsonl | orchestrator.py:656 `write_decision()` | SÌ |
| Supervisor scrive audit_status.json | supervisor_agent.py:498 `write_audit()` | SÌ |
| Reflection legge decision_log.jsonl | reflection_agent.py:66 `load_decision_context()` | SÌ |
| Reflection scrive trading_memory.md | reflection_agent.py:60 `save_memory()` | SÌ (ma permission denied su originale, vedi nota) |
| Web app legge audit_status.json | web_app.py:54 `read_audit()` | SÌ |

### 5.8 Experience e Reflection

| Passaggio | Codice | Dimostrato |
|-----------|--------|------------|
| Reflection chiama Ollama tinyllama | reflection_agent.py:81 `ask_reflection()` | SÌ (codice presente) |
| Reflection processa decisioni pendenti | reflection_agent.py:110 `process_pending()` | SÌ |
| Reflection scrive riflessioni in memory | reflection_agent.py:60 `save_memory()` | SÌ (codice) |
| **BUG:** reflection_agent scrive su `~/AI_Trading/trading_memory.md` (originale protetto) | reflection_agent.py:7 `MEMORY_PATH=~/AI_Trading/trading_memory.md` | SÌ (codice), MA permission denied su originale (documentato in AUDIT_08.17) |
| experience_agent | experience_agent.py | NO (solo logger, memoria spostata in reflection_agent) |

---

## 6. FASE 5 — RISULTATO

### 6.1 Criticità identificate

| # | Criticità | Gravità | Prova | Repository coinvolti |
|---|-----------|---------|-------|---------------------|
| C1 | **Race condition su orders.json**: scrittura diretta senza lock (FILE_WRITE truncate) | ALTA | risk_manager.py:97 `check_side_limit` legge orders.json senza lock; orchestrator scrive direttamente | Entrambi (originale non ha orders_manager, candidata ce l'ha ma non è chiaro se orchestrator lo usi per scrittura) |
| C2 | **Protocollo MT4 incompatibile**: MT4 reale ha EA v3.5 (protocollo semplice), candidata usa v3.4+command_queue (protocollo coda/dedup) | ALTA | RAPPORTO_0816 §Protocollo comando incompatibile; AI_BRIDGE_EA.mq4 v3.4 vs MT4 v3.5 | Entrambi |
| C3 | **Permission denied reflection_agent**: scrive su `~/AI_Trading/trading_memory.md` (originale protetto) | ALTA | reflection_agent.py:7 `MEMORY_PATH=~/AI_Trading/trading_memory.md`; AUDIT_08.17 errore permission denied | Entrambi |
| C4 | **Gap semantico supervisor originale**: `agent_alive()` controlla solo `ps`, non freschezza output | MEDIA | supervisor_agent.py originale (no `check_output_freshness`/`check_output_semantics`) | Originale |
| C5 | **Discrepanza pesi doc/codice**: codice 0.10/0.15/0.15/0.30/0.30 vs doc 0.20/0.20/0.15/0.25/0.20 | BASSA | AUDIT_0807/08.11 FAIL | Entrambi |
| C6 | **Componenti output non consumati**: forecast.json, news_sentiment.json, report_anomalie.txt, strategie_valide.json, verified_signals.json non letti da nessuno | BASSA | Inventario Fase 1 | Entrambi |
| C7 | **web_app.api_pnl chiama `calculate_pnl` non definita** | MEDIA | web_app.py:544 `calculate_pnl(period)` NameError potenziale | Candidata (e originale) |
| C8 | **start_all.sh candidata non avvia web_app**: web_app gestita solo da gestisci_ciclo.sh | MEDIA | start_all.sh candidato (26 righe, nessuna web_app) | Candidata |
| C9 | **Kronos/NZT usano path legacy `~/mt4_shared/orders.json`** | BASSA | kronos_agent.py:8, nzt_agent.py:9 | Entrambi |
| C10 | **Atomicità FileRename MQL4 non testata su MT4 reale** | ALTA | RAPPORTO_0812D: NOT TESTED (runtime assente) | Entrambi |

### 6.2 Componenti mancanti (gap documentati)

| Componente | Motivo | Prova |
|------------|--------|-------|
| `event_risk` | Non avviato da alcun meccanismo (start_all.sh, cron, systemd) | gestisci_ciclo.sh riga 26 lo include in TUTTI_AGENTI ma start_all.sh non lo lancia |
| `news_sentiment` | Orfano, non in catena decisionale, output non consumato | news_sentiment.py scrive news_sentiment.json non letto da nessuno |
| `forecast_agent` | Output forecast.json non consumato da orchestrator | forecast_agent.py scrive forecast.json, orchestrator non lo legge |
| Controllo ciclo globale (originale) | Assente | Originale non ha gestisci_ciclo.sh |
| Coda comandi dedup (originale) | Assente | Originale orchestrator.py:131 scrittura diretta |

### 6.3 Priorità di verifica

| Priorità | Elemento | Azione consigliata |
|----------|----------|-------------------|
| 1 | Protocollo MT4 (C2) | Allineare EA MT4 reale (v3.5) con protocollo candidata (v3.4+queue) o viceversa; richiede autorizzazione MT4/Wine |
| 2 | Race condition orders.json (C1) | Verificare che orchestrator candidata usi orders_manager per scrittura atomica; richiede test concorrenza |
| 3 | Permission reflection_agent (C3) | Spostare MEMORY_PATH su `AI_TRADING_BASE` (candidata) o correggere percorso |
| 4 | Semantica supervisor (C4) | Originale: aggiungere check_output_freshness/semantics (già presente in candidata) |
| 5 | Atomicità FileRename (C10) | Richiede terminal.exe MT4 reale, autorizzazione esplicita |
| 6 | Componenti orfani (C6) | Documentare o rimuovere output non consumati |

### 6.4 Valutazione complessiva

La candidata è un'evoluzione dell'originale con:
- **Miglioramenti architetturali:** command_queue (dedup comandi), orders_manager (scrittura atomica), gestisci_ciclo (controllo ciclo globale), stato.json (stato persistente), API `/api/system/*` (controllo da dashboard), supervisor semantico (freshness + semantica output), path parametrizzati via `AI_TRADING_BASE`.
- **Elementi invariati:** tutti gli agenti specialisti, le strategie, i soglie, il loop principale (300s), il protocollo MT4 file-based, i componenti orfani (forecast, news_sentiment).
- **Elementi critici non risolti:** race condition orders.json (richiede verifica che orders_manager sia effettivamente usato), protocollo MT4 incompatibile con EA reale v3.5, permission denied reflection_agent su originale.

**La candidata NON è pronta per un conto reale.** La candidata rimane **NON promossa** (decisione del proprietario). Nessuna correzione è stata applicata durante questo incarico.

---

## 7. CONCLUSIONE

Il confronto architetturale è completo. La candidata introduce miglioramenti significativi (coda comandi dedup, scrittura atomica ordini, controllo ciclo globale, stato persistente, supervisor semantico) ma eredita criticità aperte (race condition, protocollo MT4 incompatibile, permission reflection_agent, componenti output non consumati).

Il rapporto è stato prodotto in sola lettura su tutti e tre i repository. Nessun file è stato modificato, nessun agente o MT4 è stato avviato, nessun commit/push/promozione è stato eseguito.

**File prodotto:** `RAPPORTO_0833_CONFRONTO_ARCHITETTURALE.md` (questo documento) in `/home/carlo/Progetti/AI_Trading_candidate/`.

**Prossimo passo consigliato:** il proprietario valuti le criticità C1 e C2 (race condition e protocollo MT4) prima di ogni promozione o test su MT4 reale.
