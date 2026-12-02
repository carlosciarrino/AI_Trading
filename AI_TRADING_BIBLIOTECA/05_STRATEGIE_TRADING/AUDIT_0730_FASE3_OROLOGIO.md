# AUDIT_0730_FASE3_OROLOGIO

## Orologi usati da ogni componente

| Componente | File | Orologio usato | Tipo di tempo | Fuso / note |
|------------|------|----------------|---------------|-------------|
| orchestrator | `orchestrator.py` | `datetime.now(timezone.utc)` (righe 50, 718, 751, 613, 621), `datetime.now()` (righe 451, 673, 463-465 via yfinance) | Ora reale UTC (per trading hours, venerdì, timestamp decision_log) e ora locale (time_stop riga 451, write_decision riga 673) | Misto UTC/locale. `write_decision` usa `datetime.now().isoformat()` SENZA fuso (ora locale del sistema, riga 673). |
| trigger_engine | `trigger_engine.py` | `datetime.now(timezone.utc).isoformat()` (riga 175) | Ora reale UTC | Coerente UTC. |
| technical_agent | `technical_agent.py` | `datetime.now().isoformat()` (riga 190) | Ora locale, senza fuso | Senza fuso orario. |
| volume_agent | `volume_agent.py` | `datetime.now().isoformat()` (riga 95), `time.time()` (riga 88) | Ora locale / timestamp Unix | Misto. |
| news_agent | `news_agent.py` | `time.ctime()` (righe 80, 93) | Ora locale, stringa leggibile | Senza fuso. |
| social_agent | `social_agent.py` | `time.ctime()` (riga 105), `time.time()` (righe 96, 101) | Ora locale / timestamp Unix | Misto. |
| cycle_agent | `cycle_agent.py` | `datetime.now()` (riga 16) | Ora locale, senza fuso | Senza fuso. |
| risk_manager | `risk_manager.py` | nessun orologio (usa solo dati account) | — | — |
| supervisor | `supervisor_agent.py` | `datetime.now().strftime` (riga 80), `datetime.now().isoformat()` (righe 209, 226) | Ora locale, senza fuso | Senza fuso. |
| reflection_agent | `reflection_agent.py` | `datetime.now()` (righe 172, 174) | Ora locale, senza fuso | Senza fuso. |
| experience_agent | `experience_agent.py` | nessun orologio | — | — |
| kronos_agent / nzt_agent | `kronos_agent.py`, `nzt_agent.py` | `datetime.now(tz)` con pytz Europe/Berlin (nzt riga 19) | Ora reale con fuso | nzt usa fuso Berlino; kronos non usa orologio. |
| market_anomaly | `market_anomaly_agent.py` | `datetime.now()` (riga 102), `timedelta` (righe 32, 72) | Ora locale | Senza fuso. |
| signal_observer | `signal_observer_agent.py` | `datetime.now().isoformat()` (riga 60) | Ora locale, senza fuso | Senza fuso. |
| EA MT4 | `AI_BRIDGE_EA.mq4` | `TimeCurrent()` (riga 194 per timestamp account.json), `Hour()` (riga 71 per filtro orario) | Ora del server MT4 / ora locale terminale | Fuso = orario server MT4 (non specificato, potrebbe non essere UTC). |
| replay | `replay_clock.py` | `VirtualClock` con orologio virtuale (inietta `datetime` finto) | Tempo virtuale | Usato solo nei test replay, NON in produzione. |
| backtest | `backtest_finale.py`, `test_manuale.py` | timestamp del CSV (`pd.to_datetime`) | Tempo storico dai dati | Tempo virtuale/statico da file. |

---

## COERENZA FUSI ORARI

**NON coerente.** Esistono tre convenzioni di tempo diverse nel codice sandbox:
1. `datetime.now(timezone.utc)` — UTC consapevole (orchestrator per trading hours/venerdì, trigger_engine).
2. `datetime.now()` / `time.ctime()` / `time.time()` — ora locale del sistema, SENZA fuso (technical_agent, volume_agent, news_agent, social_agent, cycle_agent, supervisor, reflection, signal_observer, market_anomaly).
3. `pytz.timezone("Europe/Berlin")` — fuso Berlino (nzt_agent).
4. `TimeCurrent()` / `Hour()` dell'EA — orario server MT4 (non noto, potrebbe non essere UTC).

**Conseguenze:**
- L'orchestrator confronta `datetime.now()` (locale, `check_time_stop` riga 451) con `open_time` scritto da `time.time()` (Unix timestamp, ponte/bridge). `datetime.fromtimestamp(open_time)` interpreta il timestamp in ora locale → coerente tra loro se sistema e bridge usano lo stesso fuso, ma non dichiarato.
- `write_decision` (riga 673) usa `datetime.now().isoformat()` senza fuso, mentre `trigger_engine` usa `datetime.now(timezone.utc).isoformat()` con fuso. I timestamp in `decision_log.jsonl` e in `triggers.json` non sono direttamente confrontabili (uno con fuso, uno senza).
- `technical_agent`, `news_agent`, `social_agent`, `cycle_agent`, `supervisor`, `reflection`, `signal_observer`, `market_anomaly` usano ora locale senza fuso. Se il sistema cambia fuso (es. estate/solare), i timestamp si spostano di un'ora senza indicazione.

