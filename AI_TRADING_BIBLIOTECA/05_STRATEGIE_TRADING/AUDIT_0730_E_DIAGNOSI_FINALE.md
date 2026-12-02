# AUDIT_0730_E_DIAGNOSI_FINALE

## Diagnosi complessiva e cause radice AI Trading

Sandbox: `/home/carlo/Progetti/AI_Trading_sandbox`
Fonti esaminate: AUDIT_0730_FASE1_INVENTARIO, AUDIT_0730_FASE2_COMUNICAZIONI, AUDIT_0730_FASE3_OROLOGIO, AUDIT_0730_D_DECISIONI_ESECUZIONE (e varianti B/C).
Vincoli rispettati: nessun file modificato, nessun processo avviato/arrestato, nessun accesso all'originale `/home/carlo/Progetti/AI_Trading`, nessuna operazione MT4, nessuna installazione, nessun commit.

---

## 1. METODO E AMBITO

L'analisi incrocia i risultati delle quattro indagini precedenti. Per ogni problema si distingue:
- **causa radice**: difetto nel codice o nella configurazione che genera il problema;
- **sintomo**: comportamento osservabile anomalo;
- **conseguenza**: effetto sul funzionamento del sistema.

Si separano i **problemi dimostrati** (provati da lettura del codice sandbox) dai **problemi probabili** (ipotesi non verificabili senza accesso alla produzione). Si dichiara esplicitamente cosa non è verificabile.

---

## 2. PRIMA ANOMALIA NELLA CATENA DI FUNZIONAMENTO

La catena logica è: DATI (agenti contesto) → AGENTI → ORCHESTRATOR → GESTIONE DINAMICA (risk_manager) → SUPERVISOR → BRIDGE (EA MT4).

La **prima anomalia** nella catena si verifica già al primo passaggio: **gli agenti contesto scrivono i file di output in percorsi diversi da quelli letti dall'orchestrator**. In particolare:
- `news_agent`, `cycle_agent`, `reflection_agent` scrivono in `/home/carlo/AI_Trading/`;
- `orchestrator` legge in `/home/carlo/Progetti/AI_Trading/`;
- `trigger_engine` scrive in sandbox, `orchestrator` legge nell'originale.

Conseguenza immediata: 3 dei 5 segnali specialisti non raggiungono mai il decisore, ma l'orchestrator non si blocca (tratta il dato mancante come 0.0 neutro o come via libera). Questa è l'anomalia di origine che invalida la catena a monte di ogni decisione.

---

## 3. COMPONENTI CHE FUNZIONANO SINGOLARMENTE MA NON COME SISTEMA INTEGRATO

I singoli componenti possono essere avviati e restare vivi, ma non cooperano:

- **news_agent, social_agent, cycle_agent, volume_agent, technical_agent**: scrivono file di contesto, ma orchestrator ne legge solo social e volume sul percorso corretto; news, cycle, memoria arrivano su percorso sbagliato o non arrivano.
- **trigger_engine**: valida il mercato ogni 15s e scrive `triggers.json`, ma orchestrator legge un altro file; il gate è scollegato.
- **EA MT4**: esegue ordini e scrive `account.json`/`volume_data.json` ogni 5s, ma `UpdateOrdersFile()` è vuoto → `orders.json` non esiste → orchestrator non conosce le posizioni aperte.
- **risk_manager**: calcola lots e halt correttamente se riceve dati, ma riceve `orders.json` assente e `account.json` non verificabile.
- **supervisor**: controlla processi vivi e limiti finanziari, ma non verifica freschezza né correttezza delle comunicazioni.
- **orchestrator**: decide ogni 300s, ma su segnali incompleti, dati vecchi e fail-open su assenza.

Il sistema non è un insieme integrato: i componenti operano su path, orologi e formati diversi senza un punto di sincronizzazione.

---

## 4. OROLOGIO E DATI TEMPORALI: AFFIDABILITÀ

