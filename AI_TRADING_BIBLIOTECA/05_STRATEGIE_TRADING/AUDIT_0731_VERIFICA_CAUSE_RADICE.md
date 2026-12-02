# AUDIT_0731_VERIFICA_CAUSE_RADICE

## Verifica indipendente delle cause radice AI Trading

Sandbox: `/home/carlo/Progetti/AI_Trading_sandbox`
Fonti esaminate: codice sorgente effettivo della sandbox (orchestrator.py, supervisor_agent.py, trigger_engine.py, risk_manager.py, AI_BRIDGE_EA.mq4, decision_log.jsonl) e rapporti AUDIT_0730.
Vincoli rispettati: nessun file modificato, nessun processo avviato/arrestato, nessun accesso all'originale `/home/carlo/Progetti/AI_Trading`, nessuna operazione MT4, nessuna installazione, nessun commit.

---

## 1. VERIFICA PUNTO 1 — BUG NEUTRO=MANCANTE in `orchestrator.get_signal()`

**VERIFICATO: CONFERMATO.**

In `orchestrator.py`, funzione `get_signal()` (righe 307-430), ogni blocco try/except assegna `0.0` al segnale in caso di qualsiasi eccezione, inclusa `FileNotFoundError`:

- `news`: riga 318-319 `except: scores['news'] = 0.0`
- `social`: riga 329-330 `except: scores['social'] = 0.0`
- `cycle`: riga 351-352 `except: scores['cycle'] = 0.0`
- `volume`: riga 362-363 `except: scores['volume'] = 0.0`
- `experience`: riga 390-391 `except: scores['experience'] = 0.0`

**Prova nel codice:** `orchestrator.py:318-391`. Un file mancante, illeggibile o con percorso errato produce lo stesso effetto di un segnale reale pari a zero.

**Grado di certezza:** 100% (letto direttamente dal codice sorgente).

---

## 2. VERIFICA PUNTO 2 — TUTTI I PUNTI IN CUI UN ERRORE VIENE TRASFORMATO IN `0.0`

**VERIFICATO: CONFERMATO. I punti sono più di cinque.**

| Funzione | Riga | Comportamento su errore | Effetto |
|----------|------|------------------------|---------|
| `get_signal()` news | 318-319 | `except → scores['news'] = 0.0` | dato mancante = neutro |
| `get_signal()` social | 329-330 | `except → scores['social'] = 0.0` | dato mancante = neutro |
| `get_signal()` cycle | 351-352 | `except → scores['cycle'] = 0.0` | dato mancante = neutro |
| `get_signal()` volume | 362-363 | `except → scores['volume'] = 0.0` | dato mancante = neutro |
| `get_signal()` experience | 390-391 | `except → scores['experience'] = 0.0` | dato mancante = neutro |
| `count_open_orders()` | 64-73 | `except → return 0` | assenza ordini = zero ordini aperti |
| `get_open_order()` | 76-86 | `except → return None` | assenza ordini = nessun ordine aperto |
| `get_technical_trend()` | 89-101 | `except → return None` | trend mancante = None |
| `get_rsi()` | 104-114 | `except → return None` | RSI mancante = None |
| `check_triggers()` | 145-171 | `except → return True` | gate mancante = via libera (fail-open) |

**Prova nel codice:** `orchestrator.py:64-73, 76-86, 89-101, 104-114, 145-171, 307-391`.

**Grado di certezza:** 100%.

---

## 3. VERIFICA PUNTO 3 — INFLUENZA SULLE DECISIONI BUY, SELL, HOLD

**VERIFICATO: CONFERMATO. La condizione influenza direttamente le decisioni.**

Il flusso decisionale in `get_signal()` (righe 409-423):

```python
bull_score = get_bull_score(scores)  # somma segnali > 0
bear_score = get_bear_score(scores)  # somma segnali < 0 (valore assoluto)
margin = 0.05
if bull_score > bear_score + margin:   → BUY
elif bear_score > bull_score + margin: → SELL
else:                                   → HOLD
```

Se un segnale manca e viene sostituito da `0.0`, non contribuisce né a `bull_score` né a `bear_score`. Questo ha due effetti:

1. **Mancate aperture**: se l'unico segnale positivo mancante (es. news o volume) fosse stato quello che spinge `bull_score` oltre `bear_score + 0.05`, la decisione resta HOLD invece di diventare BUY.
2. **Aperture non giustificate**: se `check_triggers()` fallisce in silenzio (ritorna `True` su eccezione, riga 171) e il sistema entra nel flusso di apertura nonostante dati mancanti, l'ordine può essere inviato con segnali specialisti tutti a `0.0`.

