# REGISTRO_AGENTI.md

**Versione:** 1.2
**Data:** 2026-12-02
**Percorso:** `/home/carlo/Progetti/AI_Trading_DOCUMENTAZIONE/REGISTRO_AGENTI.md`

## Legenda degli stati

- **PRESENTE:** codice o componente esistente in almeno un ambiente.
- **CONFIGURATO:** previsto per l'avvio (in start_all.sh, gestisci_ciclo.sh, cron o systemd).
- **PROGRAMMATO:** attività prevista da cron o scheduler.
- **IN ESECUZIONE:** processo realmente attivo (osservato in documentazione 08.17).
- **IN ATTESA:** processo attivo ma in attesa del proprio turno.
- **BLOCCATO:** non può operare (es. errore permessi, dipendenza mancante).
- **FERMO:** nessun processo in esecuzione.
- **NON VERIFICABILE:** mancano prove sufficienti sullo stato reale.
- **TESTATO CON SUCCESSO:** componente verificato con test di accettazione (es. py_compile, endpoint HTTP, lettura file simulati).

Un agente presente nel codice non è automaticamente attivo. Un processo in attesa non è un guasto. Un processo orfano o non autorizzato è evidenziato.

## Elenco agenti e componenti

| # | Nome tecnico | Nome italiano | Percorso codice | Funzione | Stato documentale | Modalità avvio | Frequenza | Dipendenze | Stato operativo osservato | Prova |
|---|--------------|---------------|-----------------|----------|-------------------|----------------|-----------|------------|---------------------------|-------|
| 1 | orchestrator.py | Orchesratore | AI_Trading_candidate/orchestrator.py | Motore decisionale, invio ordini | PRESENTE, CONFIGURATO, TESTATO CON SUCCESSO | start_all.sh / gestisci_ciclo.sh / avvio diretto | 300s | risk_manager, command_queue, tutti i context file | TESTATO CON SUCCESSO (modalità demo AI_TRADING_MODE=demo) | T4: senza opportunità → HOLD registrato; opportunità → BUY con ordine simulato e ticket; due mercati EUR/USD e XAU/USD via AI_TRADING_SYMBOL |
| 1a | risk_manager.py | Responsabile rischio | AI_Trading_candidate/risk_manager.py | Calcolo size, drawdown, margine, loss giornaliera | PRESENTE, CONFIGURATO, TESTATO CON SUCCESSO | Importato da orchestrator (nessun processo proprio) | Ad ogni ciclo decisionale | config/risk_budget.json, FILES_DIR/account.json, FILES_DIR/orders.json | TESTATO CON SUCCESSO (AI_TRADING_FILES_DIR) | T6: legge file simulati, controllo drawdown/margin/daily_loss/side_limit OK |
| 2 | supervisor_agent.py | Supervisore | AI_Trading_candidate/supervisor_agent.py | Supervisione agenti, output freshness | PRESENTE, CONFIGURATO | start_all.sh / gestisci_ciclo.sh | 300s | tmux, subprocess, file output agenti | IN ESECUZIONE (osservato 08.17) | RAPPORTO_0817 |
| 3 | trigger_engine.py | Gate di mercato | AI_Trading_candidate/trigger_engine.py | Verifica condizioni mercato, scrive triggers.json | PRESENTE, CONFIGURATO | start_all.sh (cand.) / gestisci_ciclo.sh | 15s | volume_data.json, technical_context.txt | NON VERIFICABILE (non in lista 08.17 attivi) | 08.17 non lo cita tra attivi |
| 4 | news_agent.py | Analista Notizie | AI_Trading_candidate/news_agent.py | Sentiment notizie macro RSS | PRESENTE, CONFIGURATO | start_all.sh / gestisci_ciclo.sh | 600s | requests, bs4, RSS investing.com | IN ESECUZIONE (osservato 08.17) | RAPPORTO_0817 |
| 5 | social_agent.py | Analista Social | AI_Trading_candidate/social_agent.py | Sentiment social Google News RSS | PRESENTE, CONFIGURATO | start_all.sh / gestisci_ciclo.sh | 300s | requests, bs4 | IN ESECUZIONE (osservato 08.17) | RAPPORTO_0817 |
| 6 | cycle_agent.py | Analisti Cicli | AI_Trading_candidate/cycle_agent.py | Cicli stagionali mercato | PRESENTE, CONFIGURATO | start_all.sh / gestisci_ciclo.sh | 86400s | yfinance | NON VERIFICABILE | 08.17 non lo cita tra attivi |
| 7 | volume_agent.py | Analista Volumi | AI_Trading_candidate/volume_agent.py | Divergenza prezzo-volume | PRESENTE, CONFIGURATO | start_all.sh / gestisci_ciclo.sh | 60s | MT4 volume_data.json | IN ESECUZIONE (osservato 08.17, errore ricorrente) | RAPPORTO_0817: errore 'int' object has no attribute 'get' |
| 8 | technical_agent.py | Analista Tecnico | AI_Trading_candidate/technical_agent.py | Indicatori EMA/RSI/ADX/OBV | PRESENTE, CONFIGURATO | start_all.sh / gestisci_ciclo.sh | 900s | yfinance, pandas, numpy, volume_data.json | NON VERIFICABILE | 08.17 non lo cita tra attivi |
| 9 | reflection_agent.py | Riflessione | AI_Trading_candidate/reflection_agent.py | Riflessioni LLM su decisioni, trading_memory.md | PRESENTE, CONFIGURATO | start_all.sh / gestisci_ciclo.sh | 1800s | Ollama tinyllama, decision_log.jsonl | BLOCCATO (permesso negato su originale) | RAPPORTO_0817: permission denied su ~/AI_Trading/trading_memory.md |
| 10 | experience_agent.py | Memoria Esperienza | AI_Trading_candidate/experience_agent.py | Esperienza trading passata (no-op) | PRESENTE, CONFIGURATO | start_all.sh / gestisci_ciclo.sh | 3600s | Nessuna attiva | FERMO (no-op, non produce output) | MANUALE_AGENZIA: no-op |
| 11 | kronos_agent.py | Previsioni Kronos | AI_Trading_candidate/kronos_agent.py | Previsione breve periodo prezzi | PRESENTE, CONFIGURATO | start_all.sh / gestisci_ciclo.sh | 60s | config.json, ordini MT4 | FERMO (osservato 08.17) | RAPPORTO_0817: kronos_agent già fermo |
| 12 | nzt_agent.py | Budget Rischio | AI_Trading_candidate/nzt_agent.py | Score rischio NZT | PRESENTE, CONFIGURATO | start_all.sh / gestisci_ciclo.sh | 60s | config.json, ordini MT4 | FERMO (osservato 08.17) | RAPPORTO_0817: nzt_agent già fermo |
| 13 | market_anomaly_agent.py | Anomalie Mercato | AI_Trading_candidate/market_anomaly_agent.py | Rilevazione anomalie dati storici | PRESENTE, CONFIGURATO | start_all.sh / gestisci_ciclo.sh | 3600s | dati_storici_eurusd.csv | NON VERIFICABILE | 08.17 non lo cita tra attivi |
| 14 | signal_observer_agent.py | Osservatore Segnali | AI_Trading_candidate/signal_observer_agent.py | Osserva e verifica segnali trading | PRESENTE, CONFIGURATO | start_all.sh / gestisci_ciclo.sh | 300s | signals/signals.json | NON VERIFICABILE | 08.17 non lo cita tra attivi |
| 15 | strategy_validator.py | Validatore Strategie | AI_Trading_candidate/strategy_validator.py | Valida strategie trovate | PRESENTE, CONFIGURATO | start_all.sh / gestisci_ciclo.sh | 3600s | strategie_trovate.txt | FERMO (osservato 08.17, sessione senza processo) | RAPPORTO_0817: 1 sessione senza processo |
| 16 | scouting_agent.py | Ricerca Esterna | AI_Trading_candidate/scouting_agent.py | Novità esterne GitHub/HF/arXiv | PRESENTE, CONFIGURATO | start_all.sh / gestisci_ciclo.sh | 86400s | GitHub API, HF API, arXiv API | NON VERIFICABILE | 08.17 non lo cita tra attivi |
| 17 | web_app.py | Dashboard Web | AI_Trading_candidate/web_app.py | Interfaccia web Flask porta 5000 | PRESENTE, CONFIGURATO, TESTATO CON SUCCESSO | gestisci_ciclo.sh / avvia_dashboard_candidata.sh | Servizio continuo | flask, MT4 account/orders, audit_status | TESTATO CON SUCCESSO (porta 5001, AI_TRADING_MODE=demo) | T2: /api/pnl HTTP 200 JSON valido; T3: home HTTP 200 |
| 18 | orders_manager.py | Gestore Ordini | AI_Trading_candidate/orders_manager.py | Scrittura atomica ordini (temp+rename) | PRESENTE | Libreria (importata) | N/A | Nessuna (file I/O) | N/A (libreria, non processo) | 08.06: 14/14 test PASS |
| 19 | command_queue.py | Coda Comandi | AI_Trading_candidate/command_queue.py | Coda comandi append-only dedup | PRESENTE | Libreria (importata) | N/A | fcntl, file comando MT4 | N/A (libreria, non processo) | 08.12-B: 103/103 PASS |
| 20 | ea_sim.py | Simulatore EA | AI_Trading_candidate/ea_sim.py | Simulatore MT4 per test DEMO | PRESENTE | Manuale / script test | N/A | orders_manager, command_queue | N/A (simulatore, non processo attivo) | 08.12-B: concorrenza 0 empty/0 duplicati |
| 21 | backtest_finale.py | Backtest | AI_Trading_candidate/backtest_finale.py | Script backtest dati storici | PRESENTE | Manuale | N/A | Dati storici | N/A (script, non processo) | 0833: presente solo in candidata |
| 22 | report_agent.py | Report Agente | AI_Trading_candidate/report_agent.py | Report settimanale | PRESENTE, PROGRAMMATO | Cron sabato 08:00 | 1 gg | docs/NOVITA_ESTERNE.md | NON VERIFICABILE | 0833: cron sab 08:00 |
| 23 | forecast_agent.py | Previsioni TimesFM | AI_Trading_candidate/forecast_agent.py | Previsione direzione mercato TimesFM | PRESENTE, PROGRAMMATO | Cron ogni 15 min | 15 min | Dati mercato | NON VERIFICABILE | 0833: cron */15 min |
| 24 | social_scout.py | Social Scout | AI_Trading_candidate/social_scout.py | Sentiment Reddit | PRESENTE, PROGRAMMATO | Cron ogni 30 min | 30 min | Reddit API | NON VERIFICABILE | 0833: cron */30 min |
| 25 | scout_github.py | Scout GitHub | AI_Trading_candidate/scout_github.py | Ricerca GitHub | PRESENTE, PROGRAMMATO | Cron | N/A | GitHub API | NON VERIFICABILE | 0833: cron scout |
| 26 | scout_hf.py | Scout HF | AI_Trading_candidate/scout_hf.py | Ricerca Hugging Face | PRESENTE, PROGRAMMATO | Cron | N/A | HF API | NON VERIFICABILE | 0833: cron scout |
| 27 | scout_arxiv.py | Scout arXiv | AI_Trading_candidate/scout_arxiv.py | Ricerca arXiv | PRESENTE, PROGRAMMATO | Cron | N/A | arXiv API | NON VERIFICABILE | 0833: cron scout |
| 28 | event_risk.py | Blocco Eventi | AI_Trading_candidate/event_risk.py | Blocco trading eventi macro alto impatto | PRESENTE | Non avviato da nessun meccanismo | N/A | Calendario eventi macro | FERMO (non avviato) | 08.22: gap, non avviato da alcun meccanismo |
| 29 | news_sentiment.py | Sentiment News (orfano) | AI_Trading_candidate/news_sentiment.py | Sentiment news FinBERT | PRESENTE | Non configurato | N/A | Notizie | FERMO (orfano, non in catena decisionale) | 0833: output non consumato da nessuno |
| 30 | controllo_remoto/server.py | Controllo Remoto | AI_Trading_candidate/controllo_remoto/server.py | Controllo remoto HTTP protetto | PRESENTE, CONFIGURATO | systemd | Servizio continuo | gestisci_ciclo (autorizzazione) | NON VERIFICABILE | 08.18: systemd, Restart=always |