**Non affidabili.** Non esiste un riferimento temporale unico.

Evidenze dimostrate (FASE3):
1. Quattro convenzioni di tempo senza conversione esplicita: UTC consapevole (`datetime.now(timezone.utc)`), ora locale senza fuso (`datetime.now()`), fuso Berlino (`pytz Europe/Berlin`), orario server MT4 sconosciuto (`TimeCurrent()`/`Hour()`).
2. I timestamp di `decision_log.jsonl` (locale, senza fuso) e `triggers.json` (UTC) non sono direttamente confrontabili.
3. Nessun orologio maestro: intervalli da 15s (trigger) a 86400s (ciclo), non sincronizzati.
4. Dati vecchi usati per decidere: ciclo fino a 24h, tecnico fino a 15min, trigger fino a 5min.
5. Fresh-check 60s incompatibile con ciclo orchestrator 300s: un trigger scritto 100s prima viene scartato come "vecchio".
6. `check_time_stop` confronta `datetime.now()` locale con timestamp Unix interpretato in locale: coerenza non dichiarata né verificabile.

Non è verificabile l'orario locale del sistema né l'orario server MT4 (accesso alla produzione vietato).

---

## 5. COMUNICAZIONI: COMPLETEZZA

**Non complete.** Di 18 canali identificati (tabella FASE2 sez. 3), 6 sono interrotti o non verificabili:
- `triggers.json` (trigger_engine → orchestrator): ROOTTO (path diversi).
- `news_context.txt` (news_agent → orchestrator): ROTTO (path diversi).
- `cycles_context.txt` (cycle_agent → orchestrator): ROTTO (path diversi).
- `trading_memory.md` / `decision_log.jsonl` (reflection ↔ orchestrator): ROTTO (path diversi).
- `orders.json` (EA → tutti): ROTTO / NON VERIFICABILE (EA non lo scrive).
- `sl_commands.json` (orchestrator → EA): NON VERIFICABILE (EA sandbox non mostra lettura esplicita).

Altri canali problematici:
- `audit_status.json`: prodotto dal supervisor, non letto da nessun componente attivo.
- `event_risk.json`: produttore `event_risk.py` non avviato da `start_all.sh`; orchestrator fail-open se file assente.
- `experience_agent`: processo vivo ma senza output.

---

## 6. ORCHESTRATOR: DECISIONE SU INFORMAZIONI CORRETTE?

**No.** L'orchestrator non decide sulla base di informazioni corrette né complete.

Evidenze:
- Riceve solo 2 dei 5 segnali specialisti (social, volume) sul percorso corretto; news, cycle, experience mancano o leggono path sbagliato (rotture B2, B3, B4).
- I 2 segnali ricevuti possono avere fino a 10 min (social) e 60s (volume) di età.
- `technical_context.txt` può avere fino a 15 min di età (aggiornamento ogni 900s).
- `cycles_context.txt` può avere fino a 24h di età (aggiornamento ogni 86400s).
- `triggers.json` non è mai letto dal percorso scritto da trigger_engine (rottura A).
- `orders.json` assente: `count_open_orders()` su eccezione restituisce 0 → orchestrator crede di non avere posizioni aperte.
- `final_score` calcolato (pesato) ma ignorato; la decisione usa `bull_score`/`bear_score` non pesati.
- Dati mancanti trattati come neutri (`0.0`) o via libera (`True`), mai come errore.

---

## 7. BRIDGE / EA: ESECUZIONE DELLE ISTRUZIONI RICEVUTE?

**Parzialmente verificato, non dimostrato completamente.**

Evidenze a favore:
- Canale `AI_BRIDGE_CMD.txt` → EA e `AI_BRIDGE_RES.txt` → orchestrator usa stesso percorso MT4 (OK).
- Formato comando concordato orchestrator/EA su PIPS (`buy|sell lots sl_pips tp_pips`).
- `account.json` e `volume_data.json` documentati come scritti ogni 5s (produzione non verificabile).