**Non è verificabile** quale sia l'orario locale del sistema sandbox né l'orario server MT4, perché non si può accedere all'ambiente di produzione (divieto).

---

## CONVERSIONI ERRATE

Non sono state trovate conversioni esplicite sbagliate nel codice letto, ma esistono **rischi di conversione implicita**:

1. `orchestrator.check_time_stop()` (riga 451): `datetime.now() - open_dt > timedelta(hours=24)`. `open_dt = datetime.fromtimestamp(open_time)`. `open_time` scritto dal bridge con `now.timestamp()` (replay_bridge riga 128, sim_bridge riga 125) o dall'EA. Se i due lati usano fusi diversi, il confronto 24h è sbagliato.
2. `orchestrator.check_triggers(check_fresh=True)` (righe 161-163): `datetime.fromisoformat(ts_str.replace('Z', '+00:00'))` vs `datetime.now(timezone.utc)`. Coerente (entrambi UTC) se `ts_str` ha fuso UTC. `trigger_engine` scrive `datetime.now(timezone.utc).isoformat()` che include `+00:00` → coerente. Ma orchestrator legge triggers.json dal percorso ORIGINALE (rottura FASE2), quindi potrebbe leggere un file scritto da un altro componente con fuso diverso.
3. `supervisor.check_financial_limits()`: usa `balance` vs `equity` per perdita giornaliera, non un timestamp di inizio giornata. Non c'è nozione di "giorno di trading" coerente con fusi diversi.
4. `check_friday_profit` / `check_friday_close` (righe 600-640): usano `datetime.now(timezone.utc).weekday()` e `.hour` (UTC). L'EA filtra per `Hour()` (orario MT4, forse non UTC). Se l'orario MT4 non è UTC, il venerdì 15:00/20:00 UTC dell'orchestrator potrebbe non corrispondere al venerdì dell'EA.

---

## RITARDI TRA RACCOLTA, ELABORAZIONE E DECISIONE

| Fase | Intervallo | Ritardo massimo |
|------|-----------|-----------------|
| Raccolta dati mercato (yfinance / technical_agent) | 900s (tecnico) / 60s (volume) / 15s (trigger) | fino a 15 min (tecnico) |
| Elaborazione segnali agenti | 60s-86400s (ciclo 24h!) | fino a 24h (ciclo) |
| Decisione orchestrator | 300s (main loop) | fino a 5 min |
| Esecuzione ordine (EA OnTick) | ad ogni tick (reattivo) | pochi secondi |
| Risposta bridge → orchestrator | `read_bridge_result` timeout 8s | fino a 8s |

**Dato già vecchio quando usato**: SÌ. Esempi:
- `cycle_agent` aggiorna `cycles_context.txt` una volta ogni 24h (riga 24: `time.sleep(86400)`). L'orchestrator lo legge ogni 5 min. Il dato ciclo può avere fino a 24h di età quando entra nel punteggio.
- `technical_agent` aggiorna ogni 15 min. L'orchestrator usa `technical_context.txt` per i filtri trend/candela ogni 5 min. Dato tecnico fino a 15 min vecchio.
- `trigger_engine` gira ogni 15s, ma orchestrator chiama `check_triggers()` ogni 5 min (main loop). Il trigger può avere fino a 5 min di età. Inoltre `check_triggers(check_fresh=True)` rifiuta se il trigger ha più di 60s (riga 164): dato che l'orchestrator dorme 5 min tra un ciclo e l'altro, il trigger letto alla seconda chiamata (prima di aprire) potrebbe avere quasi 5 min di età → verrebbe RIFIUTATO come "vecchio" (>60s), bloccando l'apertura anche se il gate era attivo poco prima.

---

## CICLI DI AGGIORNAMENTO COERENTI?

**NO.** Gli intervalli vanno da 15s (trigger) a 86400s (ciclo) passando per 60s, 600s, 900s, 1800s, 3600s, 300s. Non c'è un orologio maestro comune. Ogni componente ha il proprio ciclo indipendente, non sincronizzato.

Particolarmente critico:
- `trigger_engine.sleep(15)` vs orchestrator `MAIN_LOOP_SLEEP = 300`: il trigger si aggiorna 20 volte più spesso dell'orchestrator che lo consuma.
- `cycle_agent.sleep(86400)`: il segnale ciclo è statico per un giorno intero.
- `experience_agent.sleep(3600)`: non produce nulla.

---

## SLEEP / TIMER / INTERVALLI INCOMPATIBILI

Incompatibilità rilevata:
- `check_triggers(check_fresh=True)` soglia 60s (riga 164) vs orchestrator loop 300s (riga 25 `MAIN_LOOP_SLEEP = 300`). Il fresh-check è più restrittivo del ciclo di consumo: un trigger scritto 100s prima viene scartato come vecchio, anche se l'orchestrator lo legge solo ogni 300s.
- `read_bridge_result` timeout 8s (righe 643, 906) vs loop 300s: se l'EA non risponde entro 8s, l'ordine è considerato timeout e l'orchestrator aspetta 5 min prima di riprovare.
- `trigger_engine` ogni 15s ma orchestrator legge triggers da percorso diverso (rottura FASE2) → il trigger non è mai letto, indipendentemente dalla frequenza.

