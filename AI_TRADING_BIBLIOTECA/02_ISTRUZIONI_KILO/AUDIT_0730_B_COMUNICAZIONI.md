# AUDIT_0730_B_COMUNICAZIONI

## Verifica comunicazioni tra componenti AI Trading

Sandbox: `/home/carlo/Progetti/AI_Trading_sandbox`

Vincoli rispettati: nessun file modificato, nessun processo avviato/arrestato, nessun accesso all'originale `/home/carlo/Progetti/AI_Trading`, nessuna operazione MT4.

---

## 1. CANALI DI COMUNICAZIONE IDENTIFICATI

Il sistema usa due famiglie di canali:

### 1.1 File condivisi (canale principale tra Python e MT4)

| File | Produttore | Consumatore | Percorso nel codice | Formato |
|------|-----------|-------------|---------------------|---------|
| AI_BRIDGE_CMD.txt | orchestrator.py | EA MT4 (OnTick) | `~/Scrivania/XM MT4/MQL4/Files/AI_BRIDGE_CMD.txt` | testo `buy|sell lots sl_pips tp_pips` / `close ticket` |
| AI_BRIDGE_RES.txt | EA MT4 (OnTick) | orchestrator.py (`read_bridge_result`) | `~/Scrivania/XM MT4/MQL4/Files/AI_BRIDGE_RES.txt` | testo `OK: ticket` / `ERR: errore` |
| orders.json | EA MT4 (documentato, ma `UpdateOrdersFile()` vuoto nel .mq4 sandbox) | orchestrator, risk_manager, reflection_agent, supervisor | MT4 Files `orders.json` | JSON lista ordini |
| account.json | EA MT4 (OnTimer, 5s) | orchestrator, risk_manager, supervisor, web_app | MT4 Files `account.json` | JSON conto |
| volume_data.json | EA MT4 (OnTimer, 5s) | trigger_engine, volume_agent, technical_agent | MT4 Files `volume_data.json` | JSON `{volume, price}` |
| sl_commands.json | orchestrator (`write_sl_command`) | EA MT4 (documentato, lettura esplicita NON visibile nel .mq4 sandbox) | MT4 Files `sl_commands.json` | JSON array `{ticket, new_sl}` |
| open_time.json | orchestrator (`check_time_stop`) | orchestrator (`check_time_stop`) | MT4 Files `open_time.json` | JSON `{ticket: timestamp}` |
| ea_params.json | EA MT4 (documentato) | orchestrator (`get_max_orders`) | MT4 Files `ea_params.json` | JSON `{MaxOrders, ...}` |

### 1.2 File di contesto (canale agenti → orchestrator)

| File | Produttore | Consumatore | Percorso nel codice | Frequenza |
|------|-----------|-------------|---------------------|-----------|
| news_context.txt | news_agent.py | orchestrator.py (`get_signal`) | `~/AI_Trading/news_context.txt` (news_agent) vs `/home/carlo/Progetti/AI_Trading/news_context.txt` (orchestrator) | 600s |
| social_context.txt | social_agent.py | orchestrator.py (`get_signal`) | `~/Progetti/AI_Trading/social_context.txt` | 600s |
| cycles_context.txt | cycle_agent.py | orchestrator.py (`get_signal`) | `~/AI_Trading/cycles_context.txt` (cycle_agent) vs `/home/carlo/Progetti/AI_Trading/cycles_context.txt` (orchestrator) | 86400s |
| volume_context.txt | volume_agent.py | orchestrator.py (`get_signal`) | `~/Progetti/AI_Trading/volume_context.txt` | 60s |
| technical_context.txt | technical_agent.py | orchestrator (filtri, trigger_engine) | `/home/carlo/Progetti/AI_Trading/technical_context.txt` | 900s |
| trading_memory.md | reflection_agent.py | orchestrator.py (`get_signal`) | `~/AI_Trading/trading_memory.md` (reflection) vs `/home/carlo/Progetti/AI_Trading/trading_memory.md` (orchestrator) | 1800s |

### 1.3 File di stato e gate (canale trigger → orchestrator)