Evidenze contro / non verificabili:
- `UpdateOrdersFile()` nell'EA sandbox è intenzionalmente vuoto → `orders.json` non mantenuto.
- Nessuna lettura esplicita di `sl_commands.json` né `OrderModify` nell'EA .mq4 sandbox → comandi break-even/trailing scritti da orchestrator potrebbero non essere applicati.
- Non è dimostrabile l'end-to-end ordine richiesto / trasmesso / eseguito (nessun dato MT4 attuale in sandbox, `decision_log.jsonl` storico ha tutti `ticket: null`).
- L'EA in produzione è documentato come v3.5-bis fuori sandbox, non verificabile.

Conclusione: il bridge trasmette comandi di apertura, ma non è dimostrato che esegua le modifiche SL né che mantenga lo stato ordini.

---

## 8. SUPERVISOR: RILEVA REALMENTE LE ANOMALIE?

**Parzialmente.** Rileva solo una parte delle anomalie.

Cosa rileva (demonstrato):
- Processo critico morto (tramite `ps`).
- Limiti finanziari superati (drawdown 8%, perdita giornaliera 3%, 3 perdite consecutive) → uccide orchestrator e scrive `ALERT.md`.

Cosa NON rileva (demonstrato):
- Interruzioni di comunicazione (path sbagliati, file assenti).
- Freschezza dei file di output degli agenti (solo processo vivo, non output prodotto).
- Agente attivo ma senza output (es. `experience_agent` ciclo `sleep 3600`).
- `scouting_agent` non è in `SCRIPTS` → non monitorato.
- Venv rotto (`/home/carlo/AI_Trading_Agents/venv/bin/python3` riga 31): se assente/rotto, gli agenti non partono e il supervisor non li può riavviare.

Falsi positivi potenziali:
- `agent_alive()` matcha qualsiasi `python3` con `<script>.py` negli argomenti, incluso `python3 -c "..."` (P068).
- `experience_agent` visto come attivo pur producendo nulla.

---

## 9. FALSI POSITIVI NEI CONTROLLI

I seguenti controlli generano falsi positivi o comportamenti incoerenti:

| Controllo | Comportamento | Falso positivo / incoerenza |
|-----------|--------------|------------------------------|
| `check_triggers()` file assente | eccezione → ritorna `True` (fail-open) | assenza di gate interpretata come "via libera" |
| `count_open_orders()` eccezione | restituisce `0` | assenza di dati interpretata come "nessun ordine aperto" |
| `get_signal()` try/except | assegna `0.0` al segnale mancante | dato mancante trattato come segnale neutro |
| `agent_alive()` supervisor | match processo `python3 <script>.py` | processo vivo ≠ agente funzionante |
| `experience_agent` | `sleep 3600` senza output | visto come attivo, in realtà inutile |
| `check_triggers(check_fresh=True)` | rifiuta trigger >60s | trigger scritto 100s prima scartato come vecchio (ciclo orchestrator 300s) |

---

## 10. STATO GENERALE DEL SISTEMA

**Il sistema NON è funzionante come sistema integrato.**

I singoli componenti possono essere avviati e restare vivi, ma la catena operativa è interrotta in più punti critici:
- Il gate di mercato (`triggers.json`) non raggiunge l'orchestrator.
- 3 dei 5 segnali specialisti non raggiungono l'orchestrator.
- `orders.json` non è scritto da nessuno: orchestrator non conosce le posizioni aperte.
- I dati mancanti sono trattati come neutri o via libera (fail-open), senza distinzione errore.
- Non esiste un orologio maestro né un fuso orario univoco; i dati usati per decidere possono avere fino a 24h di età.
- Il supervisor rileva solo processi morti e limiti finanziari, non interruzioni di comunicazione né output fermi.
- Molti componenti essenziali (EA produzione, venv, `config.json`, `orders.json`, `account.json`) non sono verificabili dalla sandbox.

