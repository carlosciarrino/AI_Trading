# AUDIT_0730_FASE2_COMUNICAZIONI

## Percorso ricostruito delle informazioni

CATTENUTA ATTESA (per i documenti di progetto):
DATI (agenti contesto) → AGENTI → ORCHESTRATOR → GESTIONE DINAMICA (risk_manager) → SUPERVISOR → BRIDGE (EA MT4)

Di seguito il percorso effettivo verificato nel codice sandbox, con indicazione di dove si interrompe o è incoerente.

---

## 2.1 TABELLA DI PASSAGGIO INFORMAZIONI (scrittura vs lettura)

| Informazione | Chi scrive | Percorso scrittura (codice) | Chi legge | Percorso lettura (codice) | Risultato |
|--------------|-----------|-----------------------------|-----------|---------------------------|-----------|
| `news_context.txt` (sentiment macro) | news_agent | `~/AI_Trading/news_context.txt` (= `/home/carlo/AI_Trading/`) | orchestrator `get_signal()` | `/home/carlo/Progetti/AI_Trading/news_context.txt` | **ROTTO**: percorsi diversi. news_agent scrive in `/home/carlo/AI_Trading/`, orchestrator legge in `/home/carlo/Progetti/AI_Trading/`. |
| `social_context.txt` | social_agent | `~/Progetti/AI_Trading/social_context.txt` | orchestrator `get_signal()` | `/home/carlo/Progetti/AI_Trading/social_context.txt` | OK (stesso percorso) |
| `cycles_context.txt` | cycle_agent | `~/AI_Trading/cycles_context.txt` (= `/home/carlo/AI_Trading/`) | orchestrator `get_signal()` | `/home/carlo/Progetti/AI_Trading/cycles_context.txt` | **ROTTO**: percorsi diversi. |
| `volume_context.txt` | volume_agent | `~/Progetti/AI_Trading/volume_context.txt` | orchestrator `get_signal()` | `/home/carlo/Progetti/AI_Trading/volume_context.txt` | OK (stesso percorso) |
| `trading_memory.md` (experience) | reflection_agent | `~/AI_Trading/trading_memory.md` (= `/home/carlo/AI_Trading/`) | orchestrator `get_signal()` | `/home/carlo/Progetti/AI_Trading/trading_memory.md` | **ROTTO**: percorsi diversi. |
| `technical_context.txt` | technical_agent | `/home/carlo/Progetti/AI_Trading/technical_context.txt` | orchestrator (`get_technical_trend`, `get_rsi`, filtri) e trigger_engine | stesso percorso / sandbox | OK per orchestrator; trigger_engine legge sandbox (`/home/carlo/Progetti/AI_Trading_sandbox/technical_context.txt`) |
| `triggers.json` (gate mercato) | trigger_engine | `sandbox/triggers.json` (`/home/carlo/Progetti/AI_Trading_sandbox/triggers.json`) | orchestrator `check_triggers()` | `/home/carlo/Progetti/AI_Trading/triggers.json` (ORIGINALE) | **ROTTO**: trigger_engine scrive in sandbox, orchestrator legge nell'originale. Il gate di trigger_engine NON raggiunge mai l'orchestrator. |
| `decision_log.jsonl` | orchestrator | `/home/carlo/Progetti/AI_Trading/decision_log.jsonl` (ORIGINALE) | reflection_agent `load_decision_context` | `~/AI_Trading/decision_log.jsonl` (= `/home/carlo/AI_Trading/`) | **ROTTO**: percorsi diversi. reflection non legge le decisioni dell'orchestrator. |
| `account.json` (telemetria conto) | EA MT4 (OnTimer, 5s) | MT4 Files `account.json` | orchestrator `count_open_orders`, risk_manager, supervisor | MT4 Files `account.json` | OK (stesso percorso MT4, se l'EA effettivamente scrive; docs segnalano anomalia saldo). |
| `orders.json` (stato ordini) | NESSUNO (EA `UpdateOrdersFile()` vuoto) | — | orchestrator `count_open_orders`, `get_open_order`, `get_asymmetric_thresholds`; risk_manager `check_side_limit`; reflection | MT4 Files `orders.json` | **ROTTO / NON VERIFICABILE**: l'EA non scrive `orders.json`. Se il file è assente o vecchio, orchestrator crede che non ci siano posizioni aperte (count_open_orders restituisce 0 su eccezione) e rischia aperture duplicate. Chi lo mantenga è NON VERIFICABILE. |
| `volume_data.json` (volume reale MT4) | EA MT4 (OnTimer, 5s) | MT4 Files `volume_data.json` | trigger_engine `read_volume_mt4`; volume_agent `read_volume_data` | MT4 Files `volume_data.json` | OK (stesso percorso MT4). |
| `sl_commands.json` (modifica SL) | orchestrator `write_sl_command` | MT4 Files `sl_commands.json` | EA MT4 (documentato, ma nel .mq4 sandbox non c'è lettura esplicita di sl_commands.json; solo OnTimer generico) | MT4 Files | **NON VERIFICABILE**: l'EA sandbox non mostra lettura esplicita di `sl_commands.json`. |
| `AI_BRIDGE_CMD.txt` (comando ordine) | orchestrator `main()` | MT4 Files `AI_BRIDGE_CMD.txt` | EA MT4 `OnTick` | MT4 Files `AI_BRIDGE_CMD.txt` | OK (stesso percorso). |
| `AI_BRIDGE_RES.txt` (esito ordine) | EA MT4 `OnTick` | MT4 Files `AI_BRIDGE_RES.txt` | orchestrator `read_bridge_result` | MT4 Files `AI_BRIDGE_RES.txt` | OK (stesso percorso). |
| `ea_params.json` (MaxOrders) | EA MT4 (documentato) | MT4 Files `ea_params.json` | orchestrator `get_max_orders` | MT4 Files `ea_params.json` | OK (stesso percorso, se l'EA lo scrive). |
| `open_time.json` (timestamp apertura) | orchestrator `check_time_stop` | MT4 Files `open_time.json` | orchestrator `check_time_stop` | MT4 Files `open_time.json` | OK (autoconsistente). |
| `event_risk.json` (blocco notizie) | event_risk.py | `/home/carlo/Progetti/AI_Trading/event_risk.json` | orchestrator `main()` | `/home/carlo/Progetti/AI_Trading/event_risk.json` | OK (stesso percorso originale, ma event_risk.py non risulta avviato da start_all.sh → NON VERIFICABILE se venga scritto). |

---

## 2.2 ROTTURE DI COMUNICAZIONE INDIVIDUATE

### Rottura A: triggers.json (trigger_engine → orchestrator)
`trigger_engine.py` (riga 26) scrive `OUTPUT_JSON = sandbox/triggers.json`. `orchestrator.py` `check_triggers()` (riga 149) legge `/home/carlo/Progetti/AI_Trading/triggers.json` (percorso originale, fuori sandbox).
**Effetto**: l'output del trigger_engine non arriva mai all'orchestrator. Il gate di mercato (volume spike, candela forte, trend EMA21) è scollegato dal decisore.
**Verifica nel codice**: confrontare riga 26 di `trigger_engine.py` con riga 149 di `orchestrator.py`. Percorsi diversi.

### Rottura B: news_context.txt (news_agent → orchestrator)
`news_agent.py` riga 9: `CONTEXT_PATH = os.path.expanduser("~/AI_Trading/news_context.txt")` → `/home/carlo/AI_Trading/news_context.txt`.
`orchestrator.py` riga 310: legge `/home/carlo/Progetti/AI_Trading/news_context.txt`.
**Effetto**: il sentiment news scritto da news_agent non è letto dall'orchestrator. Il segnale news resta a 0.0 (confermato da `decision_log.jsonl`: `news` varia ma solo perché orchestrator legge un file diverso/vecchio; in realtà nel log `news` appare -0.3/+0.3/0.0, quindi orchestrator legge QUALCOSA, ma potrebbe essere un file residuo originale, non quello aggiornato da news_agent in sandbox).

### Rottura C: cycles_context.txt (cycle_agent → orchestrator)
`cycle_agent.py` riga 4: `CYCLES_PATH = os.path.expanduser("~/AI_Trading/cycles_context.txt")` → `/home/carlo/AI_Trading/`.
`orchestrator.py` riga 332: legge `/home/carlo/Progetti/AI_Trading/cycles_context.txt`.
**Effetto**: il segnale ciclo non arriva all'orchestrator. `cycle` è sempre 0.0 nel log (confermato).

### Rottura D: trading_memory.md / decision_log.jsonl (reflection ↔ orchestrator)
`reflection_agent.py` riga 6: `MEMORY_PATH = ~/AI_Trading/trading_memory.md`; riga 7: `DECISION_LOG = ~/AI_Trading/decision_log.jsonl` → `/home/carlo/AI_Trading/`.
`orchestrator.py` riga 365: legge `/home/carlo/Progetti/AI_Trading/trading_memory.md`; riga 18: scrive `DECISION_LOG = /home/carlo/Progetti/AI_Trading/decision_log.jsonl`.
**Effetto**: reflection non legge le decisioni dell'orchestrator e non scrive la memoria che l'orchestrator consulta. Il segnale experience (`-0.2` fisso nel log) non è aggiornato da riflessioni reali.

### Rottura E: orders.json non scritto dall'EA
`AI_BRIDGE_EA.mq4` righe 201-204: `UpdateOrdersFile()` è intenzionalmente vuoto. Nessun altro componente in sandbox risulta scrivere `orders.json`.
**Effetto**: orchestrator non conosce le posizioni realmente aperte su MT4. `count_open_orders()` (riga 64) su eccezione restituisce 0 → il sistema crede di avere 0 ordini aperti anche se MT4 ne ha uno. Rischio di aperture duplicate e mancata gestione posizione esistente.

### Rottura F: sl_commands.json non letto dall'EA (sandbox)
L'EA `AI_BRIDGE_EA.mq4` in sandbox non contiene lettura esplicita di `sl_commands.json` né `OrderModify`. I comandi di break-even/trailing scritti da orchestrator in `sl_commands.json` potrebbero non essere applicati.
**Effetto**: gestione dinamica SL (break-even, trailing) scrivibile ma NON VERIFICABILE che venga eseguita dall'EA.

---

## 2.3 DATI AGGIORNATI? (freschezza)

- `trigger_engine` scrive `triggers.json` ogni 15s. Ma orchestrator legge un altro file (rottura A).
- `technical_agent` aggiorna ogni 900s (15 min). Orchestrator lo legge ogni 300s → dati possono avere fino a 15 min di età.
- `cycle_agent` aggiorna ogni 86400s (24h). Orchestrator legge ogni 300s → dati ciclo possono avere fino a 24h di età.
- `news_agent` e `social_agent` ogni 600s (10 min).
- `volume_agent` ogni 60s.
- `account.json` e `volume_data.json` dall'EA ogni 5s.
- Orchestrator main loop: 300s (5 min).

**Conclusione**: gli agenti lavorano con intervalli temporali differenti (15s a 24h). I dati possono essere già vecchi quando usati (es. ciclo fino a 24h, tecnico fino a 15 min).

---

## 2.4 UN AGENTE PUÒ RISULTARE ATTIVO PUR NON PRODUCENDO INFORMAZIONI?

Sì. `experience_agent.py` (righe 9-13) stampa un messaggio di avvio e poi fa solo `time.sleep(3600)` in un ciclo infinito. Non scrive più nulla (commento riga 3-5: "La memoria vera è in trading_memory.md, gestita da reflection_agent. Questo agente non scrive più in experiences.json."). Il supervisor lo vede come attivo (processo python3 vivo) ma non produce informazioni utili.

`kronos_agent`, `nzt_agent`, `market_anomaly`, `signal_observer`, `strategy_validator` hanno log vuoti per docs (P004) ma sono lanciati da `start_all.sh`; il supervisor li vede attivi se il processo è vivo, anche se non producono output utile per il trading.

---

## 2.5 IL SUPERVISOR RILEVA CORRETTAMENTE AGENTI ASSENTI O BLOCCATI?

Parzialmente. `supervisor_agent.agent_alive()` (righe 83-99) esegue `ps -eo comm,args` e cerca lo script nel nome processo.
- Problema P001 (documentato ORGANIGRAMMA): controlla nome sessione tmux / processo, non sempre il processo figlio reale.
- Problema P068: `agent_alive()` matcha qualsiasi `python3` con `<script>.py` negli argomenti, incluso `python3 -c "..."` → falso positivo potenziale.
- Il percorso venv `PY = /home/carlo/AI_Trading_Agents/venv/bin/python3` (riga 31): se il venv è rotto/assente (docs/STATO_SISTEMA segnala "supervisor venv rotto"), gli agenti non partono e il supervisor non può riavviarli.
- `scouting_agent` NON è in `SCRIPTS` del supervisor → non monitorato, non riavviato.
- Il supervisor non verifica che un agente stia effettivamente scrivendo i suoi file di output (es. news_agent attivo ma `news_context.txt` fermo).

---

## 2.6 PERCORSI E NOMI DI FILE DISCORDANTI

Confermate le seguenti discordanze di percorso tra scrittore e lettore (già in tabella 2.1):
1. `news_context.txt`: `/home/carlo/AI_Trading/` vs `/home/carlo/Progetti/AI_Trading/`
2. `cycles_context.txt`: `/home/carlo/AI_Trading/` vs `/home/carlo/Progetti/AI_Trading/`
3. `trading_memory.md`: `/home/carlo/AI_Trading/` vs `/home/carlo/Progetti/AI_Trading/`
4. `decision_log.jsonl`: orchestrator scrive `/home/carlo/Progetti/AI_Trading/`, reflection legge `/home/carlo/AI_Trading/`
5. `triggers.json`: trigger_engine scrive sandbox, orchestrator legge originale `/home/carlo/Progetti/AI_Trading/`

Esistono inoltre due radici di progetto diverse nei codici: `/home/carlo/Progetti/AI_Trading` (maggioranza) e `/home/carlo/AI_Trading` (news_agent, cycle_agent, reflection_agent). Non è verificabile quale sia la "vera" radice in produzione senza accedere all'originale (vietato).

---

## 2.7 SEGUIMENTO DI SEGNALI DI ESEMPIO

Non esistono dati sufficienti nel sandbox per seguire un segnale BUY/SELL/NO TRADE end-to-end in tempo reale:
- `decision_log.jsonl` contiene solo storico 14-16/10/2026, tutti con `ticket: null`.
- Nessun file di contesto attuale (`technical_context.txt`, `news_context.txt`, ecc.) è presente in sandbox (sono percorsi esterni alla sandbox, non leggibili per divieto).
- Nessun `orders.json`/`account.json` attuale è presente in sandbox (percorsi MT4 esterni).

Si può solo ricostruire il percorso logico dal codice:

### Segnale BUY (percorso logico, non verificato su dati reali)
1. Agenti scrivono file contesto (news, social, volume, cycle, memory).
2. Orchestrator `get_signal()` legge i 5 file contesto, calcola `bull_score` e `bear_score`.
3. Se `bull_score > bear_score + 0.05` → segnale BUY.
4. `main()` chiama `check_triggers()` → legge `triggers.json` (percorso originale, rottura A: file probabilmente assente → eccezione → ritorna `True`, fail-open).
5. `check_triggers(check_fresh=True)` → se timestamp > 60s → rifiuta (blocca apertura).
6. Legge `event_risk.json` → se `block=True` → blocca.
7. `count_open_orders()` da `account.json` → se >= max_orders → blocca.
8. `risk_manager.get_risk_decision(atr, "buy")` → se halt → blocca; altrimenti `lots`.
9. Filtro candela (`signal: long` in technical_context), filtro trend EMA21, filtro P055, filtro RSI.
10. Calcola SL/TP da ATR yfinance, invia `AI_BRIDGE_CMD.txt` (`buy lots sl_pips tp_pips`).
11. EA esegue, scrive `AI_BRIDGE_RES.txt` (`OK: ticket` o `ERR: errore`).
12. Orchestrator legge esito, logga in `decision_log.jsonl`.

Punti di rottura nel percorso BUY: rottura A (trigger), rottura B/C/D (segnali news/ciclo/memoria non arrivano), rottura E (ordini aperti non visibili), rottura F (SL comandi non verificabili).

### Segnale SELL
Simmetrico al BUY. Nel `decision_log.jsonl` storico si vedono segnale SELL (linee 1-3, motivo `signal_ok` ma ticket null; linee 74-79, motivo `ea_err` con errore `ERR: 4107` → bridge fallito, ordine non eseguito, ticket null). Questo conferma che quando il bridge restituisce errore, l'ordine non viene inviato e il ticket resta null.

### Segnale NO TRADE (HOLD)
Maggioranza delle righe di `decision_log.jsonl`: `action_taken: "none"`, `reason: "score_neutro"`, ticket null. Il punteggio composito resta entro il margine di pareggio o i segnali sono insufficienti.

---

## 2.8 DUPLICAZIONI, SOVRASCRITTURE, FORMATI INCOMPATIBILI

- `get_signal()` calcola `final_score` (pesato) ma NON lo usa per decidere: la decisione BUY/SELL/HOLD usa `bull_score` vs `bear_score` (NON pesati, somma grezza di segnali positivi/negativi) con margine 0.05 (righe 409-423). `final_score` viene solo stampato e loggato. **Incompatibilità tra metrica calcolata e metrica usata per decidere.**
- `check_triggers()` in eccezione (file assente) ritorna `True` (fail-open, riga 170-171): mancanza di dati = si commercia lo stesso.
- `count_open_orders()` in eccezione restituisce 0: mancanza di dati = si assume 0 ordini aperti (rischio sovra-apertura).
- Formato comando orchestrator → EA: `buy lots sl_pips tp_pips` (riga 891). Documento `CONTESTO.md` sez 3c riporta `buy lots sl_price tp_price` (prezzi assoluti). L'EA interpreta parti 3 e 4 come PIPS (righe 138-140). Codice e EA concordano su PIPS; la documentazione è discordante (errore documentale, non verificabile in produzione).
- `decision_log.jsonl` storico ha pesi diversi da quelli del codice attuale (log: news 0.2, social 0.2, cycle 0.15, volume 0.25, experience 0.2 → contratto CONTESTO.md; codice attuale: news 0.1, social 0.15, cycle 0.15, volume 0.3, experience 0.3). Il log storico riflette una versione precedente del codice.

---

## 2.9 SUPERVISOR E AGENTI ASSSENTI/BLOCCATI

Il supervisor aggiorna `audit_status.json` con lo stato di ogni agente e `has_issue` se un critico è fermo o i limiti finanziari falliscono. Tuttavia:
- Non verifica la freschezza dei file di output degli agenti (solo che il processo sia vivo).
- Non monitora `scouting_agent`.
- Se il venv è rotto, non può riavviare nulla.
- Non rileva il caso "agente attivo ma output fermo" (es. cycle_agent con `cycles_context.txt` non aggiornato).

---

## 2.10 SOMMARIO FASE2

Le comunicazioni tra componenti sono INTERROTTE o INCOMPLETE in almeno 5 punti (rotture A-F). Il percorso DATI → AGENTI → ORCHESTRATOR → GESTIONE DINAMICA → SUPERVISOR → BRIDGE non è integralmente percorribile nel codice sandbox perché:
1. trigger_engine scrive in un percorso che orchestrator non legge.
2. news, cycle, memoria scrivono in un percorso diverso da quello letto da orchestrator.
3. `orders.json` non è scritto da nessuno (EA non lo mantiene).
4. `sl_commands.json` potrebbe non essere letto dall'EA.
5. Diversi agenti scrivono/leggono radici di progetto diverse (`/home/carlo/AI_Trading` vs `/home/carlo/Progetti/AI_Trading`).

Non è possibile seguire un segnale BUY/SELL/NO TRADE end-to-end su dati reali perché i file di contesto e stato attuali risiedono fuori dalla sandbox (divieto di accesso).
