# AUDIT_0732_PIANO_TECNICO_RIPRISTINO

## Piano tecnico di ripristino AI Trading

Sandbox: `/home/carlo/Progetti/AI_Trading_sandbox`
Fonti: AUDIT_0731_VERIFICA_CAUSE_RADICE, AUDIT_0730_E_DIAGNOSI_FINALE, codice sorgente sandbox.
Vincoli rispettati: nessun file modificato, nessun processo avviato/arrestato, nessun accesso all'originale `/home/carlo/Progetti/AI_Trading`, nessuna operazione MT4, nessuna installazione, nessun commit, nessuna correzione applicata.

---

## 1. SINTESI DELLE SEI CAUSE RADICE

| ID | Causa radice | Problema tecnico | Componenti coinvolti |
|----|-------------|------------------|----------------------|
| CR1 | Disallineamento percorsi scrittura/lettura | Agenti scrivono in `/home/carlo/AI_Trading/`, orchestrator legge in `/home/carlo/Progetti/AI_Trading/` | news_agent, cycle_agent, reflection_agent, trigger_engine, orchestrator |
| CR2 | Fail-open su dati mancanti | Errore/file assente restituisce `0.0` o `True` invece di bloccare | orchestrator (`get_signal`, `count_open_orders`, `check_triggers`) |
| CR3 | `orders.json` non scritto dall'EA | `UpdateOrdersFile()` vuoto nel .mq4 | EA MT4, orchestrator, risk_manager, supervisor |
| CR4 | `final_score` calcolato ma ignorato | Decisione usa `bull_score`/`bear_score` non pesato, ignora `final_score` | orchestrator (`get_signal`) |
| CR5 | Nessun riferimento temporale unico | Quattro convenzioni tempo senza conversione (UTC, locale, Berlino, MT4) | tutti i componenti Python + EA MT4 |
| CR6 | Supervisione solo su processi | `agent_alive()` controlla `ps`, non verifica output né freschezza | supervisor_agent |

---

## 2. PIANO DI CORREZIONE PER CAUSA RADICE

---

### CR1 — Disallineamento percorsi scrittura/lettura

#### 1. File e funzioni coinvolti
- `orchestrator.py`: righe 310, 321, 332, 354, 365 (lettura file contesto), riga 149 e 213 (lettura `triggers.json`), riga 18 e 673 (`decision_log.jsonl`), riga 6 (`CONFIG_PATH`).
- `trigger_engine.py`: riga 26 (`OUTPUT_JSON`).
- `news_agent.py`, `cycle_agent.py`, `reflection_agent.py`: percorsi di scrittura (documentati in AUDIT_0730, non direttamente verificabili senza eseguire gli agenti).

#### 2. Problema tecnico preciso
News, cycle e memoria scrivono in `/home/carlo/AI_Trading/`; orchestrator legge in `/home/carlo/Progetti/AI_Trading/`. `trigger_engine` scrive in sandbox, orchestrator legge in originale. Tre segnali su cinque non arrivano al decisore.

#### 3. Modifica minima necessaria
Unificare un unico percorso di base per tutti i componenti Python (sandbox o originale, concordato con il proprietario). Sostituire i path hardcoded in `orchestrator.py` con una costante `BASE_PATH` condivisa, e assicurarsi che ogni agente scriva sullo stesso percorso. Per `triggers.json`, allineare il path di lettura di `orchestrator.check_triggers()` (riga 149) e `get_ema_volume_signal()` (riga 213) con `trigger_engine.OUTPUT_JSON` (riga 26).

#### 4. Componenti dipendenti
Tutti gli agenti contesto, orchestrator, trigger_engine, reflection_agent. `start_all.sh` potrebbe richiedere aggiornamento se i path di lavoro cambiano.

#### 5. Possibili effetti collaterali
Se un agente continua a scrivere sul vecchio path dopo la correzione, i dati restano invisibili. Se il path scelto non è scrivibile da un agente, il file non viene creato.

#### 6. Rischi operativi
Modificare i path su molti file aumenta il rischio di refactoring incompleto (alcuni path aggiornati, altri no). Deve essere fatto sistematicamente su tutti i componenti contemporaneamente.