Non si può dichiarare funzionante l'intero sistema finché questi componenti essenziali non sono verificati in produzione e le rotture di comunicazione non sono ripristinate.

---

## 11. PROBLEMI DIMOSTRATI

Per ogni problema: gravità, prova, causa radice, componenti, effetto, verifica necessaria, priorità.

### P1 — Canale trigger_engine → orchestrator interrotto (`triggers.json`)

- **Gravità**: CRITICA
- **Prova**: `trigger_engine.py:26` scrive `sandbox/triggers.json`; `orchestrator.py:149` legge `/home/carlo/Progetti/AI_Trading/triggers.json` (FASE2 rottura A, FASE3 tabella sintesi).
- **Causa radice dimostrata**: disallineamento percorso scrittura/lettura; due radici progetto diverse (`/home/carlo/AI_Trading` vs `/home/carlo/Progetti/AI_Trading`).
- **Componenti**: trigger_engine, orchestrator.
- **Effetto**: gate di mercato (volume spike, candela forte, trend EMA21) scollegato dal decisore. Orchestrator commercia senza validazione di mercato (fail-open su file assente).
- **Verifica necessaria**: confrontare i due path nel codice; verificare quale path è usato in produzione.
- **Priorità di intervento**: 1

### P2 — Canali news / cycle / memoria interrotti (path mismatch scrittore-lettore)

- **Gravità**: ALTA
- **Prova**: `news_agent.py:9` scrive `~/AI_Trading/news_context.txt`, `orchestrator.py:310` legge `/home/carlo/Progetti/AI_Trading/news_context.txt`; identico per `cycles_context.txt` (FASE2 rotture B, C) e `trading_memory.md`/`decision_log.jsonl` (FASE2 rottura D).
- **Causa radice dimostrata**: due radici progetto diverse non unificate.
- **Componenti**: news_agent, cycle_agent, reflection_agent, orchestrator.
- **Effetto**: 3 dei 5 segnali specialisti non raggiungono orchestrator; punteggio composito incompleto; segnale experience fisso a -0.2 (storico).
- **Verifica necessaria**: confrontare path scrittura/lettura per tutti e 5 i segnali.
- **Priorità di intervento**: 2

### P3 — `orders.json` non scritto da nessuno

- **Gravità**: CRITICA
- **Prova**: `AI_BRIDGE_EA.mq4` righe 201-204 `UpdateOrdersFile()` intenzionalmente vuoto; nessun altro componente in sandbox scrive `orders.json` (FASE2 rottura E, FASE1 punto 13-3).
- **Causa radice dimostrata**: funzione svuotata intenzionalmente; nessun manutentore alternativo identificato.
- **Componenti**: EA MT4, orchestrator, risk_manager, supervisor, reflection.
- **Effetto**: orchestrator crede 0 ordini aperti (eccezione→0); rischio aperture duplicate; posizione esistente non gestita (nessun break-even, trailing, time-stop su ordine reale).
- **Verifica necessaria**: identificare in produzione chi (se qualcuno) scrive `orders.json`.
- **Priorità di intervento**: 1

### P4 — Dati mancanti / vecchi / errati trattati come neutri (fail-open sistemico)

- **Gravità**: CRITICA
- **Prova**: `orchestrator.py` `check_triggers()` eccezione→`True` (righe 170-171); `count_open_orders()` eccezione→`0` (righe 64-73); `get_signal()` try/except→`0.0` (righe 318-391) (FASE3 sez. 5, FASE2 anomalia B13).
- **Causa radice dimostrata**: nessuna distinzione tra dato aggiornato, vecchio, mancante, non valido, errore di sincronizzazione.
- **Componenti**: orchestrator.
- **Effetto**: sistema commercia con dati assenti o errati senza allarme; operazioni non giustificate.
- **Verifica necessaria**: inventariare tutti i blocchi try/except di orchestrator e valutare comportamento su assenza dati.
- **Priorità di intervento**: 2