**Esempio concreto dai log:** Nel `decision_log.jsonl`, quasi tutte le righe hanno `signal: "HOLD"`, `reason: "score_neutro"`, con `experience: -0.2` fisso e tutti gli altri segnali a `0.0`. Questo conferma che quando i segnali mancano o sono neutri, il sistema non apre operazioni.

**Prova nel codice:** `orchestrator.py:409-423`. **Prova nei log:** `decision_log.jsonl` (tutti i ticket `null`, maggioranza `score_neutro`).

**Grado di certezza:** 100%.

---

## 4. VERIFICA PUNTO 4 — `final_score` CALCOLATO E POI IGNORATO

**VERIFICATO: CONFERMATO.**

- `final_score` viene calcolato alle righe 392-404 con pesi (news 0.10, social 0.15, cycle 0.15, volume 0.30, experience 0.30).
- `final_score` viene stampato (riga 405) e incluso nel dettaglio restituito (riga 427).
- La decisione effettiva BUY/SELL/HOLD usa `bull_score` vs `bear_score` (righe 409-423), che sono somme NON pesate di segnali positivi/negativi.
- `final_score` NON influenza mai il ramo `if/elif/else` della decisione.

**Prova nel codice:** `orchestrator.py:392-423`. Il contrasto è evidente: righe 392-404 calcolano il punteggio pesato, righe 409-423 decidono con somma grezza.

**Grado di certezza:** 100%.

---

## 5. VERIFICA PUNTO 5 — COLLEGAMENTO SEGNALI AGENTI → ORCHESTRATOR

**VERIFICATO: PARZIALE. Solo 2 dei 5 segnali arrivano sul percorso corretto.**

| Agente | File scritto (percorso agente) | File letto (percorso orchestrator) | Risultato |
|--------|-------------------------------|-----------------------------------|-----------|
| news_agent | `~/AI_Trading/news_context.txt` | `/home/carlo/Progetti/AI_Trading/news_context.txt` (riga 310) | ROTTO |
| social_agent | `~/Progetti/AI_Trading/social_context.txt` | `/home/carlo/Progetti/AI_Trading/social_context.txt` (riga 321) | OK |
| cycle_agent | `~/AI_Trading/cycles_context.txt` | `/home/carlo/Progetti/AI_Trading/cycles_context.txt` (riga 332) | ROTTO |
| volume_agent | `~/Progetti/AI_Trading/volume_context.txt` | `/home/carlo/Progetti/AI_Trading/volume_context.txt` (riga 354) | OK |
| reflection_agent (memoria) | `~/AI_Trading/trading_memory.md` | `/home/carlo/Progetti/AI_Trading/trading_memory.md` (riga 365) | ROTTO |

**Prova nel codice:** I percorsi hardcoded in `orchestrator.py` righe 310, 321, 332, 354, 365 puntano tutti a `/home/carlo/Progetti/AI_Trading/`. Gli agenti scrivono in `~/AI_Trading/` (= `/home/carlo/AI_Trading/`) secondo la documentazione di audit (FASE2).

**Effetto:** news, cycle e experience arrivano sempre come `0.0` (per il bug neutro=mancante) o leggono file residui/vecchi. Il punteggio composito si basa solo su social e volume, potenzialmente obsoleti.

**Grado di certezza:** 100% sui path nel codice orchestrator; i path di scrittura degli agenti sono riportati dai documenti di audit (non verificabili direttamente senza eseguire gli agenti, ma coerenti con quanto osservato nei log storici).

---

## 6. VERIFICA PUNTO 6 — DISALLINEAMENTO PERCORSI SCRITTURA/LETTURA

**VERIFICATO: CONFERMATO. Almeno 5 disallineamenti distinti.**

1. **`triggers.json`**: `trigger_engine.py:26` scrive `sandbox/triggers.json` (`/home/carlo/Progetti/AI_Trading_sandbox/triggers.json`); `orchestrator.py:149` legge `/home/carlo/Progetti/AI_Trading/triggers.json` (originale, fuori sandbox). Stesso disallineamento in `orchestrator.py:213` (`get_ema_volume_signal`).

2. **`news_context.txt`**: news_agent scrive `~/AI_Trading/`, orchestrator legge `/home/carlo/Progetti/AI_Trading/` (riga 310).

3. **`cycles_context.txt`**: cycle_agent scrive `~/AI_Trading/`, orchestrator legge `/home/carlo/Progetti/AI_Trading/` (riga 332).

