# Registro Test Risorse Esterne (Scouting)

Questo file documenta i test effettuati sui progetti trovati dagli scout (GitHub, HF, arXiv). Serve per non ripetere gli stessi test e per capire cosa adottare se cambiamo hardware.

## 2026-10-31: TradingAgents (TauricResearch)
- **Test**: Eseguito in sandbox con Python 3.11.
- **Esito**: 1396 test passati, 1 skipped. Installazione riuscita.
- **Verdetto**: **SCARTATO** come dipendenza. Richiede API a pagamento (OpenAI/Anthropic) e RAM elevata. **IDEE DA PRENDERE**: Separazione dei ruoli (Risk Manager vs Portfolio Manager) e meccanismo di "Reflection" post-trade.

## 2026-10-31: OpenBacktesting (lucidcog)
- **Test**: Clonato in sandbox.
- **Esito**: Richiede Python 3.12–3.14. Il nostro sistema ha Python 3.10/3.11.
- **Verdetto**: **SCARTATO** (per ora). Se in futuro aggiorniamo Python, è un candidato per il backtesting. **IDEE DA PRENDERE**: Esportazione dati per plotting e ottimizzazione parametri.

## 2026-10-31: EA31337-classes
- **Test**: Clonato in sandbox.
- **Esito**: È un framework MQL4/MQL5 (C++), non Python. Non testabile con pytest.
- **Verdetto**: **SCARTATO**. Il nostro EA (AI_BRIDGE_EA) è già funzionante e specifico per il nostro scopo.

## 2026-10-31: DeltaForge (QuantSingularity)
- **Test**: Installazione backend (Python 3.11) in sandbox.
- **Esito**: 424 test passati. Licenza MIT. Supporta EA per MT4/MT5.
- **Verdetto**: **CANDIDATO**. Da approfondire per la logica di risk management e le strategie ML. Hardware compatibile.

## 2026-11-01: Freqtrade (freqtrade/freqtrade)
- **Test**: Non eseguito (richiede Python 3.12+). Licenza GPL-3.0.
- **Verdetto**: **SCARTATO**. Progetto per crypto exchange, non per MT4/Forex. Inutile per il nostro scopo.

## 2026-11-10: LumiBot (Lumiwealth/lumibot)
- **Test**: Analisi README (no installazione).
- **Esito**: Python 3.10+ (ok), no GPU (ok), ma **non supporta MT4/Wine**. Broker supportati: Alpaca, Interactive Brokers, Tradier, Schwab, CCXT, ecc. Richiede API keys a pagamento per AI agents.
- **Verdetto**: **SCARTATO**. Non compatibile con il nostro stack MT4/Wine. Utile solo se in futuro migriamo a un broker API.

## 2026-11-10: Qlib (microsoft/qlib)
- **Test**: Analisi README (no installazione).
- **Esito**: Python 3.8+ (ok), no GPU per core (ok), no API a pagamento (ok). **Ma non supporta Forex, non supporta MT4, non è un execution engine**. Focus su azioni Cina/USA, alpha mining, backtest.
- **Verdetto**: **SCARTATO** per MT4. **IDEE DA PRENDERE**: Alpha158/360 (feature engineering), LightGBM/XGBoost per classificazione segnali, cross-validation per serie temporali.

## 2026-11-10: Agent-Reach (Panniantong/Agent-Reach)
- **Test**: Analisi README (no installazione). Test in sandbox in corso.
- **Esito**: Python 3.10+ (ok), no GPU (ok), gratis (ok). Estrae da X, Reddit, YouTube, GitHub. Canali social "sperimentali" (anti-scraping aggressivo).
- **Verdetto**: **TESTARE**. Utile per sentiment da social (X/Reddit) su EUR/USD. Se instabile, passare a Scrapling.

## 2026-11-10: Agent-Reach (test superato)
- **Test**: `agent-reach reddit search EURUSD --limit 5` -> 5 risultati, 734ms, no anti-scraping.
- **Esito**: Funziona. Sentiment estratto: neutral-to-slightly-bearish.
- **Verdetto**: **ADOTTATO** per `social_scout.py`. Integrato nel sistema come segnale aggiuntivo.

## 2026-11-10: social_scout.py (Agent-Reach integrato)
- **Test**: Eseguito manualmente. Output: sentiment "positivo" da Reddit.
- **Esito**: Funziona. Cron ogni 30 minuti.
- **Verdetto**: **ADOTTATO**. Integrato come conferma in `get_ema_volume_signal()`.

## 2026-11-10: social_context come conferma (integrazione completata)
- **Test**: Riavvio orchestratore, log con `[SOCIAL]`.
- **Esito**: Funziona. Se il social contraddice il segnale, la size viene dimezzata.
- **Verdetto**: **ADOTTATO**. Filtro di rischio sociale attivo.

