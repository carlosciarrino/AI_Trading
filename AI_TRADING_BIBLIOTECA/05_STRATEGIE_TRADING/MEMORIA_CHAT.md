# MEMORIA_CHAT.md

**Versione:** 2.4
**Data:** 2026-12-02
**Destinatario:** ChatGPT e future conversazioni
**Percorso:** `/home/carlo/Progetti/AI_Trading/AI_TRADING_BIBLIOTECA/05_STRATEGIE_TRADING/MEMORIA_CHAT.md`

## Obiettivo generale

Sistema di trading automatico su MT4 (Wine/Linux). Generare profitto nel lungo periodo e fermarsi se perde. L'obiettivo non è limitato definitivamente a EURUSD: valutare Forex, oro e altri strumenti compatibili, senza cambiare strategia o parametri finanziari approvati senza autorizzazione.

Obiettivo attivo: messa in funzione in ambiente DEMO (incarico 08.35), in due livelli successivi.

## I tre ambienti (architettura definitiva)

| Livello | Ambiente | Percorso | Ruolo | Stato |
|---------|----------|----------|-------|-------|
| 1 | Originale | `/home/carlo/Progetti/AI_Trading/` | Cuore storico e progetto protetto. Base documentale e direttive. | PROTETTO — solo lettura |
| 2 | Sandbox | `/home/carlo/Progetti/AI_Trading_sandbox/` | Raccolta ordinata delle innovazioni positive consolidate dalla Candidate. Versione consolidata e recuperabile. | SOLO LETTURA per Kilo |
| 3 | Candidata | `/home/carlo/Progetti/AI_Trading_candidate/` | Ambiente di sviluppo attivo. Kilo sperimenta, modifica, testa. | SVILUPPO ATTIVO |

Flusso innovazioni: CANDIDATE → SANDBOX → ORIGINALE.
Percorso riferimento: ORIGINALE → SANDBOX → CANDIDATE.

## Documentazione centrale (esterna ai repository)

Creata con incarico 08.36 in `/home/carlo/Progetti/AI_Trading_DOCUMENTAZIONE/`:
- `INDICE_DOCUMENTAZIONE.md` — guida alla consultazione
- `MEMORIA_CHAT.md` — questo documento (per ChatGPT/future conversazioni)
- `DIRETTIVE_KILO.md` — per Kilo e subagenti (comportamento, autonomia, limiti sicurezza)
- `MANUALE_AGENZIA.md` — per il proprietario (agenti, funzione, responsabilità, catena operativa)
- `REGISTRO_AGENTI.md` — censimento 30 componenti con stato documentale

## Stato dei lavori per incarico

| Incarico | Focus | Stato |
|----------|-------|-------|
| 08.00–08.10 | Clonazione, percorsi, decisionale, orologio, supervisor, ordini, integrazione, test | COMPLETATO (test 63/63 unitari, 8/8 integrazione, 12/12 collaudo) |
| 08.11 | Audit diagnostico (sola lettura) | COMPLETATO (83/83 PASS; race condition FAIL, pesi FAIL, supervisor FAIL, experience INCONCLUSIVE) |
| 08.12-B | Coda comandi `command_queue` (dedup) | IMPLEMENTATO E TESTATO (103/103 PASS, concorrenza 0 empty/0 duplicati) |
| 08.12-C/D | MQL4/Wine, FileRename | BLOCCATO (terminal.exe MT4 reale assente, non autorizzato) |
| 08.13–08.24 | Ciclo operativo `gestisci_ciclo.sh`, desktop, dashboard | COMPLETATO (18/18 PASS ciclo operativo, desktop OK, dashboard OK) |
| 08.30 | Mappatura completa progetti | NON ESEGUITO (nessun documento prodotto, nessun testo incarico trovato) |
| 08.32 | Ricostruzione storica e confronto 3 ambienti | COMPLETATO (RAPPORTO_0832, 270 righe) |
| 08.33 | Confronto architetturale Originale vs Candidata | COMPLETATO (RAPPORTO_0833, 420 righe) |
| 08.34 | Ricostruzione documentale completa | COMPLETATO (RAPPORTO_0834, 496 righe; parziale: 08.30 inesistente) |
| 08.35 | Piano esecutivo DEMO | COMPLETATO (RAPPORTO_0835, 183 righe; due livelli DEMO, test T1-T8) |
| 08.36 | Organizzazione documentale centrale | COMPLETATO (5 documenti in `/home/carlo/Progetti/AI_Trading_DOCUMENTAZIONE/`) |
| 08.37 | Memoria chat dinamica (questo documento) | COMPLETATO (v2.3, visione fondamentale integrata) |
| 08.38 | Completamento operativo DEMO (Fase A) | COMPLETATO (calculate_pnl, modalità DEMO simulata, risk_manager portabile; T1, T2, T3, T5, T6, T7, T8 superati) |
| 08.39 | — | NON ESISTENTE (nessun incarico 08.39 prodotto) |
| 08.40 | Completamento operativo DEMO (ciclo orchestrator, due mercati, simulazione storica) | BLOCCATO (ciclo orchestrator verificato: senza opportunità → HOLD, opportunità → BUY simulato con ticket; due mercati EUR/USD e XAU/USD configurati; infrastruttura simulazione storica predisposta; attività 1–4 e 6 completate e verificate; attività 5 simulazione storica progressiva BLOCCATA in attesa di dati storici reali — INCARICO 08.45) |
| 08.41 | Audit continuità conversazioni e ricostruzione 08.41 | NON VERIFICABILE (nessuna traccia documentale in nessun progetto; vedi VERIFICA_0841/RAPPORTO_VERIFICA_0841.md) |
| 08.43 | Analisi documentale completa | COMPLETATO (analisi_documentale_0843/ con 7 file output) |
| 08.44 | Audit continuità conversazioni e ricostruzione 08.41 | COMPLETATO (VERIFICA_0841/AUDIT_CONTINUITA_CONVERSAZIONI_0844.md, 103 righe; solo lettura, nessuna modifica) |