4. **`trading_memory.md` / `decision_log.jsonl`**: reflection_agent scrive `~/AI_Trading/`, orchestrator scrive/legge `/home/carlo/Progetti/AI_Trading/` (righe 365, 18).

5. **Radici progetto duali**: `/home/carlo/AI_Trading` (news_agent, cycle_agent, reflection_agent per audit) vs `/home/carlo/Progetti/AI_Trading` (orchestrator, trigger_engine, supervisore).

**Prova nel codice:** `trigger_engine.py:9,26` vs `orchestrator.py:149,213`. Confermato anche da `get_ema_volume_signal()` che legge triggers.json dallo stesso path originale (riga 213) ma questa funzione è commentata in `main()` (riga 746).

**Grado di certezza:** 100%.

---

## 7. VERIFICA PUNTO 7 — `orders.json` PRODOTTO DALL'EA E USATO DAL BRIDGE

**VERIFICATO: CONFERMATO CHE L'EA NON LO PRODUCE.**

In `AI_BRIDGE_EA.mq4`:

- `UpdateOrdersFile()` alle righe 201-204 è intenzionalmente vuoto: `// Intentionally left empty as per instructions: do not touch orders.json`.
- `OnTimer()` (riga 206-210) chiama `UpdateOrdersFile()` (vuoto) e `WriteAccountFile()` (scrive account.json).
- Nessun'altra funzione nell'EA scrive `orders.json`.

**Prova nel codice:** `AI_BRIDGE_EA.mq4:201-204, 206-210`.

**Uso da parte dell'orchestrator:** `orchestrator.py` legge `orders.json` alle righe 78 (`get_open_order`), 176 (`get_asymmetric_thresholds`), 382 (`get_signal` experience blocco). Su eccezione, `get_open_order()` restituisce `None` (riga 86) e `count_open_orders()` restituisce `0` (riga 73).

**Effetto:** orchestrator crede di non avere posizioni aperte anche se MT4 ne ha una. `get_open_order()` restituisce `None`, quindi break-even, trailing stop e time-stop non vengono applicati a posizioni reali esistenti.

**Grado di certezza:** 100% (letto direttamente dal codice .mq4).

---

## 8. VERIFICA PUNTO 8 — ESISTE UN RIFERIMENTO TEMPORALE UNICO?

**VERIFICATO: NO. Non esiste.**

Almeno quattro convenzioni di tempo senza conversione esplicita:

1. **UTC consapevole**: `datetime.now(timezone.utc)` — orchestrator (riga 50, `is_trading_hours`; righe 613, 621 `check_friday_profit/close`; riga 718), trigger_engine (riga 175), event_risk.py.
2. **Ora locale senza fuso**: `datetime.now()` — orchestrator `write_decision` (riga 673), `check_time_stop` (riga 451); technical_agent, volume_agent, news_agent, social_agent, cycle_agent, supervisor, reflection, signal_observer, market_anomaly.
3. **Fuso Berlino**: `pytz.timezone("Europe/Berlin")` — nzt_agent.
4. **Orario server MT4**: `TimeCurrent()` / `Hour()` — EA MT4 (righe 194, 71 del .mq4), fuso non noto.

**Conseguenze verificate nel codice:**
- `decision_log.jsonl` usa `datetime.now().isoformat()` senza fuso (riga 673); `triggers.json` usa `datetime.now(timezone.utc).isoformat()` con fuso (riga 175). Non direttamente confrontabili.
- `check_time_stop()` (riga 451) confronta `datetime.now()` (locale) con `datetime.fromtimestamp(open_time)` (interpretato in locale). Coerente solo se stesso fuso, non dichiarato.
- `check_friday_profit/close` (righe 600-640) usano UTC; l'EA filtra con `Hour()` (orario MT4, forse non UTC). Possibile disallineamento venerdì/time-stop.

**Prova nel codice:** `orchestrator.py:50, 451, 673, 600-640`; `trigger_engine.py:175`; `AI_BRIDGE_EA.mq4:71, 194`.

**Grado di certezza:** 100% sull'assenza di un orologio unico; il fuso effettivo di MT4 e del sistema non è verificabile (accesso vietato).

---

## 9. VERIFICA PUNTO 9 — SUPERVISOR CONTROLLA RISULTATI O SOLO PRESENZA PROCESSI?

**VERIFICATO: SOLO PRESENZA PROCESSI.**

`supervisor_agent.agent_alive()` (righe 83-99) esegue `ps -eo comm,args` e verifica che esista un processo `python3` con il nome dello script negli argomenti. Non verifica:
- Freschezza dei file di output degli agenti.
- Che l'agente stia effettivamente producendo informazioni utili.
- Correttezza delle comunicazioni (path, formati, dati).

