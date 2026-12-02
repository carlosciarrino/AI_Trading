# MANUALE_AGENZIA.md

**Versione:** 1.1
**Data:** 2026-12-02
**Destinatario:** Proprietario
**Percorso:** `/home/carlo/Progetti/AI_Trading_DOCUMENTAZIONE/MANUALE_AGENZIA.md`

## Introduzione

L'agenzia AI_Trading nasce per superare i limiti dei tradizionali bot automatici di trading. Un bot può produrre profitti in condizioni favorevoli, ma può continuare a operare quando il mercato cambia, provocando perdite elevate e compromettere il capitale.

L'obiettivo non è soltanto automatizzare le operazioni, ma introdurre capacità di analisi, valutazione, decisione e protezione simili a quelle di un professionista del trading: osservare continuamente il mercato, riconoscere opportunità, valutare le condizioni generali, individuare anomalie, decidere quando operare e quando restare ferma, gestire le posizioni aperte, adattare le decisioni al mercato, proteggere il capitale e analizzare i propri risultati.

Il sistema opera su MT4 (Wine/Linux). L'obiettivo non è limitato definitivamente a EURUSD: valutare Forex, oro e altri strumenti compatibili, senza cambiare strategia o parametri finanziari approvati senza autorizzazione.

Il sistema deve essere semplice nella struttura e intelligente nelle decisioni. Ogni agente, modulo e servizio deve avere una funzione precisa e dimostrabile. La capacità distintiva è la gestione intelligente del rischio, attiva sia prima sia dopo l'apertura delle operazioni.

Il manuale spiega ogni agente in linguaggio semplice, distinguendo ciò che è dimostrato (funziona davvero) da ciò che è solo previsto (scritto nel codice ma non verificato).

Filosofia guida: ESSERE COME L'ACQUA. Adattarsi senza complicarsi.

## I tre ambienti

| Ambiente | Ruolo | Si può modificare? |
|----------|-------|--------------------|
| Originale | Cuore storico e progetto protetto. Contiene la base originaria e le direttive fondamentali. | No, solo lettura. |
| Sandbox | Raccolta delle innovazioni positive verificate dalla Candidate. Versione consolidata e recuperabile. | No, destinazione dei trasferimenti. |
| Candidata | Ambiente di sviluppo attivo. Qui si sperimenta, modifica e testa. | Sì, entro i limiti autorizzati. |

Le innovazioni fluiscono dalla Candidate alla Sandbox, e dalla Sandbox all'Originale (solo con autorizzazione).

## Registro degli agenti

Per ogni agente: nome italiano, nome tecnico, funzione, responsabilità, dati in entrata, dati in uscita, componenti con cui comunica, quando lavora, come si avvia, come si ferma, come si verifica, indispensabile.

### 1. Orchesratore (orchestrator.py)

- **Nome tecnico:** orchestrator.py
- **Funzione:** Motore decisionale del sistema. Analizza i segnali, decide se comprare, vendere o stare fermo, calcola la dimensione della posizione e invia l'ordine al MT4.
- **Responsabilità:** Prendere la decisione finale di trading, gestire apertura e chiusura posizioni, registrare ogni decisione nel log.
- **Dati che riceve:** technical_context.txt, news_context.txt, social_context.txt, cycles_context.txt, volume_context.txt, triggers.json, event_risk.json, account.json, orders.json.
- **Dati che produce:** AI_BRIDGE_CMD.txt (comando di ordine), decision_log.jsonl (registro decisioni).
- **Comunica con:** risk_manager, trigger_engine, tutti gli agenti specialisti (tramite file di contesto), MT4 (tramite AI_BRIDGE_CMD/RES).
- **Quando lavora:** In ciclo continuo, ogni 300 secondi (5 minuti).
- **Come si avvia:** Tramite start_all.sh (sessione tmux ai_workforce) o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA o tmux kill-session.
- **Come si verifica:** Controllare che il processo Python sia attivo e che decision_log.jsonl riceva nuove righe.
- **Indispensabile:** Sì. Senza di lui non ci sono decisioni né ordini.

### 2. Supervisore (supervisor_agent.py)