## Test reale 2 settimane - iniziato 2026-11-12 16:38

- Sistema riallineato: systemd + crontab + news_agent + cycle_agent + start_all.sh (web_app)
- Backup: ai-workforce.service.bak_20261112_161742, crontab_backup_20261112_*, md5_pre_test_20261112_161655.txt
- Stato iniziale: balance 99970.22, 0 ordini aperti, forecast NEUTRAL (1.10595 → 1.10643)
- Monitoraggio: tools/check_test.sh (giornaliero), tools/report_settimana1.sh (domenica 16 nov)
- Criteri stop: supervisore automatico (drawdown 8%, 3 loss) + manuale (PNL<0 e WR<30% a fine sett. 1)

## 2026-11-17: Strategia Sweep XAUUSD M15 - VALIDATA

### Origine
Derivata dalla ricerca su liquidity sweep (Pattern #6, documentato in RICERCA_SETTIMANALE.md)
e dal test controllato su parametri (sweep depth, bias, TP, sessione).

### Logica (v2 finale)
- **Timeframe**: M15
- **Pattern**: liquidity sweep di swing high/low (5 barre lookback), wick > 0,30×ATR, chiusura di ritorno
- **Bias**: EMA50 H1 (sopra = solo BUY, sotto = solo SELL)
- **Conferma**: entro 3 barre, candela chiude attraverso il corpo dello sweep, range ≥ 0,3×ATR
- **SL**: 0,1×ATR oltre il wick
- **TP**: 2× SL (R:R 1:2)
- **News window**: 30/30 min (NFP 30/60)
- **Sessione**: nessuna (24h)
- **Lotto**: 0,01 (Quarter Kelly su conto 500 €)

### Risultati backtest
| Periodo | PF | Win rate | R:R | Trade | Expectancy |
|---|---|---|---|---|---|
| 2022-2025 (OOS) | 1,17 | 27,07% | 3,11 | 410 | +0,69 € |
| 2026 (OOS finale) | 1,25 | 30,0% | 2,90 | 120 | +2,23 € |

### File
- `strategia_sweep_xau.py` (backtest_lab)
- `run_backtest_sweep_xau.py` (backtest_lab)
- Forward test: `forward_test/sweep_forward.py` + `forward_test/SweepBridge.mq4`

### Forward test
- **Iniziato**: 2026-11-17 19:30
- **Ambiente**: MT4 demo FP Trading 450000065, XAUUSD.r M15
- **Durata prevista**: 8-12 settimane o 30+ trade
- **Criteri**: aderenza ≥ 90%, expectancy > 0, max DD ≤ 0,41%

### Decisioni
- **Lotto fisso 0,01** (Quarter Kelly su conto 500 €). 0,10 è fuori discussione (10% di rischio per trade, insostenibile con 12 perdite consecutive possibili).
- **Nessun indicatore** (solo struttura di prezzo e ATR, che è volatilità, non direzione).
- **Solo SELL/BUY in base a EMA50 H1**, ma EMA50 è l'unico indicatore rimasto (validato dalla ricerca e dai test).

## 2026-12-05: Elephant-Goldfish Model (EGM) — google/elephant-goldfish-model

### 1. INDIVIDUAZIONE
- **Nome**: Elephant-Goldfish Model (EGM)
- **Repository**: https://github.com/google/elephant-goldfish-model
- **Sito**: https://egm.dev/
- **Licenza**: Apache 2.0
- **Versione valutata**: 0.2.0 (pubblicata 4 dicembre 2026)
- **Fonte scoperta**: GitHub trending (NOVITA_ESTERNE.md 2026-12-05)

### 2. DESCRIZIONE
Sistema open-source che organizza la collaborazione tra agenti AI per progettazione, documentazione, sviluppo e revisione del software.

**Principio fondamentale:**
- **ELEPHANT**: conserva il contesto del progetto, elabora le specifiche e organizza il lavoro.
- **GOLDFISH**: esamina documenti e codice con un contesto indipendente, cercando omissioni, errori e presupposti non verificati.
- **DIREZIONE**: decide e approva le scelte importanti.

### 3. VANTAGGI (Soluzioni positive)
**A. Revisione indipendente** — Permette di separare chi realizza un lavoro da chi lo esamina.
**B. Documentazione coerente** — Bootstrap aiuta a creare documentazione del codice. Drift Report confronta documentazione e implementazione per individuare divergenze.
**C. Lavoro rapido** — EGM-Lite è destinato a modifiche contenute, correzioni e interventi rapidi.
**D. Organizzazione delle specifiche** — Brainstorm e Draft aiutano a trasformare idee e requisiti in specifiche operative.
**E. Revisione e correzione** — Review, Review Loop e Resolve organizzano la valutazione indipendente e la gestione delle correzioni.
**F. Nessun costo di licenza** — Progetto distribuito con licenza Apache 2.0. Rimangono eventuali limiti e costi dei modelli AI utilizzati.

### 4. LIMITI E ASPETTI NEGATIVI (Soluzioni negative/esclusioni)
- EGM **non è un modello AI**.
- Non sostituisce Kilo.
- Non sostituisce Open WebUI.
- Non sostituisce FreeLLMAPI.
- Non fornisce autonomamente memoria persistente o un servizio di inferenza.
- Kilo non compare tra gli ambienti ufficialmente elencati come supportati.
- Le revisioni Goldfish richiedono subagenti con contesto realmente indipendente.
- Le revisioni **non sostituiscono test tecnici e verifiche del risultato**.
- I flussi complessi possono richiedere molte chiamate ai modelli, tempo e risorse.
- La versione 0.2.0 dichiara test automatici offline e verifiche di confezionamento, ma **non dimostra il corretto funzionamento di tutte le installazioni e dei flussi sui diversi ambienti**.

### 5. TECNOLOGIE NON ANCORA ADATTE / LIMITI HARDWARE-SOFTWARE
- **Compatibilità con Kilo**: NON VERIFICATA.
- **Compatibilità con la nostra architettura**: DA VERIFICARE.
- **Requisiti hardware**: NESSUNA ESIGENZA DI GPU DEDICATA DIMOSTRATA DAL PROGETTO; restano da valutare i consumi dell'ambiente ospitante.
- **Non classificare EGM come inadatto al nostro hardware senza prove**. Il principale ostacolo attuale non è una incompatibilità hardware dimostrata, ma la mancanza di una verifica concreta dell'integrazione con Kilo.

### 6. CLASSIFICAZIONE NEL NOSTRO ECOSISTEMA
**TECNOLOGIA PROMETTENTE — DA ADATTARE E VERIFICARE**

| Criterio | Valutazione |
|---|---|
| Utilità potenziale | ALTA |
| Compatibilità con Kilo | NON VERIFICATA |
| Compatibilità architettura | DA VERIFICARE |
| Costo di licenza | GRATUITO (Apache 2.0) |
| Costo operativo | DIPENDE DAI MODELLI E DAL NUMERO DI AGENTI |
| Requisiti hardware | NESSUNA GPU DEDICATA RICHIESTA (da confermare) |
| Adozione immediata | NON AUTORIZZATA |
| Sperimentazione futura | CONSIGLIATA |

### 7. POSSIBILI UTILIZZI NEI NOSTRI PROGETTI
**BUSSOLA FINANZIARIA**
- Revisione indipendente delle modifiche.
- Controllo della corrispondenza tra documentazione e codice.
- EGM-Lite per interventi grafici e correzioni.

**AI TRADING**
- Revisione indipendente delle modifiche ai componenti critici.
- Controllo della documentazione rispetto al codice.
- Verifica delle specifiche e delle dipendenze tra moduli.

**SALA RIUNIONI**
- Miglioramento del metodo di preparazione e revisione degli incarichi.
- Separazione tra realizzazione e controllo indipendente.
- Conservazione delle decisioni e delle specifiche approvate.

### 8. DECISIONE E PROSSIMO PASSO
- **Non installare EGM in questa fase**.
- Dopo aver completato le attività prioritarie della Bussola Finanziaria, valutare un'**integrazione pilota isolata con Kilo**.
- Partire da **EGM-Lite e Drift Report**.
- Successivamente verificare se Kilo riesce a utilizzare subagenti indipendenti per la revisione Goldfish.
- Adottare **soltanto le funzioni che dimostrano un vantaggio concreto in qualità, tempo e affidabilità**.

### 9. FONTI
- https://github.com/google/elephant-goldfish-model
- https://github.com/google/elephant-goldfish-model/releases
- https://github.com/google/elephant-goldfish-model/blob/main/docs/index.md
- https://egm.dev/

### 10. CONSEGNA
- **Documento aggiornato**: `/home/carlo/Progetti/AI_Trading/docs/RICERCA_ESITI.md`
- **Sezione inserita**: Nuova voce "2026-12-05: Elephant-Goldfish Model (EGM)" in coda al registro
- **Indici aggiornati**: NOVITA_ESTERNE.md già conteneva riferimento a EGM (2026-12-05)
- **Conferma**: Documentazione esistente mantenuta, non duplicata. Nessun nuovo registro creato.