### P5 — Orologio non unico e fusi orari misti

- **Gravità**: ALTA
- **Prova**: FASE3 sez. 2 e tabella 1: 4 convenzioni tempo (UTC consapevole, ora locale senza fuso, Berlino, MT4 sconosciuto) senza conversione esplicita.
- **Causa radice dimostrata**: nessun orologio maestro; ogni componente usa tempo indipendente.
- **Componenti**: tutti i componenti Python + EA MT4.
- **Effetto**: confronti temporali potenzialmente errati (venerdì 15:00/20:00 UTC vs orario MT4, time-stop, fresh-check); timestamp `decision_log.jsonl` e `triggers.json` non confrontabili.
- **Verifica necessaria**: verificare orario locale sistema e orario server MT4 in produzione; unificare su fuso dichiarato (UTC).
- **Priorità di intervento**: 3

### P6 — `sl_commands.json` scritto ma non verificato come letto dall'EA

- **Gravità**: ALTA
- **Prova**: orchestrator scrive `sl_commands.json` (righe 534-548); EA .mq4 sandbox non mostra lettura esplicita di `sl_commands.json` né `OrderModify` (FASE2 rottura F, FASE1 punto 3-51).
- **Causa radice ipotizzata (non verificabile in sandbox)**: consumatore `sl_commands.json` assente nell'EA disponibile; possibile che EA produzione (v3.5-bis) lo legga.
- **Componenti**: orchestrator, EA MT4.
- **Effetto**: break-even e trailing stop scrivibili ma potenzialmente ineseguiti sui prezzi reali.
- **Verifica necessaria**: verificare EA produzione (v3.5-bis) legge `sl_commands.json` ed esegue `OrderModify`.
- **Priorità di intervento**: 3

### P7 — Supervisor non rileva interruzioni di comunicazione né output fermi

- **Gravità**: ALTA
- **Prova**: `supervisor_agent.agent_alive()` controlla solo processo vivo (`ps -eo comm,args`); non verifica freschezza file output; `scouting_agent` non in `SCRIPTS` (FASE2 sez. 2.5, 2.9).
- **Causa radice dimostrata**: supervisione basata su processo, non su output prodotto.
- **Componenti**: supervisor_agent.
- **Effetto**: agenti "attivi" ma inutili non rilevati; sistema commercia su dati vecchi o assenti senza allarme.
- **Verifica necessaria**: testare supervisor con agente vivo ma output fermo.
- **Priorità di intervento**: 3

### P8 — `final_score` calcolato ma ignorato nella decisione

- **Gravità**: MEDIA
- **Prova**: `orchestrator.py` righe 392-404 calcola `final_score` pesato; righe 409-423 decide con `bull_score`/`bear_score` non pesati (FASE2 anomalia B11, FASE3 tabella riepilogativa).
- **Causa radice dimostrata**: discrepanza tra metrica calcolata e metrica decisionale.
- **Componenti**: orchestrator.
- **Effetto**: pesi configurati (es. experience 0.30) non influenzano la decisione reale; comportamento non corrisponde a CONTESTO.md.
- **Verifica necessaria**: confrontare codice decisione con contratto CONTESTO.md sez. 3b.
- **Priorità di intervento**: 4

### P9 — Fresh-check trigger incompatibile con ciclo orchestrator

- **Gravità**: MEDIA
- **Prova**: `check_triggers(check_fresh=True)` rifiuta trigger >60s (riga 164); `MAIN_LOOP_SLEEP = 300` (riga 25) (FASE3 sez. 4, FASE2 anomalia B16).
- **Causa radice dimostrata**: soglia fresh più restrittiva del ciclo di consumo.
- **Componenti**: orchestrator.
- **Effetto**: aperture bloccate per "trigger vecchio" anche se gate di mercato era attivo poco prima.
- **Verifica necessaria**: simulare sequenza scrittura trigger → lettura orchestrator.
- **Priorità di intervento**: 4