| File | Produttore | Consumatore | Percorso nel codice | Frequenza |
|------|-----------|-------------|---------------------|-----------|
| triggers.json | trigger_engine.py | orchestrator.py (`check_triggers`) | sandbox: `sandbox/triggers.json` (trigger_engine) vs `/home/carlo/Progetti/AI_Trading/triggers.json` (orchestrator) | 15s |
| event_risk.json | event_risk.py | orchestrator.py (`main`) | `/home/carlo/Progetti/AI_Trading/event_risk.json` | non avviato da start_all.sh |
| decision_log.jsonl | orchestrator.py | reflection_agent.py (`load_decision_context`) | orchestrator scrive `/home/carlo/Progetti/AI_Trading/decision_log.jsonl` | evento |

### 1.4 Canali di controllo e supervisione

| File / Canale | Produttore | Consumatore | Percorso | Frequenza |
|--------------|-----------|-------------|----------|-----------|
| audit_status.json | supervisor_agent.py (`write_audit`) | nessuno lettore attivo nel codice sandbox | `~/Progetti/AI_Trading/audit_status.json` | 300s |
| ALERT.md | supervisor_agent.py (`write_alert`) | nessuno (letto manualmente) | `~/Progetti/AI_Trading/docs/ALERT.md` | evento blocco |
| restart_log.json | supervisor_agent.py (storico v3, ora dismesso) | nessuno | `~/Progetti/AI_Trading/restart_log.json` | evento |
| processi `ps` | sistema | supervisor_agent.py (`agent_alive`) | output di `ps -eo comm,args` | 300s |
| tmux sessioni | sistema | web_app.py (`tmux_sessions`), supervisor | `tmux list-sessions` | on demand / 300s |

---

## 2. ANOMALIE DI COMUNICAZIONE INDIVIDUATE

### Anomalia B1 — triggers.json: produttore e consumatore usano percorsi diversi (ROTTURA A)

- **Componente coinvolto**: trigger_engine.py (produttore) ↔ orchestrator.py (consumatore)
- **Percorso e funzione**: trigger_engine riga 26 scrive `OUTPUT_JSON = os.path.join(BASE, "triggers.json")` → sandbox (`/home/carlo/Progetti/AI_Trading_sandbox/triggers.json`). orchestrator riga 149 legge `triggers_path = "/home/carlo/Progetti/AI_Trading/triggers.json"` (percorso originale, fuori sandbox).
- **Informazione che dovrebbe essere trasmessa**: `{"timestamp", "market_open", "trade_allowed", "reason}` — gate di mercato (volume spike, candela forte, trend EMA21).
- **Informazione effettivamente trasmessa**: nulla raggiunge l'orchestrator. Il trigger_engine scrive in sandbox, l'orchestrator legge nel percorso originale dove il file probabilmente non esiste o è residuo.
- **Errore individuato**: disallineamento di percorso scrittura/lettura. L'orchestrator, se il file è assente, cattura eccezione e ritorna `True` (fail-open, riga 170-171) → commercia senza gate di mercato.
- **Conseguenza sul funzionamento**: il gate trigger_engine è scollegato dal decisore. Nessuna validazione volume/candela/trend influenza l'apertura ordini.

### Anomalia B2 — news_context.txt: percorsi diversi tra news_agent e orchestrator (ROTTURA B)

- **Componente coinvolto**: news_agent.py (produttore) ↔ orchestrator.py (consumatore)
- **Percorso e funzione**: news_agent riga 9 scrive `CONTEXT_PATH = os.path.expanduser("~/AI_Trading/news_context.txt")` → `/home/carlo/AI_Trading/news_context.txt`. orchestrator riga 310 legge `/home/carlo/Progetti/AI_Trading/news_context.txt`.
- **Informazione che dovrebbe essere trasmessa**: `Sentiment: positivo|negativo|neutro` + titoli macro → punteggio `news` (-0.3/0/+0.3).
- **Informazione effettivamente trasmessa**: nulla arriva dall'agente attivo. L'orchestrator legge un percorso diverso (potenzialmente un file residuo o assente).
- **Errore individuato**: due radici di progetto diverse (`/home/carlo/AI_Trading` vs `/home/carlo/Progetti/AI_Trading`). news_agent scrive in `/home/carlo/AI_Trading/`, orchestrator legge in `/home/carlo/Progetti/AI_Trading/`.
- **Conseguenza sul funzionamento**: il segnale news è sempre 0.0 (neutro) o legge dati vecchi/inesistenti. Peso 0.10 in orchestrator inutilizzato.