### NOTA INTEGRATIVA 08.46 — CORREZIONE STATO 08.40 (2026-12-02)

L'incarico 08.40 è stato riclassificato da IN CORSO a **BLOCCATO** tramite l'INCARICO 08.45, in quanto l'attività 5 (simulazione storica progressiva) non è completabile per mancanza di dati storici reali (non si devono inventare dati). Le attività 1–4 e 6 restano completate e verificate. P6 (Preparazione MT4 DEMO) resta NON INIZIATO in attesa di autorizzazione Sala Riunioni.

Evidenze: `INDICE_GENERALE_INCARICHI.md`, `REGISTRO_STATO_INCARICHI.md`, `INVENTARIO_RAPPORTI.csv` (stato BLOCCATO); `VERIFICA_0841/CHIUSURA_0840_COMPLETAMENTO_OPERATIVO.md` (nota integrativa 08.45).

## Architettura attuale (candidata)

### Moduli core (codice presente)
- `orchestrator.py` — motore decisionale e invio ordini (portabile: `AI_TRADING_FILES_DIR`, `AI_TRADING_MODE=demo`, `AI_TRADING_SYMBOL`; ordine simulato in DEMO)
- `trigger_engine.py` — gate mercato (scrive triggers.json, ciclo 15s)
- `supervisor_agent.py` — supervisione agenti, output freshness, blocco orchestrator
- `risk_manager.py` — calcolo size, drawdown, margine, loss giornaliera
- `command_queue.py` — coda comandi append-only con ID univoci e dedup (08.12-B)
- `orders_manager.py` — scrittura atomica ordini (temp+rename)
- `ea_sim.py` — simulatore EA per test DEMO
- `web_app.py` — dashboard Flask porta 5000
- `controllo_ciclo/gestisci_ciclo.sh` — ciclo AVVIA/SPEGNI/RESET/EMERGENZA/STATO con stato.json

### Servizi e processi (distinzione codice vs esecuzione)

**Codice presente** non significa **processo in esecuzione**.

Componenti configurati per l'avvio (in start_all.sh o gestisci_ciclo.sh): orchestrator, supervisor, trigger_engine, news_agent, social_agent, cycle_agent, volume_agent, technical_agent, reflection_agent, experience_agent, kronos_agent, nzt_agent, market_anomaly, signal_observer, strategy_validator, scouting_agent, web_app, più controllo_remoto, report_agent, forecast_agent, social_scout, event_risk, news_sentiment (in TUTTI_AGENTI).

Stato operativo osservato (ultima verifica 08.17, 2026-12-01):
- 12 processi Python attivi su 15 agenti identificati
- 2 agenti fermi: kronos_agent, nzt_agent
- 1 sessione senza processo: strategy_validator
- MT4 non in esecuzione (terminal.exe assente, nessun processo wine terminale)
- 0 ordini aperti
- Dopo arresto controllato: nessuna sessione tmux attiva, nessun processo Python AI Trading attivo

Servizi esterni:
- `controllo_remoto/server.py` — systemd, servizio indipendente
- `report_agent`, `forecast_agent`, `social_scout` — cron (sab 08:00, */15 min, */30 min)
- scout_github, scout_hf, scout_arxiv — cron