#### 7. Test unitari necessari
- Verificare che ogni agente scriva nel path letto da orchestrator.
- Verificare che `check_triggers()` legga lo stesso file scritto da `trigger_engine.main()`.
- Verificare assenza di path residui che puntano all'altra radice progetto.

#### 8. Test di integrazione necessari
- Eseguire un ciclo completo con file di contesto reali e verificare che i punteggi `news`, `cycle`, `experience` non siano più tutti `0.0`.
- Verificare che `decision_log.jsonl` registri punteggi variabili coerenti con i segnali in input.

#### 9. Criteri oggettivi di successo
Tutti e 5 i segnali specialisti vengono letti da orchestrator sullo stesso percorso in cui gli agenti li scrivono. Nessun path residuo punta all'altra radice progetto.

#### 10. Procedura di ripristino
Conservare una copia di backup di ogni file prima della modifica. In caso di regressione, ripristinare i file originali dal backup e verificare che i path tornino allo stato precedente.

---

### CR2 — Fail-open su dati mancanti

#### 1. File e funzioni coinvolti
- `orchestrator.py`: righe 318-391 (tutti i blocchi `except → 0.0` in `get_signal()`), righe 64-73 (`count_open_orders` → `0`), righe 76-86 (`get_open_order` → `None`), righe 145-171 (`check_triggers` → `True`).

#### 2. Problema tecnico preciso
Ogni blocco try/except trasforma un errore o un file mancante in un valore neutro (`0.0`, `None`, `True`). Il sistema non distingue tra "dato fresco", "dato vecchio", "dato assente" e "errore". Commercia con dati mancanti senza allarme.

#### 3. Modifica minima necessaria
Sostituire ogni `except` che restituisce un valore neutro con una gestione che distingua:
- file assente/il-leggibile → errore, blocco o allarme esplicito;
- dato vecchio oltre soglia → rifiuto o downgrade di affidabilità;
- errore di lettura → eccezione propagata o flag di errore.

In particolare:
- `check_triggers()` su eccezione deve restituire `False` (blocco), non `True`.
- `count_open_orders()` su eccezione deve restituire un valore sentinella (es. `-1`) o sollevare eccezione, non `0`.
- `get_signal()` deve assegnare un flag `dato_mancante` per ogni segnale invece di `0.0` forzato.

#### 4. Componenti dipendenti
orchestrator, risk_manager (legge `account.json`, `orders.json`), supervisor (legge `account.json`, `orders.json`).

#### 5. Possibili effetti collaterali
Se un file è temporaneamente assente (es. durante riavvio), il sistema blocca le aperture finché il file non torna disponibile. Questo è il comportamento desiderato, ma richiede monitoraggio per evitare blocchi prolungati.

#### 6. Rischi operativi
Blocco eccessivo se i file di contesto non sono ancora stati scritti al primo avvio. Necessita un periodo di tolleranza iniziale o un controllo di freschezza con soglia ragionevole.

#### 7. Test unitari necessari
- Simulare assenza di ogni file di contesto e verificare che orchestrator non apra operazioni.
- Simulare `account.json` assente e verificare che `count_open_orders()` non restituisca `0`.
- Simulare `triggers.json` assente e verificare che `check_triggers()` restituisca `False`.

#### 8. Test di integrazione necessari
- Avviare orchestrator con file contesto mancanti e verificare che scriva `reason: "dato_mancante"` o simile in `decision_log.jsonl`.
- Verificare che nessun ordine venga inviato quando `orders.json` è assente.

#### 9. Criteri oggettivi di successo
Nessun blocco try/except restituisce un valore neutro su errore di file. Ogni assenza di dato essenziale produce un blocco esplicito o un allarme tracciato.

#### 10. Procedura di ripristino
Ripristinare i blocchi try/except originali dal backup se il blocco eccessivo impedisce il funzionamento. Verificare che il sistema torni al comportamento precedente.

---

### CR3 — `orders.json` non scritto dall'EA