### Anomalia B3 — cycles_context.txt: percorsi diversi tra cycle_agent e orchestrator (ROTTURA C)

- **Componente coinvolto**: cycle_agent.py (produttore) ↔ orchestrator.py (consumatore)
- **Percorso e funzione**: cycle_agent riga 4 scrive `CYCLES_PATH = os.path.expanduser("~/AI_Trading/cycles_context.txt")` → `/home/carlo/AI_Trading/cycles_context.txt`. orchestrator riga 332 legge `/home/carlo/Progetti/AI_Trading/cycles_context.txt`.
- **Informazione che dovrebbe essere trasmessa**: media prezzo mensile (stagionalità 5 anni) → punteggio `cycle` (-0.2/0/+0.2).
- **Informazione effettivamente trasmessa**: nulla raggiunge l'orchestrator.
- **Errore individuato**: disallineamento radice progetto. cycle_agent scrive in `/home/carlo/AI_Trading/`, orchestrator legge in `/home/carlo/Progetti/AI_Trading/`.
- **Conseguenza sul funzionamento**: il segnale ciclo è sempre 0.0. Peso 0.15 inutilizzato. Dati possono avere fino a 24h di età anche se arrivassero (cycle_agent dorme 86400s).

### Anomalia B4 — trading_memory.md / decision_log.jsonl: reflection ↔ orchestrator disallineati (ROTTURA D)

- **Componente coinvolto**: reflection_agent.py ↔ orchestrator.py
- **Percorso e funzione**: reflection_agent riga 6 scrive `MEMORY_PATH = ~/AI_Trading/trading_memory.md` e riga 7 `DECISION_LOG = ~/AI_Trading/decision_log.jsonl` → `/home/carlo/AI_Trading/`. orchestrator riga 365 legge `/home/carlo/Progetti/AI_Trading/trading_memory.md` e riga 18 scrive `DECISION_LOG = /home/carlo/Progetti/AI_Trading/decision_log.jsonl`.
- **Informazione che dovrebbe essere trasmessa**: reflection legge le decisioni chiuse di orchestrator, genera lezioni, scrive `trading_memory.md`; orchestrator legge `trading_memory.md` per punteggio `experience`.
- **Informazione effettivamente trasmessa**: nulla. reflection non legge le decisioni dell'orchestrator (percorso diverso) e non scrive la memoria che orchestrator consulta.
- **Errore individuato**: disallineamento radice progetto su entrambi i file. Il segnale experience (`-0.2` fisso osservato nei log storici) non è aggiornato da riflessioni reali.
- **Conseguenza sul funzionamento**: il segnale experience è statico o basato su dati vecchi. Peso 0.30 (il più alto) basato su memoria non aggiornata.

### Anomalia B5 — orders.json: nessun produttore attivo (ROTTURA E)

- **Componente coinvolto**: EA MT4 (`AI_BRIDGE_EA.mq4`) ↔ orchestrator.py, risk_manager.py, reflection_agent.py, supervisor_agent.py
- **Percorso e funzione**: MT4 Files `orders.json`. L'EA dovrebbe scriverlo, ma `UpdateOrdersFile()` nel .mq4 sandbox è intenzionalmente vuoto (righe 201-204: "Intentionally left empty as per instructions: do not touch orders.json").
- **Informazione che dovrebbe essere trasmessa**: stato ordini aperti/chiusi, ticket, prezzo, SL, TP, PNL, azione.
- **Informazione effettivamente trasmessa**: nessuna. Nessun componente in sandbox risulta scrivere `orders.json`.
- **Errore individuato**: `count_open_orders()` in orchestrator (riga 64) su eccezione restituisce 0. `get_open_order()` su eccezione restituisce None. `risk_manager.check_side_limit()` su eccezione passa (non blocca).
- **Conseguenza sul funzionamento**: orchestrator crede di avere 0 ordini aperti anche se MT4 ne ha uno. Rischio aperture duplicate, mancata gestione posizione esistente, conteggio errato per check_side_limit.