- **Nome tecnico:** supervisor_agent.py
- **Funzione:** Controlla che tutti gli agenti siano vivi e che producano output aggiornati. Blocca l'orchestratore se gli agenti critici sono down.
- **Responsabilità:** Sorveglianza del sistema, allarme su guasti, riavvio agenti critici.
- **Dati che riceve:** Stato processi tmux, file di output degli agenti, audit_status.json, config/risk_budget.json.
- **Dati che produce:** audit_status.json, docs/ALERT.md, restart_log.json.
- **Comunica con:** Tutti gli agenti (verifica processi e output), orchestrator (blocco).
- **Quando lavora:** In ciclo continuo, ogni 300 secondi.
- **Come si avvia:** Tramite start_all.sh o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Controllare audit_status.json e la presenza di ALERT.md in caso di blocco.
- **Indispensabile:** Sì. Garante dell'affidabilità del sistema.

### 3. Gate di mercato (trigger_engine.py)

- **Nome tecnico:** trigger_engine.py
- **Funzione:** Verifica se le condizioni di mercato permettono di operare (volume, ATR, spread). Scrive un file triggers.json che dice se si può trading o no.
- **Responsabilità:** Filtrare le operazioni in base alle condizioni di mercato attuale.
- **Dati che riceve:** volume_data.json (MT4), technical_context.txt, ATR (da file o yfinance).
- **Dati che produce:** triggers.json ({trade_allowed, reason, timestamp}), volume_history.json.
- **Comunica con:** orchestrator (legge triggers.json), volume_agent, technical_agent.
- **Quando lavora:** Ogni 15 secondi.
- **Come si avvia:** Tramite start_all.sh (candidata) o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Controllare che triggers.json venga aggiornato ogni 15 secondi.
- **Indispensabile:** Sì. È il gate che impedisce operazioni in condizioni sfavorevoli.

### 4. Controllore del Rischio (risk_manager.py)

- **Nome tecnico:** risk_manager.py
- **Funzione:** Calcola quanto capitale rischiare su ogni operazione, verifica drawdown, margine e perdita giornaliera. Decide se l'operazione è ammessa o bloccata.
- **Responsabilità:** Proteggere il capitale, bloccare operazioni eccessive, calcolare lots.
- **Dati che riceve:** ATR, segnale, stato ordini, configurazione rischio (risk_budget.json).
- **Dati che produce:** {lots, halt, reason} — dimensione posizione, eventuale blocco, motivo.
- **Comunica con:** orchestrator (chiamata diretta in memoria).
- **Quando lavora:** Ad ogni ciclo decisionale dell'orchestratore (ogni 300s).
- **Come si avvia:** Viene importato da orchestrator.py, non ha processo proprio.
- **Come si ferma:** Non si ferma autonomamente; segue l'orchestratore.
- **Come si verifica:** Controllare che non ci siano ordini oltre i limiti di rischio impostati.
- **Indispensabile:** Sì. È il sistema di protezione del capitale.

### 5. Coda Comandi (command_queue.py)

- **Nome tecnico:** command_queue.py
- **Funzione:** Gestisce l'invio di comandi al MT4 in modo affidabile, con identificativi univoci e controllo di duplicati.
- **Responsabilità:** Evitare che ordini vengano inviati due volte o persi.
- **Dati che riceve:** Comandi di apertura/chiusura posizione dall'orchestratore.
- **Dati che produce:** AI_BRIDGE_CMD.txt, AI_BRIDGE_RES.txt, file di sequenza (.seq).
- **Comunica con:** orchestrator, MT4 (tramite file comando).
- **Quando lavora:** Ad ogni invio comando dall'orchestratore.
- **Come si avvia:** Libreria importata da orchestrator.py, nessun processo proprio.
- **Come si ferma:** Segue l'orchestratore.
- **Come si verifica:** Controllare che non ci siano comandi duplicati in AI_BRIDGE_CMD.txt.
- **Indispensabile:** Sì in produzione. In DEMO simulata può essere sostituito dal simulatore.

### 6. Gestore Ordini (orders_manager.py)

- **Nome tecnico:** orders_manager.py
- **Funzione:** Gestisce la scrittura del file orders.json in modo atomico (file temporaneo poi rinomina), evitando dati corrotti.
- **Responsabilità:** Scrittura sicura e consistente degli ordini.
- **Dati che riceve:** Dati ordini dall'orchestratore o dal simulatore.
- **Dati che produce:** orders.json (scrittura atomica).
- **Comunica con:** orchestrator, ea_sim.
- **Quando lavora:** Ad ogni scrittura ordini.
- **Come si avvia:** Libreria, nessun processo proprio.
- **Come si ferma:** Segue il componente che lo chiama.
- **Come si verifica:** Controllare che orders.json non sia mai corrotto o troncato.
- **Indispensabile:** Sì per l'integrità dei dati ordini.