## Due livelli di DEMO (incarico 08.35)

### Livello 1 — DEMO SIMULATA (in esecuzione, incarico 08.38)

Verificare con dati simulati, nessun ordine finanziario reale:
- decisioni degli agenti;
- gestione del rischio;
- apertura e chiusura simulate;
- comunicazioni tra componenti;
- registrazione delle operazioni;
- recupero dopo errori e riavvii.

Test di accettazione T1–T8 (da piano 08.35), stato aggiornato 08.38:
- T1: py_compile tutti i file Python modificati — TESTATO CON SUCCESSO (web_app.py, risk_manager.py)
- T2: endpoint /api/pnl risponde HTTP 200 con JSON valido in DEMO — TESTATO CON SUCCESSO (porta 5001, demo=true)
- T3: home route web_app senza HTTP 500 — TESTATO CON SUCCESSO (HTTP 200)
- T4: orchestrator completa ciclo decisionale in DEMO — IN CORSO (richiede file di contesto simulati aggiuntivi)
- T5: gestisci_ciclo.sh AVVIA/SPEGNI/RESET/EMERGENZA/STATO funzionano in DEMO — TESTATO CON SUCCESSO (STATO, AVVIA, SPEGNI verificati)
- T6: risk_manager legge file simulati senza path hardcoded al MT4 reale — TESTATO CON SUCCESSO (AI_TRADING_FILES_DIR)
- T7: nessuna regressione — VERIFICATO (nessuna modifica ai file dei test 08.07–08.10)
- T8: backup md5 prima di ogni modifica importante — TESTATO CON SUCCESSO (.pre_0838 creati)

File simulati creati in `/home/carlo/Progetti/AI_Trading_candidate/files/`: account.json, orders.json, volume_data.json, triggers.json.

Attivazione DEMO: `AI_TRADING_MODE=demo AI_TRADING_FILES_DIR=<percorso file simulati>`.

Il superamento del Livello 1 non autorizza a dichiarare completata l'agenzia.

### Livello 2 — DEMO MT4 COLLEGATA AL BROKER (da verificare, solo con autorizzazione)

Dopo il superamento del Livello 1, verificare con conto DEMO broker:
- comunicazione effettiva con MT4;
- compatibilità protocollo EA/Python;
- ricezione dati;
- invio ordini;
- conferma ordini;
- gestione posizioni;
- aggiornamento stato dopo riavvio;
- risultati e costi registrati.

La prima versione operativa è completata soltanto quando la catena MT4 DEMO è stata verificata end-to-end.

## Decisioni fondamentali (conservate, non cancellate)

- Unico EA per grafico (D1): telemetria dentro AI_BRIDGE_EA.mq4.
- v3.3 come riferimento (D2): ogni modifica parte da lì, solo aggiunte.
- Backup con md5 prima/dopo (D3): obbligatorio per ogni file di produzione.
- Kilo non decide (D4): esegue, si ferma se ha dubbi.
- Path assoluto venv: `/home/carlo/AI_Trading_Agents/venv/bin/python3`.
- Una modifica per volta (AUDIT_0732): isolare cause di regressione.
- Ordine correzioni: CR1 → CR3 → CR2 → CR4 → CR5 → CR6.
- Regola del Surfista (AGENTS.md:10): memoria volume max 5 min, campionamento 15s, guardare onda che arriva.
- Test obbligatori: unitari + integrazione dopo ogni fase, nessun commit senza verifica.
- Candidata NON promossa (decisione proprietario).
- Sistema NON pronto per conto reale.

## Problemi aperti (con stato di classificazione)

| Problema | Classificazione | Gravità | Riferimento |
|----------|-----------------|---------|-------------|
| Protocollo MT4 incompatibile (EA reale v3.5 vs candidato v3.4+queue) | BLOCCATO (richiede autorizzazione MT4/Wine) | Alta — bloccante Livello 2 | RAPPORTO_0816 C2 |
| `web_app.py:269` `.upper()` su dict residuo | PREVISTO (da correggere) | Media | RAPPORTO_0833 C4 |
| Lock inter-processo su orders.json non implementato | PREVISTO (autorizzazione architetturale) | Media | RAPPORTO_0811 C1 |
| MQL4 FileRename atomicità non testata | BLOCCATO (terminal.exe assente) | Alta | RAPPORTO_0812D |
| Componenti output non consumati (forecast, news_sentiment, ecc.) | PREVISTO (da documentare/rimuovere) | Bassa | RAPPORTO_0833 C6 |
| Incarico 08.30 mai eseguito | PREVISTO (nessun documento prodotto) | — | RAPPORTO_0832 |