#### 1. File e funzioni coinvolti
- `AI_BRIDGE_EA.mq4`: righe 201-204 (`UpdateOrdersFile()` vuoto), righe 206-210 (`OnTimer`).
- `orchestrator.py`: riga 78 (`get_open_order`), riga 64 (`count_open_orders`), riga 176 (`get_asymmetric_thresholds`), riga 382 (blocco experience in `get_signal`).
- `risk_manager.py`: riga 97 (`check_side_limit`).

#### 2. Problema tecnico preciso
L'EA non scrive `orders.json`. orchestrator crede di non avere posizioni aperte (eccezione → `0`). Non può gestire break-even, trailing stop, time-stop su posizioni reali esistenti. Rischio aperture duplicate.

#### 3. Modifica minima necessaria
Implementare `UpdateOrdersFile()` in `AI_BRIDGE_EA.mq4` per scrivere la lista ordini aperti/chiusi in `orders.json` (ticket, action, price, sl, tp, pnl, status, timestamp) a ogni `OnTimer` (ogni 5s). In alternativa, se l'EA non può essere modificato, creare un processo separato che legga lo stato MT4 e scriva `orders.json`.

#### 4. Componenti dipendenti
orchestrator, risk_manager, supervisor, reflection_agent.

#### 5. Possibili effetti collaterali
Scrivere `orders.json` dall'EA potrebbe generare conflitti se un altro processo scrive lo stesso file. Necessita accordo su un unico produttore.

#### 6. Rischi operativi
Se `orders.json` viene scritto con dati vecchi o errati, orchestrator prende decisioni su stato posizioni non corretto. Necessita verifica di freschezza.

#### 7. Test unitari necessari
- Verificare che `UpdateOrdersFile()` scriva un JSON valido con tutti i campi richiesti.
- Verificare che `count_open_orders()` legga correttamente `orders.json` quando presente.
- Verificare che `get_open_order()` restituisca l'ordine aperto corretto.

#### 8. Test di integrazione necessari
- Simulare un ordine aperto su MT4 e verificare che orchestrator lo rilevi tramite `orders.json`.
- Verificare che break-even, trailing stop e time-stop vengano applicati all'ordine reale.

#### 9. Criteri oggettivi di successo
`orders.json` viene scritto da un componente identificato e contiene lo stato reale delle posizioni MT4. orchestrator distingue tra "file assente" e "0 ordini aperti".

#### 10. Procedura di ripristino
Ripristinare `UpdateOrdersFile()` vuoto dal backup se si riscontrano conflitti di scrittura. orchestrator torna al comportamento attuale (conteggio ordini non disponibile).

---

### CR4 — `final_score` calcolato ma ignorato

#### 1. File e funzioni coinvolti
- `orchestrator.py`: righe 392-404 (calcolo `final_score`), righe 409-423 (decisione con `bull_score`/`bear_score`).

#### 2. Problema tecnico preciso
`final_score` viene calcolato con pesi (news 0.10, social 0.15, cycle 0.15, volume 0.30, experience 0.30) ma la decisione BUY/SELL/HOLD usa somme non pesate. I pesi configurati non influenzano l'esito reale.

#### 3. Modifica minima necessaria
Allineare la decisione al `final_score` pesato, oppure documentare esplicitamente che la decisione usa `bull_score`/`bear_score` e rimuovere il calcolo di `final_score` se non serve. La modifica minima è usare `final_score` come metrica decisionale con soglie documentate (es. > +0.10 BUY, < -0.10 SELL, altrimenti HOLD), mantenendo i pesi esistenti.

#### 4. Componenti dipendenti
orchestrator. Contratto CONTESTO.md sez. 3b (pesi documentati diversi dal codice).

#### 5. Possibili effetti collaterali
Cambiare la metrica decisionale altera il comportamento del sistema: soglie diverse possono generare più o meno aperture. Deve essere validato su dati storici prima del live.

#### 6. Rischi operativi
Se `final_score` viene usato senza soglie calibrate, il sistema potrebbe aprire operazioni su segnali deboli o bloccare operazioni valide. Necessita tuning delle soglie.