---

## IL SISTEMA PUÒ PRENDERE DECISIONI USANDO INFORMAZIONI NON AGGIORNATE?

**SÌ.** Diversi casi:
1. Segnale ciclo: fino a 24h vecchio (cycle_agent 86400s).
2. Segnale tecnico: fino a 15 min vecchio (technical_agent 900s).
3. Trigger di mercato: fino a 5 min vecchio (orchestrator loop 300s), e potenzialmente letto da un file che trigger_engine non scrive (rottura FASE2).
4. `orders.json` / `account.json`: se l'EA non li scrive (EA `UpdateOrdersFile` vuoto), l'orchestrator lavora su dati assenti o vecchi e crede che non ci siano posizioni aperte.

---

## REPLAY E OROLOGIO VIRTUALE

- `replay/replay_clock.py` implementa `VirtualClock` con orologio virtuale condiviso. Usato da `replay_driver.py` per il test storico. **È usato solo nei test di replay, non in produzione.**
- Il replay usa un unico tempo virtuale per trigger_engine, bridge e supervisor (iniettato via `clock.fake_datetime()`). Coerente internamente.
- `replay_driver.py` **ri-implementa indipendentemente** la logica gate dell'orchestrator (righe 132-158) invece di importare `orchestrator.py`. Quindi il replay testa una LOGICA DUPLICATA, non il codice reale dell'orchestrator. Se il codice reale cambia, il replay non lo riflette. Questo è un rischio di falsi negativi/positivi nei test.
- `backtest_sim/sim_runner.py` esegue il vero `orchestrator.py` come subprocesso ma sposta/ripristina i file reali della cartella MT4 Files (righe 101-120). Interagisce con percorsi reali esterni alla sandbox.

---

## LOOK-AHEAD NEI TEST

- `replay_feed.IncrementalIndicators` calcola EMA, RSI, ATR in modo incrementale "solo passato" (docstring riga 57). Non usa candele future. Nessun look-ahead evidente nel replay.
- `backtest_finale.py` e `test_manuale.py` iterano le candele storiche in ordine e decidono sulla candela corrente con dati passati (shift). Non usano dati futuri. Nessun look-ahead evidente.
- Tuttavia, `trigger_engine.check_conditions()` in produzione usa `yfinance.download(period="1d", interval="15m")` per l'open della candela corrente (riga 129): scarica l'ultimissima candela che potrebbe essere ancora in formazione (dato parziale/incompleto). Rischio di usare un prezzo di open/candela non definitiva (look-ahead implicito su dati in tempo reale non chiusi).

---

## DISTINZIONE DATO AGGIORNATO / VECCHIO / ASSENTE / ERRORE / AGENTE NON OPERATIVO

Nel codice non esiste una distinzione esplicita e coerente. Esempi:
- `check_triggers()`: file assente → eccezione → ritorna `True` (fail-open, tratta l'assenza come "vai"). Dato assente ≠ blocco.
- `count_open_orders()`: eccezione → restituisce `0` (tratta errore/assenza come 0 ordini).
- `get_signal()`: ogni blocco try/except assegna `0.0` al segnale mancante (news, social, cycle, volume, experience). Un dato assente viene trattato come `0.0` (neutro), non come errore. **Dato neutro trattato come equivalente a dato mancante** (contrario al principio dell'incarico).
- `read_bridge_result()`: restituisce `("timeout", ...)` dopo 8s se l'EA non risponde. Errore di comunicazione distinto, ma gestito solo come `action_taken="none"`.
- `supervisor.agent_alive()`: distingue solo processo vivo/morto, non se l'agente produce output.
- Non esiste un campo "stato qualità dato" (fresco/vecchio/assente/errore) passato tra componenti.

---

## SOMMARIO FASE3

Problemi di tempo/sincronizzazione individuati:
1. **Fusi orari misti**: UTC consapevole, ora locale senza fuso, fuso Berlino, orario MT4 sconosciuto. Nessuna coerenza garantita.
2. **Dati vecchi usati per decidere**: ciclo fino a 24h, tecnico fino a 15 min, trigger fino a 5 min.
3. **Incompatibilità fresh-check**: soglia 60s (trigger fresco) vs loop orchestrator 300s → il trigger può essere scartato come vecchio prima ancora di essere letto.
4. **Nessun orologio maestro**: ogni componente ha ciclo indipendente non sincronizzato.
5. **Dato assente trattato come neutro (0.0)**: news/social/cycle/volume/experience mancanti vengono valutati 0.0 invece che come errore.
6. **Replay testa logica duplicata**: `replay_driver.py` non importa `orchestrator.py`, quindi non valida il codice reale.
7. **Candela in formazione**: trigger_engine usa yfinance candela corrente non chiusa (rischio dato parziale).
8. **Non verificabile**: orario locale sistema, orario server MT4, fuso effettivo in produzione (accesso vietato).