### P10 — `experience_agent` involucro vuoto (peso 0.30 su dati statici)

- **Gravità**: MEDIA
- **Prova**: `experience_agent.py` righe 9-13 ciclo `sleep 3600` senza scrittura output; commento "Questo agente non scrive più" (FASE2 sez. 2.4, B9).
- **Causa radice dimostrata**: agente non implementato; memoria delegata a reflection_agent con path rotto.
- **Componenti**: experience_agent, reflection_agent, orchestrator.
- **Effetto**: segnale experience (peso 0.30, il più alto) basato su dati statici o assenti.
- **Verifica necessaria**: verificare output reflection_agent in produzione.
- **Priorità di intervento**: 5

### P11 — `config.json` referenziato da orchestrator ma assente in sandbox

- **Gravità**: MEDIA
- **Prova**: `orchestrator.py` riga 6 referenzia `~/Progetti/AI_Trading/config.json`; assente in sandbox (solo `config/risk_budget.json`) (FASE1 punto 1-19, 9-4).
- **Causa radice ipotizzata**: file di configurazione orchestrator mancante o path errato.
- **Componenti**: orchestrator.
- **Effetto**: configurazione orchestrator non verificabile; possibile uso di valori default o fallimento silenzioso.
- **Verifica necessaria**: verificare presenza e contenuto di `config.json` in produzione.
- **Priorità di intervento**: 4

### P12 — `event_risk.py` non avviato; orchestrator fail-open su assenza

- **Gravità**: MEDIA
- **Prova**: `event_risk.py` non elencato in `start_all.sh` (FASE2 anomalia B7); orchestrator `try/except` passa senza bloccare se file assente.
- **Causa radice dimostrata**: produttore non schedulato; assenza trattata come via libera.
- **Componenti**: event_risk.py, orchestrator.
- **Effetto**: nessun blocco per notizie macro imminenti anche se dovrebbero esserci.
- **Verifica necessaria**: verificare se `event_risk.py` è avviato in produzione e se `event_risk.json` viene scritto.
- **Priorità di intervento**: 4

### P13 — `strategy_tester_agent.py` inesistente

- **Gravità**: BASSA (non influenza trading live)
- **Prova**: `strategy_validator.py` riga 21 chiama `strategy_tester_agent.py` inesistente in sandbox (FASE1 punto 13-1).
- **Causa radice dimostrata**: dipendenza mancante.
- **Componenti**: strategy_validator.
- **Effetto**: strategy_validator non funzionante (fuori flusso trading live).
- **Verifica necessaria**: nessuna per trading live; verificare se componente richiesto altrove.
- **Priorità di intervento**: 5

---

## 12. PROBLEMI PROBABILI (IPOtesi)

I seguenti problemi sono plausibili ma **non dimostrati** dai dati sandbox:

- **Probabile 1**: replay testa logica duplicata, non il codice reale dell'orchestrator (`replay_driver.py` ri-implementa il gate invece di importare `orchestrator.py`). Rischio di falsi negativi/positivi nei test di convalida. Non si può escludere che i test diano esito diverso dal comportamento reale.
- **Probabile 2**: in produzione `trigger_engine` usa `yfinance.download(period="1d", interval="15m")` per l'open della candela corrente, che potrebbe essere ancora in formazione (dato parziale/incompleto). Rischio di decisioni su prezzi non definitivi.
- **Probabile 3**: l'orario server MT4 potrebbe non essere UTC → venerdì/time-stop dell'orchestrator (UTC) potrebbero non corrispondere al venerdì dell'EA.
- **Probabile 4**: il venv `/home/carlo/AI_Trading_Agents/venv/bin/python3` potrebbe essere rotto o assente in produzione → agenti non partono, supervisor non riavvia nulla (docs/STATO_SISTEMA segnala il problema noto).
- **Probabile 5**: aperture duplicate potrebbero essere già avvenute in produzione (non dimostrabile da sandbox; `orders.json` assente impedisce la verifica).
- **Probabile 6**: l'EA in produzione (v3.5-bis) potrebbe leggere `sl_commands.json` ed eseguire `OrderModify` (non verificabile dal codice sandbox).