### 7. Simulatore EA (ea_sim.py)

- **Nome tecnico:** ea_sim.py
- **Funzione:** Simula il comportamento del MT4 (Expert Advisor) per testare il sistema senza usare il MT4 reale.
- **Responsabilità:** Permettere test in ambiente DEMO simulato.
- **Dati che riceve:** Comandi dalla coda comandi.
- **Dati che produce:** AI_BRIDGE_CMD.txt, AI_BRIDGE_RES.txt, orders.json, account.json simulati.
- **Comunica con:** orders_manager, command_queue.
- **Quando lavora:** Solo durante i test in DEMO.
- **Come si avvia:** Manuale o da script di test.
- **Come si ferma:** Al termine del test.
- **Come si verifica:** I test di concorrenza passano (0 empty, 0 duplicati).
- **Indispensabile:** No per il trading reale, sì per i test DEMO.

### 8. Analista Notizie (news_agent.py)

- **Nome tecnico:** news_agent.py
- **Funzione:** Raccoglie titoli e notizie macroeconomiche da fonti RSS (investing.com).
- **Responsabilità:** Fornire sentiment sulle notizie all'orchestratore.
- **Dati che riceve:** Feed RSS esterni.
- **Dati che produce:** news_context.txt.
- **Comunica con:** orchestrator.
- **Quando lavora:** Ogni 600 secondi (10 minuti).
- **Come si avvia:** Tramite start_all.sh o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Controllare che news_context.txt venga aggiornato.
- **Indispensabile:** No. Utile ma non critica per l'operatività base.

### 9. Analista Social (social_agent.py)

- **Nome tecnico:** social_agent.py
- **Funzione:** Raccoglie sentiment dai social e notizie (Google News RSS).
- **Responsabilità:** Fornire sentiment social all'orchestratore.
- **Dati che riceve:** Feed RSS esterni.
- **Dati che produce:** social_context.txt, social_history.json.
- **Comunica con:** orchestrator.
- **Quando lavora:** Ogni 300 secondi (5 minuti).
- **Come si avvia:** Tramite start_all.sh o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Controllare che social_context.txt venga aggiornato.
- **Indispensabile:** No.

### 10. Analista Tecnico (technical_agent.py)

- **Nome tecnico:** technical_agent.py
- **Funzione:** Calcola indicatori tecnici (EMA, RSI, ADX, OBV) sui dati di mercato.
- **Responsabilità:** Fornire indicatori tecnici all'orchestratore e al gate di mercato.
- **Dati che riceve:** volume_data.json, dati yfinance.
- **Dati che produce:** technical_context.txt.
- **Comunica con:** orchestrator, trigger_engine.
- **Quando lavora:** Ogni 900 secondi (15 minuti).
- **Come si avvia:** Tramite start_all.sh o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Controllare che technical_context.txt contenga valori aggiornati.
- **Indispensabile:** Sì. Fornisce gli indicatori base per le decisioni.

### 11. Analista Volumi (volume_agent.py)

- **Nome tecnico:** volume_agent.py
- **Funzione:** Analizza la divergenza tra prezzo e volumi.
- **Responsabilità:** Fornire score volume e segnale di divergenza.
- **Dati che riceve:** volume_data.json (MT4).
- **Dati che produce:** volume_context.txt, volume_history.json.
- **Comunica con:** orchestrator, trigger_engine, technical_agent.
- **Quando lavora:** Ogni 60 secondi.
- **Come si avvia:** Tramite start_all.sh o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Controllare che volume_context.txt venga aggiornato.
- **Indispensabile:** Sì per il gate di mercato (trigger_engine lo usa).

### 12. Analisti Cicli (cycle_agent.py)

- **Nome tecnico:** cycle_agent.py
- **Funzione:** Analizza cicli stagionali di mercato.
- **Responsabilità:** Fornire informazioni di stagionalità.
- **Dati che riceve:** Dati storici (yfinance).
- **Dati che produce:** cycles_context.txt.
- **Comunica con:** orchestrator.
- **Quando lavora:** Ogni 86400 secondi (24 ore).
- **Come si avvia:** Tramite start_all.sh o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Controllare che cycles_context.txt esista e sia aggiornato.
- **Indispensabile:** No.

### 13. Memoria Esperienza (experience_agent.py)