### Anomalia B6 — sl_commands.json: produttore presente, consumatore non verificato (ROTTURA F)

- **Componente coinvolto**: orchestrator.py (`write_sl_command`) ↔ EA MT4
- **Percorso e funzione**: MT4 Files `sl_commands.json`. orchestrator scrive comandi `{ticket, new_sl}` per break-even e trailing stop. Il .mq4 sandbox non mostra lettura esplicita di `sl_commands.json` né `OrderModify`.
- **Informazione che dovrebbe essere trasmessa**: nuove quote SL per ticket aperto.
- **Informazione effettivamente trasmessa**: scritta da orchestrator, ma non verificabile che l'EA la legga e applichi.
- **Errore individuato**: assenza di lettura esplicita di `sl_commands.json` nell'EA .mq4 disponibile in sandbox. Non si può escludere che l'EA in produzione (v3.5-bis fuori sandbox) lo faccia, ma nel codice sandbox non c'è prova.
- **Conseguenza sul funzionamento**: gestione dinamica SL (break-even, trailing) scrivibile ma potenzialmente ineseguita. O8 (break-even, C1, C2) potrebbe non avere effetto sui prezzi reali.

### Anomalia B7 — event_risk.json: produttore non avviato

- **Componente coinvolto**: event_risk.py (produttore) ↔ orchestrator.py (consumatore)
- **Percorso e funzione**: `/home/carlo/Progetti/AI_Trading/event_risk.json`. event_risk.py scrive `{"timestamp", "block", "reason", "events}`. orchestrator riga 732 legge e blocca se `block=True`.
- **Informazione che dovrebbe essere trasmessa**: blocco trading se evento macro High entro 2h prima / 1h dopo.
- **Informazione effettivamente trasmessa**: non verificabile. `event_risk.py` NON è elencato in `start_all.sh` (righe 6-26) → non risulta avviato in produzione. Il file potrebbe non esistere o essere vecchio.
- **Errore individuato**: produttore non schedulato/avviato. orchestrator legge il file in `try/except` (riga 731-739): se assente, passa senza bloccare (fail-open).
- **Conseguenza sul funzionamento**: nessun blocco per notizie macro imminenti anche se dovrebbero esserci. Il canale esiste nel codice ma non è alimentato.

### Anomalia B8 — audit_status.json: prodotto da nessuno letto

