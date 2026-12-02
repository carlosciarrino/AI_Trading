# AUDIT_0730_C_OROLOGIO

## Verifica orologio e sincronizzazione temporale AI Trading

Sandbox: `/home/carlo/Progetti/AI_Trading_sandbox`

Vincoli rispettati: nessun file modificato, nessun processo avviato/arrestato, nessun accesso all'originale `/home/carlo/Progetti/AI_Trading`, nessuna operazione MT4, nessuna installazione.

---

## 1. OROLOGI UTILIZZATI PER COMPONENTE

| Componente | File | Orologio usato | Tipo tempo | Righe codice |
|------------|------|----------------|------------|--------------|
| orchestrator | `orchestrator.py` | `datetime.now(timezone.utc)` | UTC consapevole | 50, 718, 751, 613, 621 |
| orchestrator | `orchestrator.py` | `datetime.now()` | Ora locale, senza fuso | 451, 673 |
| orchestrator | `orchestrator.py` | `datetime.fromtimestamp(open_time)` | da timestamp Unix | 451 |
| trigger_engine | `trigger_engine.py` | `datetime.now(timezone.utc).isoformat()` | UTC consapevole | 175 |
| trigger_engine | `trigger_engine.py` | `time.sleep(15)` | intervallo ciclo | 189 |
| technical_agent | `technical_agent.py` | `datetime.now().isoformat()` | Ora locale, senza fuso | 190 |
| technical_agent | `technical_agent.py` | `time.sleep(900)` | intervallo ciclo | 213 |
| volume_agent | `volume_agent.py` | `datetime.now().isoformat()` | Ora locale, senza fuso | 95 |
| volume_agent | `volume_agent.py` | `time.time()` | timestamp Unix | 88 |
| volume_agent | `volume_agent.py` | `time.sleep(60)` | intervallo ciclo | 108 |
| news_agent | `news_agent.py` | `time.ctime()` | Ora locale stringa | 80, 93 |
| news_agent | `news_agent.py` | `time.sleep(600)` | intervallo ciclo | 106 |
| social_agent | `social_agent.py` | `time.ctime()` / `time.time()` | Ora locale / timestamp Unix | 105, 96, 101 |
| social_agent | `social_agent.py` | `time.sleep(600)` | intervallo ciclo | 116 |
| cycle_agent | `cycle_agent.py` | `datetime.now()` | Ora locale, senza fuso | 16 |
| cycle_agent | `cycle_agent.py` | `time.sleep(86400)` | intervallo ciclo | 24 |
| risk_manager | `risk_manager.py` | nessuno | — | — |
| supervisor | `supervisor_agent.py` | `datetime.now().strftime` / `datetime.now().isoformat()` | Ora locale, senza fuso | 80, 209, 226 |
| supervisor | `supervisor_agent.py` | `time.sleep(300)` | intervallo ciclo | 291 |
| reflection_agent | `reflection_agent.py` | `datetime.now()` | Ora locale, senza fuso | 172, 174 |
| reflection_agent | `reflection_agent.py` | `time.sleep(1800)` | intervallo ciclo | 194 |
| experience_agent | `experience_agent.py` | nessuno | — | — |
| experience_agent | `experience_agent.py` | `time.sleep(3600)` | intervallo ciclo | 12 |
| kronos_agent | `kronos_agent.py` | nessuno (solo sleep) | — | — |
| kronos_agent | `kronos_agent.py` | `time.sleep(60)` | intervallo ciclo | 39 |
| nzt_agent | `nzt_agent.py` | `datetime.now(tz)` con pytz Europe/Berlin | fuso Berlino | 19 |
| nzt_agent | `nzt_agent.py` | `time.sleep(60)` | intervallo ciclo | 62 |
| market_anomaly | `market_anomaly_agent.py` | `datetime.now()` / `timedelta` | Ora locale | 102, 32, 72 |
| market_anomaly | `market_anomaly_agent.py` | `time.sleep(3600)` | intervallo ciclo | 129 |
| signal_observer | `signal_observer_agent.py` | `datetime.now().isoformat()` | Ora locale, senza fuso | 60 |
| signal_observer | `signal_observer_agent.py` | `time.sleep(3600)` | intervallo ciclo | 88 |
| strategy_validator | `strategy_validator.py` | `datetime.now().isoformat()` | Ora locale, senza fuso | 52 |
| strategy_validator | `strategy_validator.py` | `time.sleep(3600)` | intervallo ciclo | 60 |
| event_risk | `event_risk.py` | `datetime.now(timezone.utc)` | UTC consapevole | 59 |
| EA MT4 | `AI_BRIDGE_EA.mq4` | `TimeCurrent()` / `Hour()` | orario server MT4 | 194, 71 |
| replay | `replay_clock.py` | `VirtualClock` (orologio virtuale) | Tempo virtuale | tutta la classe |
| backtest | `backtest_finale.py`, `test_manuale.py` | timestamp del CSV | Tempo storico da file | — |
| backtest_sim | `sim_runner.py` | `_dt.datetime.now(timezone.utc).isoformat()` | UTC | 47-53 |