## Componenti in TUTTI_AGENTI (gestisci_ciclo.sh)

26 componenti gestiti da gestisci_ciclo.sh: i 20 di start_all.sh più controllo_remoto, report_agent, forecast_agent, social_scout, event_risk, news_sentiment.
4 esternamente gestiti (non arrestabili dal ciclo): controllo_remoto (systemd), report_agent/forecast_agent/social_scout (cron).
2 non avviati: event_risk (gap), news_sentiment (orfano).

## Stati osservati (da RAPPORTO_0817, 2026-12-01)

- 15 agenti identificati.
- 12 agenti attivi (processi Python in esecuzione).
- 2 agenti già fermi: kronos_agent, nzt_agent.
- 1 sessione senza processo: strategy_validator.
- MT4 non in esecuzione.
- 0 ordini aperti.
- Dopo arresto controllato: nessuna sessione tmux attiva, nessun processo Python AI Trading attivo.

## Anomalie evidenziate

- reflection_agent: BLOCCATO per permission denied su `~/AI_Trading/trading_memory.md` (path originale protetto).
- volume_agent: errore ricorrente `'int' object has no attribute 'get'`.
- trigger_engine, cycle_agent, technical_agent, market_anomaly, signal_observer, scouting_agent: NON VERIFICABILI (non citati come attivi in 08.17, ma non provati fermi).
- event_risk: FERMO, non avviato da alcun meccanismo.
- news_sentiment: FERMO, componente orfano.
- strategy_validator: FERMO, sessione senza processo.
- kronos_agent, nzt_agent: FERMO, già osservati fermi.

**Fine registro.**