- **Nome tecnico:** experience_agent.py
- **Funzione:** Memorizza l'esperienza di trading passata. Attualmente è un no-op (non fa nulla di attivo).
- **Responsabilità:** (Previsto) Imparare dalle decisioni passate.
- **Dati che riceve:** Nessuno attivo.
- **Dati che produce:** Nessuno attivo.
- **Comunica con:** Nessuno attivo.
- **Quando lavora:** Ogni 3600 secondi (previsto).
- **Come si avvia:** Tramite start_all.sh o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Non produce output verificabile (no-op).
- **Indispensabile:** No. Attualmente non funziona.

### 14. Riflessione (reflection_agent.py)

- **Nome tecnico:** reflection_agent.py
- **Funzione:** Elabora riflessioni sulle decisioni passate usando un modello LLM (tinyllama via Ollama) e scrive trading_memory.md.
- **Responsabilità:** Memoria riflessiva del sistema.
- **Dati che riceve:** decision_log.jsonl, trading_memory.md, MT4 orders.json.
- **Dati che produce:** trading_memory.md.
- **Comunica con:** orchestrator (indiretto tramite trading_memory.md).
- **Quando lavora:** Ogni 1800 secondi (30 minuti).
- **Come si avvia:** Tramite start_all.sh o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Controllare che trading_memory.md venga aggiornato. Nota: può dare errore di permesso se scrive su path originale protetto.
- **Indispensabile:** No.

### 15. Previsioni Kronos (kronos_agent.py)

- **Nome tecnico:** kronos_agent.py
- **Funzione:** Previsione di breve periodo su prezzi.
- **Responsabilità:** Fornire score di previsione.
- **Dati che riceve:** config.json, ordini MT4.
- **Dati che produce:** /tmp/kronos_score.txt.
- **Comunica con:** Nessuno (output non consumato da altri).
- **Quando lavora:** Ogni 60 secondi.
- **Come si avvia:** Tramite start_all.sh o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Controllare /tmp/kronos_score.txt.
- **Indispensabile:** No. Output non consumato da nessun altro componente.

### 16. Budget Rischio (nzt_agent.py)

- **Nome tecnico:** nzt_agent.py
- **Funzione:** Gestione budget di rischio.
- **Responsabilità:** Fornire score di rischio NZT.
- **Dati che riceve:** config.json, ordini MT4.
- **Dati che produce:** /tmp/nzt_score.txt.
- **Comunica con:** Nessuno (output non consumato).
- **Quando lavora:** Ogni 60 secondi.
- **Come si avvia:** Tramite start_all.sh o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Controllare /tmp/nzt_score.txt.
- **Indispensabile:** No. Output non consumato.

### 17. Anomalie di Mercato (market_anomaly_agent.py)

- **Nome tecnico:** market_anomaly_agent.py
- **Funzione:** Rileva anomalie nei dati storici.
- **Responsabilità:** Produrre report di anomalie.
- **Dati che riceve:** dati_storici_eurusd.csv.
- **Dati che produce:** report_anomalie.txt.
- **Comunica con:** Nessuno (output non consumato).
- **Quando lavora:** Ogni 3600 secondi.
- **Come si avvia:** Tramite start_all.sh o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Controllare report_anomalie.txt.
- **Indispensabile:** No.

### 18. Osservatore Segnali (signal_observer_agent.py)

- **Nome tecnico:** signal_observer_agent.py
- **Funzione:** Osserva e verifica segnali di trading.
- **Responsabilità:** Validare segnali esterni.
- **Dati che riceve:** signals/signals.json.
- **Dati che produce:** signals/verified_signals.json, signals/report.json.
- **Comunica con:** Nessuno (output non consumato).
- **Quando lavora:** Ogni 300 secondi.
- **Come si avvia:** Tramite start_all.sh o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Controllare signals/verified_signals.json.
- **Indispensabile:** No.

### 19. Validatore Strategie (strategy_validator.py)

- **Nome tecnico:** strategy_validator.py
- **Funzione:** Valida strategie trovate.
- **Responsabilità:** Produrre elenco strategie valide.
- **Dati che riceve:** strategie_trovate.txt.
- **Dati che produce:** strategie_valide.json.
- **Comunica con:** Nessuno (output non consumato).
- **Quando lavora:** Ogni 3600 secondi.
- **Come si avvia:** Tramite start_all.sh o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Controllare strategie_valide.json.
- **Indispensabile:** No.

### 20. Ricerca Esterna (scouting_agent.py)