#### 7. Test unitari necessari
- Verificare che `final_score` pesato corrisponda ai pesi dichiarati.
- Verificare che soglie su `final_score` producano BUY/SELL/HOLD coerenti con i pesi.

#### 8. Test di integrazione necessari
- Confrontare le decisioni su `decision_log.jsonl` storico con il nuovo algoritmo su `final_score` per verificare coerenza o divergenza attesa.
- Verificare che nessun segnale dominante venga ignorato.

#### 9. Criteri oggettivi di successo
La decisione BUY/SELL/HOLD è determinata da `final_score` con soglie chiaramente definite, coerenti con i pesi configurati. `final_score` non è più ignorato.

#### 10. Procedura di ripristino
Ripristinare la decisione basata su `bull_score`/`bear_score` dal backup se il nuovo algoritmo produce comportamenti indesiderati.

---

### CR5 — Assenza di riferimento temporale unico

#### 1. File e funzioni coinvolti
- `orchestrator.py`: riga 50 (`is_trading_hours`), riga 451 (`check_time_stop`), riga 673 (`write_decision`), righe 600-640 (`check_friday_profit/close`).
- `trigger_engine.py`: riga 175 (timestamp UTC).
- `AI_BRIDGE_EA.mq4`: righe 71 (`Hour()`), 194 (`TimeCurrent()`).
- Altri agenti: `datetime.now()` senza fuso, `time.ctime()`, `pytz Europe/Berlin`.

#### 2. Problema tecnico preciso
Quattro convenzioni tempo senza conversione: UTC consapevole, ora locale senza fuso, fuso Berlino, orario MT4 sconosciuto. Timestamp non confrontabili tra componenti.

#### 3. Modifica minima necessaria
Adottare un unico fuso orario dichiarato (UTC consapevole) per tutti i componenti Python: sostituire `datetime.now()` con `datetime.now(timezone.utc)` ovunque venga usato per confronti o timestamp. Per l'EA MT4, documentare l'orario server MT4 e aggiungere conversione esplicita se non è UTC.

#### 4. Componenti dipendenti
Tutti i componenti che scrivono o confrontano timestamp. `check_time_stop`, `check_friday_profit`, `check_friday_close`, `check_triggers(fresh)`.

#### 5. Possibili effetti collaterali
Cambiare il fuso di un componente può spostare di un'ora gli orari di trading (venerdì, time-stop). Deve essere coordinato con l'orario server MT4.

#### 6. Rischi operativi
Se l'orario server MT4 non è UTC, le chiusure venerdì dell'orchestrator (UTC) potrebbero non corrispondere alle chiusure dell'EA (MT4). Necessita verifica dell'orario MT4 in produzione.

#### 7. Test unitari necessari
- Verificare che tutti i timestamp scritti includano il fuso orario.
- Verificare che `check_time_stop` confronti timestamp nello stesso fuso.
- Verificare che `check_friday_profit/close` usino lo stesso fuso dell'EA.

#### 8. Test di integrazione necessari
- Simulare un ordine aperto venerdì e verificare che C1/C2 si attivino nell'orario corretto rispetto a MT4.
- Verificare che `decision_log.jsonl` e `triggers.json` abbiano timestamp confrontabili.

#### 9. Criteri oggettivi di successo
Tutti i componenti Python usano `datetime.now(timezone.utc)` per timestamp e confronti. L'orario server MT4 è documentato e le conversioni necessarie sono esplicite.

#### 10. Procedura di ripristino
Ripristinare i `datetime.now()` senza fuso dal backup se si riscontrano errori di conversione. Verificare che il sistema torni al comportamento precedente.

---

### CR6 — Supervisione solo su processi

#### 1. File e funzioni coinvolti
- `supervisor_agent.py`: righe 83-99 (`agent_alive`), righe 102-103 (`agent_status`), righe 114-140 (`check_financial_limits`).

#### 2. Problema tecnico preciso
`agent_alive()` controlla solo che un processo `python3 <script>.py` sia vivo. Non verifica freschezza file output, correttezza comunicazioni, o che l'agente produca informazioni utili.