- **Componente coinvolto**: supervisor_agent.py (`write_audit`) ↔ nessun lettore attivo
- **Percorso e funzione**: `~/Progetti/AI_Trading/audit_status.json`. supervisor scrive stato agenti, limiti finanziari, `has_issue` ogni 300s.
- **Informazione che dovrebbe essere trasmessa`: stato di ogni agente, esito limiti finanziari, alert.
- **Informazione effettivamente trasmessa**: il file viene scritto, ma nessun componente nel codice sandbox lo legge. web_app.py ha `read_audit()` (riga 50-51) e `AUDIT_JSON` (riga 21) ma punta a `audit_status.json` nella cartella di web_app (sandbox root), non al percorso del supervisor (`~/Progetti/AI_Trading/audit_status.json`). Anche se coincidessero, il file non è presente in sandbox.
- **Errore individuato**: produttore e (potenziale) consumatore su percorsi diversi; nessun lettore attivo confermato nel codice sandbox.
- **Conseguenza sul funzionamento**: il supervisore produce report di salute che nessuno consuma automaticamente. La dashboard web potrebbe mostrare stato vuoto o errato.

### Anomalia B9 — experience_agent attivo ma non produce informazioni

- **Componente coinvolto**: experience_agent.py
- **Percorso e funzione**: ciclo infinito `time.sleep(3600)` (riga 12). Commento righe 3-5: "La memoria vera è in trading_memory.md, gestita da reflection_agent. Questo agente non scrive più in experiences.json." Stampa solo messaggio di avvio.
- **Informazione che dovrebbe essere trasmessa**: segnale `experience` per orchestrator (peso 0.30).
- **Informazione effettivamente trasmessa**: nessuna. L'agente non scrive file di output.
- **Errore individuato**: processo vivo ma output nullo. Il supervisor lo vede come attivo (processo python3 vivo) ma non produce informazioni utili per il trading.
- **Conseguenza sul funzionamento**: il segnale experience in orchestrator legge `trading_memory.md` (scritto da reflection_agent, non da experience_agent). experience_agent è un involucro vuoto. Rischio di falso positivo di supervisione.

### Anomalia B10 — orchestrator riceve segnali specialisti solo parzialmente

- **Componente coinvolto**: orchestrator.py (`get_signal`) ↔ news_agent, social_agent, cycle_agent, volume_agent, reflection_agent
- **Percorso e funzione**: `get_signal()` (righe 307-430) legge 5 file contesto e calcola punteggi pesati.
- **Informazione che dovrebbe essere trasmessa**: punteggi news, social, cycle, volume, experience aggiornati e coerenti.
- **Informazione effettivamente trasmessa**: 
  - social: OK (stesso percorso) ma dati possono avere fino a 10 min di età.
  - volume: OK (stesso percorso) ma dati possono avere fino a 60s di età.
  - news: ROTTO (percorso diverso, vedi B2).
  - cycle: ROTTO (percorso diverso, vedi B3).
  - experience: ROTTO (percorso diverso, vedi B4).
- **Errore individuato**: 3 dei 5 segnali specialisti non raggiungono l'orchestrator a causa di disallineamento percorsi. I 2 che arrivano (social, volume) possono essere vecchi fino a 10 min.
- **Conseguenza sul funzionamento**: il punteggio composito è basato su segnali incompleti e potenzialmente obsoleti. La decisione BUY/SELL/HOLD non riflette realmente lo stato dei specialisti.

### Anomalia B11 — Incompatibilità tra metrica calcolata e metrica usata per decidere

- **Componente coinvolto**: orchestrator.py (`get_signal`)
- **Percorso e funzione**: righe 392-404 calcolano `final_score` con pesi (news 0.1, social 0.15, cycle 0.15, volume 0.3, experience 0.3). Righe 409-423 decidono BUY/SELL/HOLD usando `bull_score` vs `bear_score` (somma NON pesata di segnali positivi/negativi) con margine 0.05.
- **Informazione che dovrebbe essere trasmessa**: decisione coerente con `final_score` pesato (soglie documentate in CONTEXT.md: >+0.10 BUY, <-0.10 SELL).
- **Informazione effettivamente trasmessa**: decisione basata su somma grezza non pesata, ignorando completamente `final_score`.
- **Errore individuato**: `final_score` viene calcolato, stampato e loggato, ma NON usato per la decisione. La decisione usa `bull_score`/`bear_score` con logica diversa.
- **Conseguenza sul funzionamento**: incoerenza tra contratto documentato (CONTESTO.md sez 3b) e codice effettivo. I pesi configurati (es. experience 0.30) non influenzano la decisione reale.

### Anomalia B12 — Divergenza pesi documentati vs codice

- **Componente coinvolto**: orchestrator.py (`get_signal`, righe 392-398) vs CONTESTO.md (sez 3b)
- **Percorso e funzione**: pesi di `get_signal`.
- **Informazione che dovrebbe essere trasmessa**: pesi news 0.20, social 0.20, cycle 0.15, volume 0.25, experience 0.20 (documentati).
- **Informazione effettivamente trasmessa**: pesi nel codice news 0.10, social 0.15, cycle 0.15, volume 0.30, experience 0.30. Somma = 1.00 ma distribuzione diversa.
- **Errore individuato**: CONTESTO.md sez 3b riporta pesi diversi dal codice. Nessuna indicazione di quale sia la versione corretta.
- **Conseguenza sul funzionamento**: il comportamento del sistema non corrisponde alla documentazione. Non è verificabile quale peso effettivamente guidi le decisioni.

### Anomalia B13 — fail-open su dati assenti (contesto e ordini)

- **Componente coinvolto**: orchestrator.py (`check_triggers`, `count_open_orders`, `get_signal`)
- **Percorso e funzione**: 
  - `check_triggers()` riga 170-171: eccezione → ritorna `True` (commercia senza gate).
  - `count_open_orders()` riga 64-73: eccezione → restituisce 0 (assume nessun ordine aperto).
  - `get_signal()` righe 318-391: ogni blocco try/except assegna `0.0` al segnale mancante.
- **Informazione che dovrebbe essere trasmessa`: errore/assenza dato → blocco o allarme.
- **Informazione effettivamente trasmessa**: dato assente trattato come neutro (0.0) o come via libera (True/0).
- **Errore individuato**: nessuna distinzione tra "dato fresco", "dato vecchio", "dato assente", "errore". Un file mancante non blocca il sistema.
- **Conseguenza sul funzionamento**: il sistema opera anche con dati mancanti o errati, aumentando il rischio di operazioni non giustificate.