- **Nome tecnico:** scouting_agent.py
- **Funzione:** Cerca novità esterne (GitHub, Hugging Face, arXiv).
- **Responsabilità:** Fornire report di novità al report_agent.
- **Dati che riceve:** API esterne (GitHub, HF, arXiv).
- **Dati che produce:** docs/NOVITA_ESTERNE.md.
- **Comunica con:** report_agent.
- **Quando lavora:** Ogni 86400 secondi (24 ore).
- **Come si avvia:** Tramite start_all.sh o gestisci_ciclo.sh AVVIA.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Controllare docs/NOVITA_ESTERNE.md.
- **Indispensabile:** No.

### 21. Report Agente (report_agent.py)

- **Nome tecnico:** report_agent.py
- **Funzione:** Produce report settimanale.
- **Responsabilità:** Documentazione periodica.
- **Dati che riceve:** docs/NOVITA_ESTERNE.md (da scouting_agent).
- **Dati che produce:** docs/RICERCA_SETTIMANALE.md.
- **Comunica con:** scouting_agent (indiretto).
- **Quando lavora:** Cron sabato 08:00.
- **Come si avvia:** Tramite cron (esterno a gestisci_ciclo).
- **Come si ferma:** Disabilitando il cron job.
- **Come si verifica:** Controllare docs/RICERCA_SETTIMANALE.md.
- **Indispensabile:** No.

### 22. Previsioni TimesFM (forecast_agent.py)

- **Nome tecnico:** forecast_agent.py
- **Funzione:** Previsione direzione mercato con modello TimesFM.
- **Responsabilità:** Fornire direzione BULLISH/BEARISH/NEUTRAL.
- **Dati che riceve:** Dati di mercato.
- **Dati che produce:** forecast.json.
- **Comunica con:** Nessuno (output non consumato).
- **Quando lavora:** Cron ogni 15 minuti.
- **Come si avvia:** Tramite cron.
- **Come si ferma:** Disabilitando il cron job.
- **Come si verifica:** Controllare forecast.json.
- **Indispensabile:** No.

### 23. Social Scout (social_scout.py)

- **Nome tecnico:** social_scout.py
- **Funzione:** Sentiment da Reddit.
- **Responsabilità:** Fornire sentiment social alternativo.
- **Dati che riceve:** Reddit API.
- **Dati che produce:** social_context.txt (sovrascrive social_agent).
- **Comunica con:** Nessuno diretto (sovrascrive file di social_agent).
- **Quando lavora:** Cron ogni 30 minuti.
- **Come si avvia:** Tramite cron.
- **Come si ferma:** Disabilitando il cron job.
- **Come si verifica:** Controllare social_context.txt.
- **Indispensabile:** No. Sovrascrive il social_agent.

### 24. Scout GitHub / HF / arXiv (scout_github.py, scout_hf.py, scout_arxiv.py)

- **Nome tecnico:** scout_github.py, scout_hf.py, scout_arxiv.py
- **Funzione:** Ricerca su piattaforme esterne.
- **Responsabilità:** Fornire input allo scouting_agent.
- **Dati che riceve:** API esterne.
- **Dati che produce:** File di report specifici.
- **Comunica con:** scouting_agent.
- **Quando lavora:** Tramite cron (varie frequenze).
- **Come si avvia:** Tramite cron.
- **Come si ferma:** Disabilitando i cron job.
- **Come si verifica:** Controllare i file di report prodotti.
- **Indispensabile:** No.

### 25. Blocco Eventi (event_risk.py)

- **Nome tecnico:** event_risk.py
- **Funzione:** Blocco operazioni durante eventi macro ad alto impatto.
- **Responsabilità:** Impedire trading durante notizie critiche.
- **Dati che riceve:** Calendario eventi macro.
- **Dati che produce:** event_risk.json ({block: true, reason}).
- **Comunica con:** orchestrator (legge event_risk.json).
- **Quando lavora:** Non avviato da nessun meccanismo (gap documentato).
- **Come si avvia:** Non configurato per l'avvio automatico.
- **Come si ferma:** N/A (non attivo).
- **Come si verifica:** Non verificabile (non in esecuzione).
- **Indispensabile:** No, ma utile per la sicurezza.

### 26. Sentiment News (news_sentiment.py)

- **Nome tecnico:** news_sentiment.py
- **Funzione:** Sentiment alternativo con FinBERT.
- **Responsabilità:** Produrre file di sentiment news.
- **Dati che riceve:** Notizie.
- **Dati che produce:** news_sentiment.json.
- **Comunica con:** Nessuno (output non consumato, orfano).
- **Quando lavora:** Non previsto in start_all.sh.
- **Come si avvia:** Non configurato.
- **Come si ferma:** N/A.
- **Come si verifica:** Non verificabile (orfano).
- **Indispensabile:** No. Componente orfano.