#### 3. Modifica minima necessaria
Aggiungere a `agent_alive()` o a una nuova funzione di controllo la verifica di:
- timestamp di ultima modifica del file di output principale di ogni agente (es. `news_context.txt`, `triggers.json`, `cycles_context.txt`);
- che il file non sia più vecchio di una soglia (es. 2 intervalli del ciclo dell'agente);
- segnalare come "stale" se il processo è vivo ma il output è fermo.

#### 4. Componenti dipendenti
orchestrator (legge i file di output), web_app (potenziale consumatore di `audit_status.json`).

#### 5. Possibili effetti collaterali
Un agente con output legittimamente lento (es. `cycle_agent` ogni 24h) potrebbe essere segnalato come stale. Necessita soglie diverse per agente.

#### 6. Rischi operativi
Falsi positivi se un agente è vivo ma non scrive perché non ha nuovi dati da produrre. Deve distinguere "nessun dato nuovo" da "agente bloccato".

#### 7. Test unitari necessari
- Verificare che `agent_alive()` restituisca "stale" per un processo vivo con output fermo oltre soglia.
- Verificare che non segni come stale un agente con output aggiornato entro soglia.

#### 8. Test di integrazione necessari
- Avviare un agente, fermare la scrittura del suo file di output, e verificare che il supervisor segnali il problema in `audit_status.json`.

#### 9. Criteri oggettivi di successo
Il supervisor distingue tra "processo vivo", "processo morto" e "processo vivo ma output fermo". `audit_status.json` include uno stato di freschezza per ogni agente critico.

#### 10. Procedura di ripristino
Ripristinare `agent_alive()` originale dal backup se i controlli di freschezza generano troppi falsi positivi.

---

## 3. ORDINE DEGLI INTERVENTI

L'ordine proposto rispetta il principio di una modifica per volta, per isolare le cause di eventuali regressioni.

### Fase 1 — CR1: Unificare percorsi scrittura/lettura
**Perché prima:** è la causa radice che impedisce a 3 segnali su 5 di raggiungere orchestrator. Senza questo, ogni test sulle decisioni è invalidato da dati mancanti. Deve precedere CR2 e CR4.

### Fase 2 — CR3: Ripristinare scrittura `orders.json`
**Perché seconda:** senza conoscenza delle posizioni aperte, orchestrator non può gestire rischio né evitare duplicati. È prerequisito per testare decisioni di apertura in sicurezza. Dipende da CR1 solo indirettamente (path di `orders.json` è MT4, non influenzato da CR1).

### Fase 3 — CR2: Eliminare fail-open su dati mancanti
**Perché terza:** ora che i dati arrivano (CR1) e le posizioni sono note (CR3), si può rendere il sistema rigido sull'assenza di dati. Applicare CR2 prima di CR1 o CR3 sarebbe controproducente (bloccherebbe per dati che non arrivano mai).

### Fase 4 — CR4: Allineare decisione a `final_score`
**Perché quarta:** modifica la logica decisionale interna. Deve avvenire dopo che i dati di input sono corretti (CR1) e che l'assenza di dati è gestita (CR2), altrimenti non si può distinguere se una decisione anomala deriva dai pesi o dai dati mancanti.

### Fase 5 — CR5: Riferimento temporale unico
**Perché quinta:** modifica timestamp e confronti orari. Deve avvenire dopo le correzioni di dati e ordini, perché i test di temporizzazione richiedono dati affidabili. Richiede verifica orario server MT4 (elemento non dimostrabile da sandbox).

### Fase 6 — CR6: Supervisione su output e freschezza
**Perché sesta:** è un livello di guardia sopra il sistema già funzionante. Deve avvenire per ultimo, quando i componenti producono output verificabile.

**Regola generale:** mai applicare più correzioni contemporaneamente. Dopo ogni modifica, eseguire test unitari e di integrazione prima di procedere alla fase successiva.

---

## 4. DIPENDENZE TRA CORREZIONI

| Correzione | Dipende da | Nota |
|------------|-----------|------|
| CR1 (path) | Nessuna | Prerequisito per testare decisioni con dati reali |
| CR3 (orders.json) | Nessuna (path MT4 indipendente) | Prerequisito per gestione posizioni sicura |
| CR2 (fail-open) | CR1, CR3 | Non ha senso bloccare su dati mancanti se i dati non arrivano mai |
| CR4 (final_score) | CR1, CR2 | La metrica decisionale va testata solo con dati affidabili |
| CR5 (tempo) | CR1 | I confronti temporali servono solo se i dati arrivano |
| CR6 (supervisor) | CR1, CR3, CR5 | La verifica output richiede file prodotti e timestamp coerenti |

---

## 5. RISCHI OPERATIVI

1. **Blocco eccessivo:** CR2 potrebbe bloccare troppe aperture se i file non sono ancora disponibili al primo avvio. Mitigare con soglie di tolleranza iniziale.
2. **Refactoring incompleto:** CR1 su molti file rischia di lasciare path residui. Mitigare con grep su tutti i path dopo la modifica.
3. **Conflitto scrittura `orders.json`:** CR3 richiede un unico produttore identificato. Mitigare con accordo su chi scrive il file.
4. **Soglie `final_score` errate:** CR4 potrebbe generare più o meno aperture. Mitigare con test su dati storici prima del live.
5. **Fuso MT4 sconosciuto:** CR5 non è completamente verificabile da sandbox. Mitigare con verifica in produzione prima di attivare.
6. **Falsi positivi supervisor:** CR6 potrebbe segnalare agenti legittimamente lenti. Mitigare con soglie per agente.

---

## 6. MATRICE DEI TEST

| Test | Condizione iniziale | Azione | Risultato atteso | PASS/FAIL |
|------|---------------------|--------|------------------|-----------|
| Agente assente | Processo agente non avviato | Leggere file di output | File assente o vecchio → orchestrator blocca/allarma | PASS se orchestrator non apre |
| File mancante | File contesto rimosso | Eseguire `get_signal()` | Errore rilevato, nessun `0.0` forzato | PASS se nessun segnale neutro |
| File vuoto | File contesto presente ma vuoto | Eseguire `get_signal()` | Segnale trattato come mancante, non neutro | PASS se nessun `0.0` forzato |
| Dato vecchio | File contesto con timestamp > soglia | Eseguire orchestrator | Dato rifiutato o downgradato | PASS se dato vecchio non usato per decidere |
| Timestamp errato | Timestamp con fuso diverso | Confrontare `decision_log` vs `triggers` | Timestamp confrontabili (stesso fuso) | PASS se stesso fuso |
| Errore comunicazione | `AI_BRIDGE_RES.txt` assente | Inviare ordine | `read_bridge_result` restituisce `timeout` o `err` | PASS se nessun ticket fittizio |
| Segnale BUY | Tutti i segnali positivi oltre soglia | Eseguire ciclo | `signal: BUY`, ordine inviato se tutti i filtri passano | PASS se ordine inviato solo con dati validi |
| Segnale SELL | Tutti i segnali negativi oltre soglia | Eseguire ciclo | `signal: SELL`, ordine inviato se tutti i filtri passano | PASS se ordine inviato solo con dati validi |
| NO TRADE | Segnali in pareggio | Eseguire ciclo | `signal: HOLD`, nessun ordine | PASS se nessun ordine inviato |
| Agenti in disaccordo | news BUY, social SELL, volume neutro | Eseguire `get_signal()` | Decisione coerente con `final_score` pesato | PASS se decisione usa pesi |
| Orchestrator senza dati | Tutti i file contesto assenti | Eseguire orchestrator | Nessuna apertura, allarme tracciato | PASS se nessun ordine inviato |
| Ordine richiesto non eseguito | `AI_BRIDGE_RES.txt` = `ERR:` | Inviare ordine | `action_taken: "none"`, `reason: "ea_err"` | PASS se nessun ticket assegnato |
| Ordine eseguito non registrato | MT4 esegue, `orders.json` non aggiornato | Verificare `orders.json` | `orders.json` riflette l'ordine eseguito (dopo CR3) | PASS se stato ordini coerente |
| Riavvio con posizioni aperte | `orders.json` con ordine aperto | Avviare orchestrator | `count_open_orders()` rileva l'ordine, nessun duplicato | PASS se non viene aperto duplicato |
| Bridge non disponibile | `AI_BRIDGE_RES.txt` non appare entro 8s | Inviare ordine | `read_bridge_result` restituisce `timeout` dopo 8s | PASS se nessun ordine confermato |
| Supervisor output fermo | Processo vivo, file output fermo | Avviare supervisor | `audit_status.json` segnala agente "stale" | PASS se stato non è solo "active" |

---

## 7. CRITERI DI ACCETTAZIONE

Una correzione è considerata riuscita solo se:

1. Tutti i test unitari associati passano.
2. Tutti i test di integrazione associati passano.
3. Nessuna regressione nei test delle correzioni già applicate.
4. `decision_log.jsonl` non contiene più `ticket: null` per ordini che avrebbero dovuto essere eseguiti (salvo errori ponte documentati).
5. `count_open_orders()` restituisce il numero reale di posizioni aperte su MT4.
6. Nessun ordine viene aperto quando i dati essenziali sono mancanti o vecchi.
7. I timestamp di `decision_log.jsonl` e `triggers.json` sono confrontabili (stesso fuso).
8. `audit_status.json` distingue tra processo vivo, morto e output fermo.

---

## 8. PIANO DI RIPRISTINO

Non eseguire queste operazioni: descrivere soltanto la procedura.

1. **Backup prima di ogni modifica:** copiare ogni file da modificare in `<file>.backup_<data>` prima di qualsiasi modifica.
2. **Isolamento:** applicare una correzione per volta, mai più componenti contemporaneamente.
3. **Verifica immediata:** dopo ogni modifica, eseguire test unitari e di integrazione prima di procedere alla fase successiva.
4. **Rollback in caso di regressione:** se un test fallisce o il comportamento è anomalo, ripristinare i file dal backup e verificare che il sistema torni allo stato precedente.
5. **Documentazione della regressione:** registrare quale modifica ha causato la regressione e perché, prima di riprovare con una variazione.
6. **Stato finale:** solo dopo che tutte e 6 le correzioni superano i test, il sistema è considerato ripristinato.

---

## 9. ELEMENTI CHE RICHIEDONO ULTERIORI PROVE

Non dimostrabili dalla sandbox, necessari prima di attivare in produzione:

1. Orario server MT4 (fuso effettivo) per CR5.
2. Presenza e funzionamento del venv `/home/carlo/AI_Trading_Agents/venv/bin/python3` per tutti gli agenti.
3. `config.json` in produzione (presenza, contenuto, percorso).
4. Comportamento effettivo dell'EA v3.5-bis in produzione su `sl_commands.json` e `orders.json`.
5. Conferma che `event_risk.py` sia avviato e scriva `event_risk.json` in produzione.
6. Log tmux di produzione per verificare avvio e arresto agenti.
7. Correlazione end-to-end ordine richiesto / trasmesso / eseguito su MT4.

---

## 10. PRIMA FASE CONSIGLIATA PER INIZIARE LE CORREZIONI

**Fase 1 — CR1: Unificare percorsi scrittura/lettura.**

Motivazione: è la causa radice che invalida la catena a monte di ogni decisione. Senza dati che arrivano a orchestrator, ogni ulteriore correzione (CR2, CR4) non è testabile in modo significativo.

Azioni concrete della Fase 1:
1. Scegliere un unico percorso di base per tutti i componenti Python (sandbox o originale, concordato con il proprietario).
2. Creare una costante `BASE_PATH` condivisa in `orchestrator.py` e usarla per tutte le letture di file contesto.
3. Allineare `trigger_engine.OUTPUT_JSON` con il path di lettura di `orchestrator.check_triggers()` e `get_ema_volume_signal()`.
4. Verificare che ogni agente scriva sullo stesso percorso letto da orchestrator.
5. Eseguire test unitari e di integrazione prima di passare alla Fase 2.

---

**Fine rapporto. Nessuna modifica applicata. Nessuna correzione autorizzata. Attendere l'approvazione del proprietario.**