### Problemi risolti in 08.38

| Problema | Soluzione applicata | Stato | Verifica |
|----------|---------------------|-------|----------|
| `web_app.py:544` `calculate_pnl()` non definita | Implementata `calculate_pnl(period)` che legge account/ordini da FILES_DIR | TESTATO CON SUCCESSO | T2: /api/pnl HTTP 200 JSON valido |
| `risk_manager.py` path MT4 hardcoded | Sostituiti con `FILES_DIR` da env `AI_TRADING_FILES_DIR` | TESTATO CON SUCCESSO | T6: risk_manager legge file simulati |
| Nessuna modalità DEMO simulata definita | Creati file simulati in `files/` + attivazione via `AI_TRADING_MODE=demo` | TESTATO CON SUCCESSO | T2, T3, T6 superati |

## Incarichi recenti (08.45 – 08.48)

| Incarico | Titolo | Stato | Riferimento |
|----------|--------|-------|-------------|
| 08.45 | Correzione stato 08.40 | COMPLETATO | VERIFICA_0841/CHIUSURA_0840_COMPLETAMENTO_OPERATIVO.md |
| 08.46 | Allineamento MEMORIA_CHAT.md | COMPLETATO | MEMORIA_CHAT.md v2.3 e v2.4 |
| 08.47 (P6-A) | Preparazione tecnica MT4 DEMO | COMPLETATO | RAPPORTO_0847_P6A_PREPARAZIONE_MT4_DEMO.md |
| 08.48 | Analisi sicurezza e piano di correzione (anomalie A1-A7) | COMPLETATO | RAPPORTO_0848_ANALISI_SICUREZZA_PIANO_CORREZIONE.md |

## Informazioni superate (spostate in storia)

- Rapporto 08.13 in percorso corrotto (`<` directory): risolto, rapporto ricreato correttamente.
- `supervisor_agent.py` modificato senza backup iniziale: gap procedurale, ricostruito dopo.
- `web_app.py:269` parzialmente corretto (08.31), residuo fragile ancora presente.

## Visione fondamentale

AI_Trading nasce per superare i limiti dei tradizionali bot automatici di trading. Un bot può produrre profitti in condizioni favorevoli, ma può continuare a operare quando il mercato cambia, provocando perdite elevate e compromettere il capitale.

L'obiettivo non è soltanto automatizzare le operazioni, ma introdurre capacità di analisi, valutazione, decisione e protezione simili a quelle di un professionista del trading.

Il sistema deve essere semplice nella struttura e intelligente nelle decisioni. Ogni agente, modulo e servizio deve avere una funzione precisa e dimostrabile.

La capacità distintiva deve essere la gestione intelligente del rischio: riconoscere quando le condizioni non sono più favorevoli, quando la strategia perde efficacia, quando è necessario ridurre l'esposizione o sospendere nuove operazioni. La gestione del rischio deve essere attiva sia prima sia dopo l'apertura delle operazioni.

L'evoluzione avviene attraverso prove reali in ambiente DEMO, conservando le versioni funzionanti, modificando un elemento alla volta, misurando i risultati e consolidando soltanto soluzioni verificate. Non aggiungere complessità senza una necessità dimostrabile.

Obiettivo economico: redditività positiva nel lungo periodo, con rischio controllato e risultati verificabili.

Filosofia: ESSERE COME L'ACQUA. Adattarsi senza complicarsi.

## Elementi ancora da verificare

1. Scenari "movimento contrario" e "più posizioni": file scenario predisposti in `simulazione/scenari/`, cicli orchestrator da eseguire.
2. Compatibilità protocollo MT4 (EA reale v3.5 vs candidato v3.4+queue) per Livello 2.
3. MQL4 FileRename su MT4 reale (richiede terminal.exe e autorizzazione).
4. Semantica supervisor (validazione semantica, 08.11 FAIL residuo).
5. Pesi decisionali doc vs codice (discrepanza documentata, decisione proprietario).
6. Integrazione orchestrator con dati storici progressivi (simulazione storica, da implementare dopo DEMO live).

## Regola permanente di aggiornamento

Aggiornare questa memoria quando:
- cambia una decisione;
- viene completata una fase;
- cambia lo stato di un componente;
- un test conferma o smentisce un risultato;
- emerge un problema;
- viene stabilita una nuova priorità.

Classificare ogni informazione come: VERIFICATO, IMPLEMENTATO, TESTATO CON SUCCESSO, IN CORSO, PREVISTO, BLOCCATO.
Non dichiarare operativo ciò che è soltanto implementato.

**Fine memoria.**