### 27. Controllo Remoto (controllo_remoto/server.py)

- **Nome tecnico:** controllo_remoto/server.py
- **Funzione:** Controllo remoto del sistema via HTTP.
- **Responsabilità:** Avvio/arresto remoto, protetto da autorizzazione del ciclo operativo.
- **Dati che riceve:** Richieste HTTP (/ferma, /riavvia).
- **Dati che produce:** Risposte HTTP, stato operazioni.
- **Comunica con:** gestisci_ciclo (controllo autorizzazione).
- **Quando lavora:** Tramite systemd (servizio indipendente).
- **Come si avvia:** Tramite systemd.
- **Come si ferma:** Tramite systemd.
- **Come si verifica:** Controllare che il servizio risponda e rispetti l'autorizzazione.
- **Indispensabile:** No. Strumento di supporto operativo.

### 28. Dashboard Web (web_app.py)

- **Nome tecnico:** web_app.py
- **Funzione:** Interfaccia web per monitorare e controllare il sistema (Flask, porta 5000).
- **Responsabilità:** Mostrare stato agenti, ordini, pnl; permettere controllo ciclo da browser.
- **Dati che riceve:** account.json, orders.json, audit_status.json, stato del ciclo.
- **Dati che produce:** Pagine HTML, API JSON (/api/system/*, /api/pnl — endpoint rotto).
- **Comunica con:** utente (browser), gestisci_ciclo (tramite API).
- **Quando lavora:** Servizio continuo su porta 5000.
- **Come si avvia:** Tramite gestisci_ciclo.sh o script avvia_dashboard_candidata.sh.
- **Come si ferma:** Tramite gestisci_ciclo.sh SPEGNI/EMERGENZA.
- **Come si verifica:** Aprire http://localhost:5000 e verificare che risponda senza errori HTTP 500.
- **Indispensabile:** No per il trading automatico, sì per il monitoraggio umano.

## Catena operativa completa

1. **Analisi mercato:** technical_agent, volume_agent, news_agent, social_agent, cycle_agent producono file di contesto.
2. **Gate di mercato:** trigger_engine verifica condizioni e scrive triggers.json (ogni 15s).
3. **Valutazione opportunità:** orchestrator legge tutti i contesti, calcola final_score, decide BUY/SELL/HOLD (soglie ±0.10).
4. **Controllo rischio:** risk_manager calcola lots, verifica drawdown/margine/loss giornaliera, decide halt o procede.
5. **Decisione:** orchestrator applica filtri (venerdì, candela, trend, RSI, trigger fresco) e social confirmation.
6. **Invio ordine:** orchestrator scrive comando su AI_BRIDGE_CMD.txt (tramite command_queue in candidata).
7. **MT4:** EA legge comando, esegue ordine con SL/TP, scrive risposta su AI_BRIDGE_RES.txt.
8. **Gestione posizione:** orchestrator monitora stop loss, take profit, trailing stop, break even.
9. **Registrazione risultato:** orchestrator scrive esito su decision_log.jsonl.
10. **Analisi esperienza:** reflection_agent elabora riflessioni e aggiorna trading_memory.md.

## Funzioni dimostrate vs previste

### Dimostrate (verificate da test)

- Orchestratore prende decisioni e scrive decision_log.jsonl.
- Supervisor verifica processi agenti e scrive audit_status.json.
- trigger_engine scrive triggers.json ogni 15s.
- risk_manager calcola size e blocca se fuori limiti.
- command_queue evita duplicati comandi (103/103 test PASS).
- orders_manager scrive ordini in modo atomico.
- gestisci_ciclo.sh esegue AVVIA/SPEGNI/RESET/EMERGENZA/STATO (18/18 test PASS).
- web_app serve dashboard su porta 5000 (con bug noti).

### Previste (non verificate o non funzionanti)

- experience_agent è no-op (score sempre 0.0).
- reflection_agent può dare errore permesso su path originale.
- forecast_agent, news_sentiment, market_anomaly, signal_observer, strategy_validator producono output non letto da nessuno.
- event_risk non è avviato da alcun meccanismo.
- web_app /api/pnl chiama calculate_pnl() non definita (HTTP 500).
- Protocollo MT4 candidato incompatibile con EA reale v3.5.
- MQL4 FileRename atomicità non testata su MT4 reale (terminal.exe assente).

**Fine manuale.**