### Anomalia B14 — Supervisor non verifica qualità comunicazioni

- **Componente coinvolto**: supervisor_agent.py
- **Percorso e funzione**: `agent_alive()` (righe 83-99) controlla solo che il processo `python3 <script>.py` sia vivo. `check_financial_limits()` (riga 114) controlla PNL/drawdown. Nessun controllo su freschezza o correttezza dei file di output degli agenti.
- **Informazione che dovrebbe essere trasmessa`: stato di salute delle comunicazioni (file aggiornati, percorsi coerenti, output prodotti).
- **Informazione effettivamente trasmessa**: solo processo vivo/morto e limiti finanziari.
- **Errore individuato**: il supervisor non rileva che un agente è attivo ma output fermo (es. cycle_agent con `cycles_context.txt` non aggiornato da 24h, news_agent con `news_context.txt` in percorso sbagliato). Non monitora `scouting_agent` (non in `SCRIPTS`).
- **Conseguenza sul funzionamento**: agenti "attivi" ma inutili non vengono rilevati. Il sistema può commerciare basandosi su dati vecchi o assenti senza allarme.

### Anomalia B15 — incompatibilità formato comando orchestrator → EA (documentazione vs codice)

- **Componente coinvolto**: orchestrator.py (`main`, riga 891) vs CONTESTO.md (sez 3c) vs EA MT4
- **Percorso e funzione**: MT4 Files `AI_BRIDGE_CMD.txt`.
- **Informazione che dovrebbe essere trasmessa**: comando ordine all'EA.
- **Informazione effettivamente trasmessa**: orchestrator scrive `buy|sell lots sl_pips tp_pips` (SL/TP in pips, riga 891). CONTESTO.md sez 3c riporta `buy|sell lots sl_price tp_price` (prezzi assoluti). L'EA .mq4 interpreta le parti 3 e 4 come PIPS (righe 138-140 del .mq4).
- **Errore individuato**: documentazione (CONTESTO.md) discordante con codice orchestrator e EA. Codice e EA concordano su PIPS; la documentazione è errata o si riferisce a una versione diversa.
- **Conseguenza sul funzionamento**: nessun errore di esecuzione tra orchestrator ed EA (concordano su PIPS), ma la documentazione è inaffidabile per chi deve integrare o modificare il sistema.

### Anomalia B16 — fresh-check trigger incompatibile con ciclo orchestrator

- **Componente coinvolto**: orchestrator.py (`check_triggers(check_fresh=True)`, riga 164) vs `MAIN_LOOP_SLEEP = 300` (riga 25)
- **Percorso e funzione**: prima di aprire, orchestrator chiama `check_triggers(check_fresh=True)` che rifiuta se `triggers.json` ha più di 60s (riga 164).
- **Informazione che dovrebbe essere trasmessa**: trigger fresco per autorizzare apertura.
- **Informazione effettivamente trasmessa**: il trigger può avere fino a 5 min di età (ciclo orchestrator) e viene rifiutato come "vecchio" (>60s), bloccando l'apertura.
- **Errore individuato**: soglia 60s più restrittiva del ciclo di consumo 300s. Un trigger scritto 100s prima viene scartato. Inoltre, a causa della rottura B1, orchestrator legge triggers.json da percorso diverso (potenzialmente assente o vecchio).
- **Conseguenza sul funzionamento**: aperture bloccate anche quando il gate di mercato era attivo poco prima. Il sistema tende a non aprire per "trigger vecchio".

### Anomalia B17 — time.sleep() senza sincronizzazione orologio maestro

- **Componente coinvolto**: tutti gli agenti
- **Percorso e funzione**: ogni agente ha il proprio ciclo indipendente: trigger 15s, volume 60s, news/social 600s, technical 900s, reflection 1800s, experience 3600s, cycle 86400s, orchestrator 300s, supervisor 300s.
- **Informazione che dovrebbe essere trasmessa**: dati coerenti nello stesso istante decisionale.
- **Informazione effettivamente trasmessa**: dati di età diversa (ciclo fino a 24h, tecnico fino a 15 min, trigger fino a 5 min).
- **Errore individuato**: nessun orologio maestro comune. I cicli non sono sincronizzati. L'orchestrator decide ogni 5 min con dati che possono avere fino a 24h di età (ciclo) o 15 min (tecnico).
- **Conseguenza sul funzionamento**: decisioni basate su informazioni potenzialmente obsolete. Nessuna garanzia di coerenza temporale tra segnali.

### Anomalia B18 — fusi orari misti tra componenti

- **Componente coinvolto**: orchestrator, trigger_engine, technical_agent, volume_agent, news_agent, social_agent, cycle_agent, supervisor, reflection, signal_observer, market_anomaly, EA MT4
- **Percorso e funzione**: timestamp su file e decisioni.
- **Informazione che dovrebbe essere trasmessa**: timestamp coerente e confrontabile.
- **Informazione effettivamente trasmessa**: 
  - orchestrator: `datetime.now(timezone.utc)` per trading hours/venerdì, ma `datetime.now()` (locale, senza fuso) per `write_decision` e `check_time_stop`.
  - trigger_engine: `datetime.now(timezone.utc).isoformat()` (UTC).
  - technical_agent, volume_agent, news_agent, social_agent, cycle_agent, supervisor, reflection, signal_observer, market_anomaly: `datetime.now()` / `time.ctime()` / `time.time()` (locale, senza fuso).
  - nzt_agent: `pytz.timezone("Europe/Berlin")` (fuso Berlino).
  - EA MT4: `TimeCurrent()` / `Hour()` (orario server MT4, non noto).
- **Errore individuato**: almeno 4 convenzioni di tempo diverse senza conversione esplicita tra loro. I timestamp in `decision_log.jsonl` (locale, senza fuso) e `triggers.json` (UTC) non sono direttamente confrontabili.
- **Conseguenza sul funzionamento**: confronti temporali potenzialmente errati (es. `check_time_stop` confronta `datetime.now()` locale con `open_time` da timestamp Unix). Il venerdì 15:00/20:00 UTC dell'orchestrator potrebbe non corrispondere al venerdì dell'EA MT4 se l'orario server MT4 non è UTC.

---

## 3. TABELLA RIEPILOGATIVA COMUNICAZIONI

MITTENTE | DESTINATARIO | DATI | STATO | PROBLEMA
---------|-------------|------|-------|---------
trigger_engine | orchestrator | `triggers.json` (trade_allowed, reason) | ROTTO | percorsi diversi (sandbox vs originale); orchestrator fail-open se file assente
news_agent | orchestrator | `news_context.txt` (sentiment macro) | ROTTO | percorsi diversi (`/home/carlo/AI_Trading/` vs `/home/carlo/Progetti/AI_Trading/`)
social_agent | orchestrator | `social_context.txt` (sentiment social) | OK | stesso percorso; dati fino a 10 min vecchi
cycle_agent | orchestrator | `cycles_context.txt` (stagionalità) | ROTTO | percorsi diversi; dati fino a 24h vecchi
volume_agent | orchestrator | `volume_context.txt` (divergenza prezzo-volume) | OK | stesso percorso; dati fino a 60s vecchi
reflection_agent | orchestrator | `trading_memory.md` (lezioni experience) | ROTTO | percorsi diversi; reflection non legge decision_log dell'orchestrator
orchestrator | reflection_agent | `decision_log.jsonl` (decisioni chiuse) | ROTTO | percorsi diversi tra scrittura e lettura
EA MT4 | orchestrator | `orders.json` (stato ordini) | ROTTO / NON VERIFICABILE | `UpdateOrdersFile()` vuoto nell'EA; nessun altro produttore
EA MT4 | orchestrator | `account.json` (telemetria conto) | OK (se EA scrive) | stesso percorso MT4; produzione non verificabile
EA MT4 | trigger_engine, volume_agent | `volume_data.json` (volume reale MT4) | OK | stesso percorso MT4
orchestrator | EA MT4 | `AI_BRIDGE_CMD.txt` (comando ordine) | OK | stesso percorso; formato PIPS concordato
EA MT4 | orchestrator | `AI_BRIDGE_RES.txt` (esito ordine) | OK | stesso percorso; lettura con timeout 8s
orchestrator | EA MT4 | `sl_commands.json` (modifica SL) | NON VERIFICABILE | EA sandbox non mostra lettura esplicita né OrderModify
orchestrator | EA MT4 | `open_time.json` (timestamp apertura) | OK | autoconsistente (stesso componente)
EA MT4 | orchestrator | `ea_params.json` (MaxOrders) | OK (se EA scrive) | stesso percorso; produzione non verificabile
event_risk.py | orchestrator | `event_risk.json` (blocco notizie) | ROTTO | produttore non avviato da start_all.sh; fail-open se file assente
supervisor_agent | (nessuno) | `audit_status.json` (stato agenti, limiti) | PRODOTTO MA NON LETTO | nessun lettore attivo; web_app punta a percorso diverso
supervisor_agent | processi sistema | stato agenti (ps) | PARZIALE | controlla solo processo vivo, non output prodotti; non monitora scouting_agent
orchestrator | rischio | `risk_manager.get_risk_decision` (lots, halt) | OK | import diretto; config `risk_budget.json` presente
tecnical_agent | orchestrator, trigger_engine | `technical_context.txt` (EMA, RSI, ATR) | OK (percorso orchestrator) | trigger_engine legge sandbox; orchestrator legge originale (stesso percorso per orchestrator, diverso per trigger_engine)
experience_agent | (nessuno) | nessuna output | INUTILE | processo vivo ma `time.sleep(3600)` senza scrittura
replay | trigger_engine, supervisor | dati simulati | OK (solo test) | replay testa logica duplicata, non importa orchestrator.py
backtest_sim | orchestrator | esecuzione orchestrator come subprocesso | OK (solo test) | interagisce con percorsi MT4 reali

---

## 4. SINTESI

Di 18 canali di comunicazione identificati, 6 sono interrotti o non verificabili (trigger, news, cycle, memoria/reflection, orders.json, sl_commands.json), 1 è prodotto ma non letto (audit_status.json), 1 ha produttore non avviato (event_risk.json), 1 è un processo attivo senza output (experience_agent), 2 presentano incompatibilità di formato o metrica (comando PIPS vs documentazione; final_score vs bull_score/bear_score), 2 presentano problemi di freschezza e fuso orario.

Il percorso logico DATI → AGENTI → ORCHESTRATOR → GESTIONE DINAMICA → SUPERVISOR → BRIDGE non è integralmente percorribile. Il sistema può commerciare con dati mancanti (fail-open), segnali specialisti assenti, e senza verifica che gli agenti producano effettivamente output.

Non sono state apportate modifiche ai file. Nessun processo è stato avviato o arrestato. Nessuna operazione MT4 è stata effettuata.

---

## 5. RIFERIMENTI A RAPPORTI PRECEDENTI

- `AUDIT_0730_FASE1_INVENTARIO.md`: inventario componenti (rotture, assenze, discrepanze pesi).
- `AUDIT_0730_FASE2_COMUNICAZIONI.md`: rotture A-F dettagliate (trigger, news, cycle, memoria, orders, sl_commands).
- `AUDIT_0730_FASE3_OROLOGIO.md`: fusi orari misti, dati vecchi, fresh-check incompatibile, nessun orologio maestro.
- `CONTESTO.md`: decisioni D1-D21, pesi segnali, contratto orchestrator↔EA.
- `docs/STATO_SISTEMA.md`: problemi noti (supervisor venv rotto, EA UpdateOrdersFile, saldo non letto, loop sell).
- `docs/PENDENZE.md`: pendenze aperte P001-P074 incluse comunicazioni e agenti muti.

Fine rapporto. Attendere prossimo incarico.