---

## 13. COMPONENTI NON VERIFICABILI

I seguenti componenti o comportamenti non possono essere verificati dalla sandbox per divieto di accesso alla produzione:

1. EA MT4 in produzione (versione v3.5-bis documentata fuori sandbox; comportamento effettivo su `sl_commands.json` e `orders.json`).
2. Ordini realmente eseguiti su MT4 (ticket, esecuzione, SL/TP applicati).
3. `account.json` e `orders.json` effettivamente scritti dall'EA in produzione.
4. Orario locale del sistema e orario server MT4 (fuso effettivo).
5. `config.json` in produzione (presenza, contenuto, percorso).
6. Venv effettivamente funzionante in produzione (`/home/carlo/AI_Trading_Agents/venv/bin/python3`).
7. Log tmux di produzione (`/home/carlo/*.log`, fuori sandbox).
8. Comportamento reale di `event_risk.py` in produzione (se avviato, se scrive `event_risk.json`).
9. Correlazione end-to-end ordine richiesto / trasmesso / eseguito su MT4.

**Il sistema nel suo complesso non può essere dichiarato funzionante finché questi componenti essenziali non sono verificati.**

---

## 14. PRIME CINQUE PRIORITÀ DI INTERVENTO

1. **Ripristinare canale trigger_engine → orchestrator**: unificare il percorso di `triggers.json` (scrittura e lettura sullo stesso path) così il gate di mercato raggiunga il decisore.
2. **Ripristinare scrittura `orders.json`**: identificare il manutentore di `orders.json` (EA o processo alternativo) così orchestrator conosca le posizioni aperte e eviti aperture duplicate.
3. **Eliminare fail-open su dati mancanti**: `check_triggers()` file assente deve bloccare (non tornare `True`); `count_open_orders()` su eccezione deve allarmare (non restituire `0`); `get_signal()` deve distinguere dato mancante da segnale neutro.
4. **Unificare radici progetto**: allineare `/home/carlo/AI_Trading` e `/home/carlo/Progetti/AI_Trading` per news, cycle, memoria e tutti i file contesto, così 3 dei 5 segnali specialisti raggiungano orchestrator.
5. **Istituire riferimento temporale unico**: adottare un unico fuso orario dichiarato (UTC consapevole) in tutti i componenti e verificare l'orario server MT4 per allineare venerdì e time-stop.

---

## 15. ELENCO DELLE PROVE MANCANTI

Le seguenti prove sono necessarie per confermare o escludere problemi attualmente ipotizzati:

- `orders.json` e `account.json` attuali in produzione (per verificare conteggio posizioni e telemetria conto).
- Log esecuzione bridge end-to-end (ordine richiesto da orchestrator, trasmesso all'EA, eseguito su MT4 con ticket).
- `decision_log.jsonl` aggiornato (lo storico disponibile è solo 14-16/10/2026, tutti ticket null).
- `config.json` in produzione (presenza e contenuto).
- Verifica che l'EA in produzione (v3.5-bis) legga `sl_commands.json` ed esegua `OrderModify`.
- Verifica che il venv `/home/carlo/AI_Trading_Agents/venv/bin/python3` sia funzionante in produzione.
- Orario server MT4 e orario locale sistema (per validare fusi e venerdì).
- `audit_status.json` consumato da qualche componente (al momento nessun lettore attivo).
- Conferma che `event_risk.py` sia avviato e scriva `event_risk.json` in produzione.

---

**Fine rapporto. Nessuna correzione eseguita. Attendere la valutazione del proprietario.**