---

## 2. FUSI ORARI: NON COERENTI

Esistono almeno **4 convenzioni di tempo diverse** nel codice sandbox, senza conversione esplicita tra di esse:

1. **UTC consapevole**: `datetime.now(timezone.utc)` — orchestrator (trading hours, venerdì, timestamp decision_log), trigger_engine, event_risk, backtest_sim.
2. **Ora locale senza fuso**: `datetime.now()` / `time.ctime()` / `time.time()` — technical_agent, volume_agent, news_agent, social_agent, cycle_agent, supervisor, reflection, signal_observer, market_anomaly, strategy_validator.
3. **Fuso Berlino**: `pytz.timezone("Europe/Berlin")` — nzt_agent.
4. **Orario server MT4**: `TimeCurrent()` / `Hour()` — EA MT4 (fuso non noto, potrebbe non essere UTC).

### Conseguenze

- I timestamp in `decision_log.jsonl` (scritti da orchestrator con `datetime.now().isoformat()` senza fuso, riga 673) e in `triggers.json` (scritti da trigger_engine con `datetime.now(timezone.utc).isoformat()` con fuso, riga 175) non sono direttamente confrontabili.
- `orchestrator.check_time_stop()` (riga 451) confronta `datetime.now()` (ora locale) con `open_dt = datetime.fromtimestamp(open_time)` (interpretato in ora locale). Coerente solo se sistema e bridge usano lo stesso fuso, non dichiarato.
- `check_friday_profit` / `check_friday_close` (righe 600-640) usano `datetime.now(timezone.utc).weekday()` e `.hour` (UTC). L'EA filtra con `Hour()` (orario MT4, forse non UTC). Se l'orario MT4 non è UTC, il venerdì 15:00/20:00 UTC dell'orchestrator potrebbe non corrispondere al venerdì dell'EA.
- `nzt_agent` usa fuso Berlino mentre tutti gli altri usano locale o UTC: nessun punto di raccordo dichiarato.
- Non è verificabile quale sia l'orario locale del sistema sandbox né l'orario server MT4 (accesso vietato all'ambiente di produzione).

---

## 3. CICLI, SLEEP E INTERVALLI DI AGGIORNAMENTO

| Componente | Intervallo | Ritardo massimo dati |
|------------|-----------|---------------------|
| trigger_engine | 15 s | fino a 15 s |
| volume_agent | 60 s | fino a 60 s |
| kronos_agent | 60 s | fino a 60 s |
| nzt_agent | 60 s | fino a 60 s |
| orchestrator | 300 s (5 min) | fino a 5 min |
| supervisor | 300 s (5 min) | fino a 5 min |
| news_agent | 600 s (10 min) | fino a 10 min |
| social_agent | 600 s (10 min) | fino a 10 min |
| technical_agent | 900 s (15 min) | fino a 15 min |
| reflection_agent | 1800 s (30 min) | fino a 30 min |
| experience_agent | 3600 s (1 h) | non produce output |
| market_anomaly | 3600 s (1 h) | fino a 1 h |
| signal_observer | 3600 s (1 h) | fino a 1 h |
| strategy_validator | 3600 s (1 h) | fino a 1 h |
| cycle_agent | 86400 s (24 h) | fino a 24 h |

### Nessun orologio maestro

Ogni componente ha il proprio ciclo indipendente, non sincronizzato. Non esiste un riferimento temporale comune. I dati usati da orchestrator in un singolo ciclo (ogni 300 s) possono avere età molto diverse:
- segnale ciclo: fino a 24 h vecchio
- segnale tecnico: fino a 15 min vecchio
- segnali news/social: fino a 10 min vecchi
- segnale volume: fino a 60 s vecchio
- trigger: fino a 5 min vecchio (ciclo orchestrator)

---

## 4. DATI VECCHI USATI PER DECIDERE

### Caso critico 1 — segnale ciclo (fino a 24 h)
`cycle_agent.py` esegue `time.sleep(86400)` (riga 24). Aggiorna `cycles_context.txt` una volta al giorno. L'orchestrator lo legge ogni 300 s. Il dato ciclo può avere fino a 24 h di età quando entra nel punteggio `experience`/`cycle`.

### Caso critico 2 — segnale tecnico (fino a 15 min)
`technical_agent.py` esegue `time.sleep(900)` (riga 213). Aggiorna `technical_context.txt` ogni 15 min. L'orchestrator lo legge per i filtri trend/candela ogni 300 s. Dato tecnico fino a 15 min vecchio.

### Caso critico 3 — trigger di mercato (fino a 5 min + rottura percorso)
`trigger_engine` scrive ogni 15 s, ma orchestrator chiama `check_triggers()` ogni 300 s (main loop). Il trigger può avere fino a 5 min di età. Inoltre, a causa della rottura di percorso (trigger_engine scrive in sandbox, orchestrator legge nel percorso originale), il trigger letto potrebbe non essere affatto quello scritto da trigger_engine.

### Caso critico 4 — fresh-check incompatibile
`orchestrator.check_triggers(check_fresh=True)` (riga 164) rifiuta se `triggers.json` ha più di 60 s. Il ciclo orchestrator è 300 s. Un trigger scritto 100 s prima viene scartato come "vecchio" (>60 s), bloccando l'apertura anche se il gate era attivo poco prima.

---

## 5. GESTIONE DI DATI ASSENTI, VECCHI, NON VALIDI

Il codice **non distingue** tra queste categorie. Tratta tutto come neutro o via libera:

| Situazione | Comportamento codice | Classificazione corretta (mancante) |
|------------|---------------------|-------------------------------------|
| `check_triggers()` file assente | eccezione → ritorna `True` (fail-open, riga 170-171) | dato mancante → dovrebbe bloccare |
| `count_open_orders()` eccezione | restituisce 0 (riga 73) | dato mancante → dovrebbe bloccare/allarmare |
| `get_signal()` ogni blocco try/except | assegna `0.0` al segnale mancante (righe 318-391) | dato mancante → trattato come neutro 0.0 |
| `read_bridge_result()` timeout 8 s | restituisce `("timeout", ...)` (riga 667) | errore comunicazione → gestito come none |
| `check_triggers(check_fresh=True)` > 60 s | rifiuta apertura (riga 164-166) | dato vecchio → blocca (corretto, ma soglia incompatibile con ciclo 300 s) |

### Errore sistemico
Dato mancante, dato vecchio, dato non valido e agente non operativo non vengono distinti. Un file di contesto assente viene valutato `0.0` (neutro), equivalente a un segnale reale nullo. Questo viola il principio dell'incarico: "Non classificare un dato mancante come segnale neutro."

---

## 6. RITARDI TRA RACCOLTA, ELABORAZIONE E DECISIONE

| Fase | Intervallo | Ritardo massimo |
|------|-----------|-----------------|
| Raccolta dati mercato (yfinance / technical_agent) | 900 s (tecnico) / 60 s (volume) / 15 s (trigger) | fino a 15 min (tecnico) |
| Elaborazione segnali agenti | 60 s - 86400 s (ciclo 24 h) | fino a 24 h (ciclo) |
| Decisione orchestrator | 300 s (main loop) | fino a 5 min |
| Esecuzione ordine (EA OnTick) | ad ogni tick (reattivo) | pochi secondi |
| Risposta bridge → orchestrator | `read_bridge_result` timeout 8 s | fino a 8 s |

**Dato già vecchio quando usato: SÌ.** Esempi documentati sopra.

---

## 7. TIMESTAMP MANCANTI, ERRATI O NON AGGIORNATI

- `decision_log.jsonl`: timestamp scritto da orchestrator con `datetime.now().isoformat()` senza fuso (riga 673). Non confrontabile con `triggers.json` (UTC).
- `triggers.json`: timestamp UTC da trigger_engine (riga 175), ma orchestrator legge da percorso diverso (rottura B1).
- `audit_status.json`: timestamp da supervisor con `datetime.now().isoformat()` senza fuso (riga 226). Non letto da nessuno.
- `open_time.json`: timestamp scritto da orchestrator con `time.time()` (riga 447) e letto con `datetime.fromtimestamp()` (riga 451). Coerente solo se stesso fuso.
- `account.json` / `volume_data.json` dall'EA: timestamp `TimeCurrent()` dell'EA (orario MT4, non noto).
- `social_history.json`: timestamp `time.time()` da social_agent (riga 97).
- `volume_history.json`: timestamp da volume_agent (riga 88).

Nessun campo "stato qualità dato" (fresco/vecchio/assente/errore) viene passato tra componenti.

---

## 8. REPLAY E OROLOGIO VIRTUALE

### Componenti replay
- `replay_clock.py`: `VirtualClock` con orologio virtuale condiviso. Inietta `datetime` finto nei moduli target tramite `FakeDatetime`.
- `replay_driver.py`: orchestra il replay con orologio virtuale, path jail, bridge simulato.
- `replay_bridge.py`: `ReplayBridge` con timestamp virtuali (entry/exit dal clock condiviso).
- `replay_feed.py`: `IncrementalIndicators` calcola EMA21, RSI14, ATR14 in modo incrementale (solo passato).
- `replay_supervisor.py`: riusa funzioni reali di `supervisor_agent` sotto jail + orologio virtuale.

### Proprietà del replay
- **Nessuna rete**: yfinance disabilitato (fake module che solleva RuntimeError).
- **Nessun MT4**: path jail reindirizza tutti i path originali/MT4 verso directory temporanea.
- **Orologio unico**: un unico `VirtualClock` usato da trigger_engine, bridge e supervisor (iniettato via `clock.fake_datetime()`).
- **Nessun look-ahead**: `IncrementalIndicators` usa solo dati passati (docstring riga 57). Le decisioni usano solo la candela corrente con dati passati.
- **Candela non chiusa**: in produzione `trigger_engine.check_conditions()` usa `yfinance.download(period="1d", interval="15m")` per l'open della candela corrente (riga 129): scarica l'ultimissima candela che potrebbe essere ancora in formazione (dato parziale/incompleto). Nel replay questo rischio non esiste perché i dati sono storici già chiusi.

### Limitazione del replay
- `replay_driver.py` **ri-implementa indipendentemente** la logica gate dell'orchestrator (righe 132-158) invece di importare `orchestrator.py`. Testa una LOGICA DUPLICATA, non il codice reale dell'orchestrator. Se il codice reale cambia, il replay non lo riflette. Rischio di falsi negativi/positivi.
- Il replay è usato solo nei test, non in produzione.

---

## 9. SINCRONIZZAZIONE TRIGGER ENGINE, ORCHESTRATOR, BRIDGE

| Problema | Prova | Percorso/funzione | Conseguenza | Gravità |
|----------|-------|-------------------|-------------|---------|
| Trigger e orchestrator su percorsi diversi | trigger_engine scrive `sandbox/triggers.json` (riga 26); orchestrator legge `/home/carlo/Progetti/AI_Trading/triggers.json` (riga 149) | `trigger_engine.py:26`, `orchestrator.py:149` | Gate di mercato scollegato; orchestrator fail-open se file assente | ALTA |
| Fresh-check 60s vs ciclo 300s | `check_triggers(check_fresh=True)` rifiuta >60s (riga 164); `MAIN_LOOP_SLEEP=300` (riga 25) | `orchestrator.py:164,25` | Aperture bloccate per "trigger vecchio" anche se gate attivo | ALTA |
| Trigger fino a 5 min vecchio | orchestrator legge triggers ogni 300 s | `orchestrator.py:710-728` | Decisione su gate potenzialmente obsoleto | MEDIA |
| Bridge timeout 8s vs ciclo 300s | `read_bridge_result(timeout=8)` (righe 643, 906) | `orchestrator.py:643,906` | Se EA non risponde entro 8s, ordine timeout; attesa 5 min prima di riprovare | MEDIA |
| Nessun orologio maestro tra i tre | cicli indipendenti: trigger 15s, orchestrator 300s, EA OnTick reattivo | tutti i file sopra | Dati non sincronizzati; trigger scritto 20 volte più spesso di quanto orchestrator lo consumi | MEDIA |
| Fusi orari misti | orchestrator UTC + locale; trigger UTC; EA MT4 orario sconosciuto | `orchestrator.py:50,451,673`, `trigger_engine.py:175`, `AI_BRIDGE_EA.mq4:71,194` | Confronti temporali potenzialmente errati (venerdì, time-stop) | ALTA |

---

## 10. AGENTE ATTIVO SENZA PRODURRE RISULTATI (aspetto temporale)

`experience_agent.py` (righe 9-13): ciclo infinito `time.sleep(3600)`. Stampa solo messaggio di avvio. Non scrive file di output. Il supervisor lo vede attivo (processo vivo) ma non produce nulla. Non ha orologio di output né timestamp di ultimo produzione.

---

## 11. SINTESI: ESISTE UN RIFERIMENTO TEMPORALE UNICO?

**NO.** Non esiste un riferimento temporale unico e affidabile.

Ogni componente lavora con tempi differenti:

1. **Fusi orari multipli**: UTC consapevole, ora locale senza fuso, fuso Berlino, orario server MT4 sconosciuto. Nessuna conversione esplicita tra di essi.
2. **Cicli non sincronizzati**: da 15 s (trigger) a 86400 s (ciclo). Nessun orologio maestro.
3. **Dati vecchi usati per decidere**: ciclo fino a 24 h, tecnico fino a 15 min, trigger fino a 5 min.
4. **Dato mancante trattato come neutro**: nessun componente distingue dato aggiornato / vecchio / mancante / non valido / errore di sincronizzazione.
5. **Fresh-check incompatibile**: soglia 60s più restrittiva del ciclo di consumo 300s.
6. **Replay isolato**: l'orologio virtuale esiste solo nei test; in produzione ogni componente ha il proprio tempo.

Il sistema non può garantire che le decisioni dell'orchestrator si basino su informazioni temporalmente coerenti e aggiornate.

---

## 12. RIFERIMENTI A RAPPORTI PRECEDENTI

- `AUDIT_0730_FASE2_COMUNICAZIONI.md`: rotture di percorso che aggravano l'obsolescenza dei dati (trigger, news, cycle, memoria).
- `AUDIT_0730_FASE3_OROLOGIO.md`: analisi dettagliata di fusi orari, fresh-check, dati vecchi, replay con logica duplicata.
- `CONTESTO.md`: MAIN_LOOP_SLEEP=300, filtri venerdì C1/C2, orario London+NY.
- `docs/STATO_SISTEMA.md`: supervisor venv rotto, EA UpdateOrdersFile vuoto.
- `docs/PENDENZE.md`: P067 (cycle_agent no flush), P070 (open_time.json non pulito), P071 (check_break_even riscrittura SL).

Fine rapporto. Non sono state apportate modifiche. Attendere prossimo incarico.