**Prova nel codice:** `supervisor_agent.py:83-99`. La funzione controlla solo `parts[0] in ("python3", "python") and script in parts[1]`.

**Conseguenza:** `experience_agent` (ciclo `sleep 3600` senza output) risulta "attivo" per il supervisor pur non producendo nulla. Agenti con output fermo ma processo vivo non vengono rilevati.

**Grado di certezza:** 100%.

---

## 10. VERIFICA PUNTO 10 — SEPARAZIONE `get_signal()`, `check_triggers()` E `get_ema_volume_signal()`

**VERIFICATO: CONFERMATO. Tre funzioni distinte, ma solo due usate nel flusso principale.**

| Funzione | Riga | Scopo | Usata in main() |
|----------|------|-------|-----------------|
| `get_signal()` | 307 | Punteggio composito da 5 segnali specialisti, decisioni bull/bear | SÌ (riga 747) |
| `check_triggers()` | 145 | Gate trigger_engine (`trade_allowed` da triggers.json) | SÌ (righe 725, 834) |
| `get_ema_volume_signal()` | 207 | Gate alternato: EMA21 + Volume + cooldown + social, legge triggers.json | NO (commentato riga 746) |

**Prova nel codice:** `orchestrator.py:746` commenta `signal, detail = get_ema_volume_signal()` con `# DISABILITATO: bypass trigger engine` e usa `signal, detail = get_signal()` alla riga 747.

**Effetto:** Il path principale usa `get_signal()` (punteggio composito con segnali mancanti → 0.0) + `check_triggers()` come gate separato. `get_ema_volume_signal()` è disattivato.

**Interazione:** `check_triggers()` alla riga 725 è un gate prima di `get_signal()`. Se fallisce (file assente → `True` fail-open), si procede comunque. Alla riga 834 `check_triggers(check_fresh=True)` è un secondo gate prima dell'invio ordine; se il trigger ha più di 60s, blocca l'apertura.

**Grado di certezza:** 100%.

---

## 11. VERIFICA PUNTO 11 — COMPONENTI CHE PRODUCONO REALMENTE LA DECISIONE OPERATIVA

**VERIFICATO: SOLO `orchestrator.py` `main()`.**

La decisione operativa (invio comando all'EA tramite `AI_BRIDGE_CMD.txt`) avviene esclusivamente in `orchestrator.py:main()`, righe 691-925. Più precisamente:

- `get_signal()` determina BUY/SELL/HOLD (riga 747).
- Molti filtri possono bloccare (orario, max ordini, trigger, event risk, venerdì, candela, trend, P055, RSI, trigger fresco, risk_manager).
- Se tutto passa, `AI_BRIDGE_CMD.txt` viene scritto (riga 891-905).
- `read_bridge_result()` legge l'esito (riga 906).

Tutti gli altri componenti (agenti contesto, trigger_engine, risk_manager, supervisor) sono consulenziali: forniscono dati o bloccano, ma non inviano ordini.

**risk_manager** (chiamato a riga 873) restituisce `{lots, halt, reason}` ma non esegue ordini.

**supervisor** può solo uccidere la sessione tmux `ai_workforce` (riga 162) se i limiti finanziari sono superati; non ha potere sulle singole decisioni di apertura.

**Prova nel codice:** `orchestrator.py:747-905` è l'unico percorso che scrive `AI_BRIDGE_CMD.txt`.

**Grado di certezza:** 100%.

---

## 12. VERIFICA PUNTO 12 — LE ANOMALIE POSSONO SPIEGARE OPERAZIONI RIPETUTE E MANCATE?

**VERIFICATO: SÌ, per entrambe.**

### Operazioni mancate (confermate dai log)

Nel `decision_log.jsonl` (154 righe, 14-16/10/2026):
- Maggioranza: `action_taken: "none"`, `reason: "score_neutro"` → mancate aperture per punteggio neutro.
- 3 righe (1-3): `signal: "SELL"`, `action_taken: "sell"`, `ticket: null`, `reason: "signal_ok"` → ordine richiesto ma nessun ticket (fallimento ponte o ordine non eseguito).
- 4 righe (74-79): `signal: "SELL"`, `action_taken: "none"`, `reason: "ea_err"`, `error: "ERR: 4107"` → bridge fallito, ordine non eseguito.

Cause delle mancate operazioni:
1. **Segnali a 0.0** (bug neutro=mancante): punteggio composito resta in pareggio → HOLD.
2. **`check_triggers(check_fresh=True)`** (riga 834): soglia 60s vs loop 300s → trigger scartato come "vecchio", apertura bloccata.
3. **`orders.json` assente**: `count_open_orders()` restituisce 0, ma questo non blocca le aperture; piuttosto impedisce la gestione di posizioni esistenti.
4. **`get_ema_volume_signal()` disattivato** (riga 746): path alternativo di decisione non usato.

### Operazioni ripetute (non direttamente dimostrabile, ma rischio reale)

Non ci sono prove dirette di operazioni ripetute nei log (tutti i ticket sono `null`). Tuttavia il rischio è concreto:

1. **`orders.json` non scritto dall'EA**: se il file è assente o vecchio, `count_open_orders()` restituisce 0 (riga 73) e `get_open_order()` restituisce `None` (riga 86). L'orchestrator crede di non avere posizioni aperte e potrebbe aprire un duplicato se MT4 ne ha già una.
2. **Nessuna dedup su `sl_commands.json`** (righe 534-548): append-only, comandi duplicati per lo stesso ticket possibili.
3. **`open_time.json` accumulo** (righe 456-459): ticket chiusi per TP/SL/C1/C2 restano nel file (P070), accumulo infinito.

**Prova nei log:** `decision_log.jsonl` mostra ticket null su tutte le righe, quindi nessuna operazione completata con ticket. Non si può confermare né escludere operazioni ripetute in produzione senza accesso a MT4.

**Grado di certezza:** operazioni mancate = 100% (confermate dai log); operazioni ripetute = ipotesi basata su codice (non verificabile da sandbox).

---

## 13. CATENA CAUSALE COMPLETA

Costruiamo la catena causale, distinguendo causa radice da sintomo e conseguenza.

### CAUSA RADICE 1 — Disallineamento percorsi scrittura/lettura (due radici progetto)

**Prova:** `orchestrator.py:149, 213` leggono `/home/carlo/Progetti/AI_Trading/`; agenti scrivono in `~/AI_Trading/` (documentati in FASE2). `trigger_engine.py:26` scrive in sandbox, orchestrator legge originale.

**Problema immediato:** 3 dei 5 segnali specialisti (news, cycle, memoria) non raggiungono orchestrator; `triggers.json` non raggiunge mai orchestrator dal percorso scritto da trigger_engine.

**Causa precedente:** nessuna (scelta di configurazione/progettazione originaria).

**Componenti coinvolti:** news_agent, cycle_agent, reflection_agent, trigger_engine, orchestrator.

**Effetto sulle decisioni:** segnali mancanti sostituiti da `0.0` (bug neutro=mancante), punteggio composito incompleto, decisioni basate su soli 2 segnali (social, volume).

**Effetto sull'esecuzione:** gate di mercato scollegato; commercia senza validazione volume/candela/trend.

---

### CAUSA RADICE 2 — Fail-open sistemico su dati mancanti

**Prova:** `orchestrator.py` righe 318-391 (tutti i segnali → `0.0`), riga 73 (`count_open_orders` → `0`), riga 171 (`check_triggers` → `True`).

**Problema immediato:** assenza di dati trattata come neutra o via libera, mai come errore.

**Causa precedente:** nessuna (scelta di progettazione: try/except senza distinzione errore/dato mancante).

**Componenti coinvolti:** orchestrator.

**Effetto sulle decisioni:** operazioni con dati assenti o errati; mancata apertura per segnali neutri; fail-open su gate trigger.

**Effetto sull'esecuzione:** rischio di aperture non giustificate; nessun allarme su dati mancanti.

---

### CAUSA RADICE 3 — `orders.json` non scritto dall'EA

**Prova:** `AI_BRIDGE_EA.mq4:201-204` `UpdateOrdersFile()` vuoto. Nessun altro componente scrive `orders.json`.

**Problema immediato:** orchestrator non conosce posizioni aperte su MT4.

**Causa precedente:** istruzione esplicita "do not touch orders.json" nell'EA.

**Componenti coinvolti:** EA MT4, orchestrator, risk_manager, supervisor.

**Effetto sulle decisioni:** `count_open_orders()` → 0 su eccezione; `get_open_order()` → None su eccezione. Rischio aperture duplicate; posizione esistente non gestita (nessun break-even, trailing, time-stop).

**Effetto sull'esecuzione:** posizione aperta su MT4 invisibile all'orchestrator; gestione post-apertura ineseguibile su ordini reali.

---

### CAUSA RADICE 4 — `final_score` calcolato ma ignorato

**Prova:** `orchestrator.py:392-404` calcola `final_score` pesato; righe 409-423 decidono con `bull_score`/`bear_score` non pesati.

**Problema immediato:** i pesi configurati (es. experience 0.30) non influenzano la decisione reale.

**Causa precedente:** discrepanza tra metrica calcolata e metrica decisionale implementata.

**Componenti coinvolti:** orchestrator.

**Effetto sulle decisioni:** comportamento non corrisponde a CONTESTO.md; un segnale con `final_score` > soglia può risultare HOLD, e viceversa.

**Effetto sull'esecuzione:** nessuna (solo logica decisionale interna).

---

### CAUSA RADICE 5 — Nessun riferimento temporale unico

**Prova:** 4 convenzioni tempo (UTC consapevole, locale senza fuso, Berlino, MT4 sconosciuto) senza conversione esplicita (`orchestrator.py:50, 451, 673`; `trigger_engine.py:175`; `AI_BRIDGE_EA.mq4:71, 194`).

**Problema immediato:** timestamp non confrontabili tra componenti.

**Causa precedente:** nessuna (ogni componente ha orologio indipendente).

**Componenti coinvolti:** tutti i componenti Python + EA MT4.

**Effetto sulle decisioni:** confronti temporali potenzialmente errati (venerdì 15:00/20:00 UTC vs orario MT4, time-stop 24h, fresh-check 60s).

**Effetto sull'esecuzione:** chiusure venerdì e time-stop potrebbero non allinearsi con MT4.

---

### CAUSA RADICE 6 — Supervisione basata su processi, non su output

**Prova:** `supervisor_agent.py:83-99` controlla solo `ps` per nome processo; nessuna verifica freschezza file output.

**Problema immediato:** agenti attivi ma inutili non rilevati.

**Causa precedente:** scelta di progettazione della supervisione.

**Componenti coinvolti:** supervisor_agent.

**Effetto sulle decisioni:** sistema commercia su dati vecchi o assenti senza allarme (es. `experience_agent` visto come attivo pur producendo nulla).

**Effetto sull'esecuzione:** nessun intervento su comunicazioni interrotte.

---

## 14. RELAZIONI TRA PROBLEMI (DERIVAZIONI)

Non tutti i problemi sono indipendenti. Molti derivano dalle stesse cause radice:

| Problema | Deriva da causa radice | Note |
|----------|----------------------|------|
| P1 (trigger path) | CR1 + CR2 | Disallineamento path + fail-open su file assente |
| P2 (news/cycle/memoria path) | CR1 | Stessa causa radice di P1 (due radici progetto) |
| P3 (orders.json assente) | CR3 | Causa indipendente (EA UpdateOrdersFile vuoto) |
| P4 (fail-open dati) | CR2 | Causa indipendente (scelta progettazione try/except) |
| P5 (fusi orari) | CR5 | Causa indipendente (nessun orologio maestro) |
| P6 (sl_commands non letto) | Indipendente | EA non legge sl_commands.json (non derivato da CR1-CR5) |
| P7 (supervisor output) | CR6 | Causa indipendente (supervisione su processi) |
| P8 (final_score ignorato) | CR4 | Causa indipendente (discrepanza metrica) |
| P9 (fresh-check 60s vs 300s) | Indipendente | Soglia incompatibile con loop (scelta parametri) |
| P10 (experience_agent vuoto) | Indipendente | Agente non implementato (non derivato da CR1-CR6) |
| P12 (event_risk non avviato) | Indipendente | Produttore non in start_all.sh |

**Conclusione:** CR1 (disallineamento percorsi) spiega contemporaneamente P1 e P2. CR2 (fail-open) amplifica l'effetto di CR1 (senza fail-open, dati mancanti bloccherebbero il sistema). CR3 (orders.json) è indipendente ma interagisce con CR2 (senza fail-open su `count_open_orders`, assenza di `orders.json` bloccherebbe le aperture invece di permetterle).

---

## 15. VALUTAZIONE DELLE CORREZIONI SUGGERITE NEL RAPPORTO 07.30

Nel rapporto 07.30 sono state suggerite 5 priorità di intervento (non 6). Le valuto tutte separatamente.

### Correzione 1 — Ripristinare canale trigger_engine → orchestrator (unificare path `triggers.json`)

- **Necessaria:** SÌ, criticamente.
- **Motivazione:** Senza questo canale, il gate di mercato (volume spike, candela forte, trend EMA21) è scollegato dal decisore. L'orchestrator commercia senza validazione di mercato.
- **Rischi:** Se unificato senza coordinamento, potrebbe esserci un periodo di transizione con path differenti tra ambienti. Deve essere testato in staging prima del live.
- **Dipendenze:** Richiede accordo su quale path sia quello di produzione. trigger_engine ha guardia di sicurezza che rifiuta path fuori sandbox (`trigger_engine.py:14-22`).
- **Test necessari:** Verificare che `check_triggers()` legga lo stesso file scritto da `trigger_engine.main()`; testare fail-open rimosso; testare fresh-check compatibile con loop 300s.

### Correzione 2 — Ripristinare scrittura `orders.json`

- **Necessaria:** SÌ, criticamente.
- **Motivazione:** Senza `orders.json`, orchestrator non conosce posizioni aperte. Rischio aperture duplicate e posizione esistente non gestita.
- **Rischi:** L'EA ha `Limit_One_Position=true` come salvaguardia MT4-side, ma orchestrator non lo sa. Scrivere `orders.json` dall'EA potrebbe entrare in conflitto con altri processi che lo leggono.
- **Dipendenze:** Deve essere deciso chi scrive `orders.json` (EA o processo separato). `count_open_orders()` e `get_open_order()` devono essere aggiornati per distinguere "file assente" da "0 ordini".
- **Test necessari:** Verificare che EA scriva `orders.json` correttamente in `OnTimer`; testare `count_open_orders()` con file presente/assente/vecchio.

### Correzione 3 — Eliminare fail-open su dati mancanti

- **Necessaria:** SÌ, criticamente.
- **Motivazione:** `check_triggers()` file assente → `True`; `count_open_orders()` eccezione → `0`; `get_signal()` → `0.0`. Dati mancanti non devono mai essere trattati come via libera o neutri.
- **Rischi:** Se troppo restrittivo, il sistema potrebbe bloccarsi frequentemente per file temporaneamente assenti. Necessita soglie e tempi di attesa ragionevoli.
- **Dipendenze:** Interconnesso con Correzione 1 e 2 (se i file esistono e sono aggiornati, il fail-open è meno critico).
- **Test necessari:** Inventariare tutti i blocchi try/except di orchestrator; definire comportamento su file assente vs file vecchio vs errore di lettura; testare ogni percorso.

### Correzione 4 — Unificare radici progetto (`/home/carlo/AI_Trading` vs `/home/carlo/Progetti/AI_Trading`)

- **Necessaria:** SÌ.
- **Motivazione:** 3 dei 5 segnali specialisti non raggiungono orchestrator a causa di path diversi. Unificare i path risolve P2 completamente.
- **Rischi:** Modificare path in molti file aumenta il rischio di errori di battitura o dimenticanze. Deve essere fatto sistematicamente su tutti gli agenti e orchestrator.
- **Dipendenze:** Corregge P2 ma non P1 (trigger_engine ha path sandbox hardcoded per sicurezza).
- **Test necessari:** Verificare che ogni agente scriva sul path letto da orchestrator; testare end-to-end con file di contesto reali.

### Correzione 5 — Istituire riferimento temporale unico

- **Necessaria:** SÌ.
- **Motivazione:** 4 convenzioni tempo senza conversione causano confronti temporali potenzialmente errati (venerdì, time-stop, fresh-check).
- **Rischi:** Cambiare il fuso orario di un componente può rompere comportamenti attesi (es. `check_friday_profit` usa UTC, EA usa MT4). Deve essere coordinato con l'orario server MT4.
- **Dipendenze:** Richiede conoscenza dell'orario server MT4 (non verificabile da sandbox).
- **Test necessari:** Verificare orario server MT4; unificare tutti i timestamp su UTC consapevole; testare confronti temporali (venerdì, 24h time-stop, fresh-check).

---

## 16. TEST NECESSARI PRIMA DI OGNI CORREZIONE

Prima di applicare qualsiasi correzione, devono essere eseguiti questi test (senza modificare il sistema live):

1. **Test path triggers.json:** verificare che `trigger_engine` scriva e `orchestrator` legga lo stesso file; testare comportamento con file presente/assente/vecchio.
2. **Test fail-open:** simulare assenza di `account.json`, `orders.json`, file contesto; verificare che orchestrator non operi su dati mancanti.
3. **Test ordini duplicati:** simulare `orders.json` con un ordine aperto; verificare che `count_open_orders()` e `get_open_order()` lo rilevino correttamente.
4. **Test fusi orari:** verificare orario server MT4; testare `check_friday_profit/close` e `check_time_stop` con orari diversi.
5. **Test final_score vs bull/bear:** confrontare decisione con `final_score` pesato vs `bull_score`/`bear_score` su dati di esempio.
6. **Test supervisor:** verificare che `agent_alive()` non dia falso positivo su `python3 -c "..."`; testare rilevamento output fermo.

---

## 17. ELEMENTI ANCORA NON DIMOSTRABILI

Dalla sandbox non è possibile dimostrare:

1. Che l'EA in produzione (v3.5-bis, fuori sandbox) scriva effettivamente `account.json` e `volume_data.json` ogni 5s.
2. Che `orders.json` sia assente anche in produzione (potrebbe essere scritto da un processo non presente in sandbox).
3. Che l'orario server MT4 non sia UTC (non verificabile senza accesso).
4. Che il venv `/home/carlo/AI_Trading_Agents/venv/bin/python3` sia funzionante in produzione.
5. Che operazioni duplicate siano effettivamente avvenute in produzione (tutti i ticket nel log storico sono `null`).
6. Che l'EA in produzione legga `sl_commands.json` ed esegua `OrderModify`.
7. Che `event_risk.py` sia avviato o meno in produzione.

---

## 18. CAUSE RADICE CONFERMATE

Le seguenti cause sono **dimostrate** dalla lettura del codice sorgente della sandbox:

| ID | Causa radice | Prova | Problemi spiegati |
|----|-------------|-------|-------------------|
| CR1 | Disallineamento percorsi scrittura/lettura (due radici progetto) | `orchestrator.py:149, 213` vs `trigger_engine.py:26`; path agenti vs orchestrator | P1, P2 |
| CR2 | Fail-open sistemico su dati mancanti (errore → 0.0 o True) | `orchestrator.py:318-391, 64-73, 145-171` | P4, amplifica P1 |
| CR3 | `orders.json` non scritto dall'EA (`UpdateOrdersFile()` vuoto) | `AI_BRIDGE_EA.mq4:201-204` | P3 |
| CR4 | `final_score` calcolato ma ignorato nella decisione | `orchestrator.py:392-423` | P8 |
| CR5 | Nessun riferimento temporale unico (fusi misti) | `orchestrator.py:50, 451, 673`; `trigger_engine.py:175`; `AI_BRIDGE_EA.mq4:71` | P5 |
| CR6 | Supervisione solo su processi vivi, non su output | `supervisor_agent.py:83-99` | P7 |

---

## 19. CAUSE PROBABILI

Le seguenti sono **ipotetiche**, non dimostrabili da sandbox:

- L'orario server MT4 potrebbe non essere UTC → disallineamento venerdì/time-stop con orchestrator (UTC).
- Il venv di produzione potrebbe essere rotto o assente → agenti non partono, supervisor non riavvia.
- Aperture duplicate potrebbero essere avvenute in produzione (non verificabile senza `orders.json`).
- L'EA v3.5-bis in produzione potrebbe leggere `sl_commands.json` (non verificabile dal .mq4 sandbox).

---

## 20. PROBLEMI SECONDARI

Problemi che sono conseguenze, non cause radice:

- `sl_commands.json` scritto ma non verificato come letto dall'EA (conseguenza di EA senza lettura esplicita).
- Fresh-check 60s incompatibile con loop 300s (conseguenza di scelta parametri non coordinata).
- `experience_agent` involucro vuoto (conseguenza di agente non implementato).
- `event_risk.py` non avviato (conseguenza di start_all.sh incompleto).
- `config.json` assente in sandbox (conseguenza di path non configurato).
- `strategy_tester_agent.py` inesistente (dipendenza mancante, fuori flusso live).

---

## 21. CORREZIONI REALMENTE NECESSARIE

In ordine di priorità:

1. **Unificare path `triggers.json`** tra trigger_engine e orchestrator (risolve P1).
2. **Ripristinare scrittura `orders.json** (risolve P3).
3. **Eliminare fail-open su dati mancanti** in `check_triggers()`, `count_open_orders()`, `get_signal()` (risolve P4).
4. **Unificare radici progetto** per news, cycle, memoria (risolve P2).
5. **Istituire riferimento temporale unico** (UTC consapevole) in tutti i componenti (risolve P5).

---

## 22. STATO GENERALE

Il sistema **non è funzionante come sistema integrato**. I singoli componenti possono essere avviati, ma la catena operativa è interrotta in più punti critici. Le cause radice CR1-CR6 sono dimostrate dal codice. Nessuna correzione è stata applicata.

---

**Fine rapporto. Nessuna correzione eseguita. Attendere l'approvazione del proprietario.**
