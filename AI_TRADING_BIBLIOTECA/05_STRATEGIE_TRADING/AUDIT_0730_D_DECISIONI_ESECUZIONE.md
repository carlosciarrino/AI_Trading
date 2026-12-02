# AUDIT_0730_D_DECISIONI_ESECUZIONE

## Audit catena decisionale ed esecuzione AI Trading

Sandbox: `/home/carlo/Progetti/AI_Trading_sandbox`

Vincoli rispettati: nessun file modificato, nessun processo avviato/arrestato, nessun accesso all'originale `/home/carlo/Progetti/AI_Trading`, nessuna operazione MT4 o sul conto, nessuna installazione.

---

## 1. RACCOLTA E INTERPRETAZIONE DEI DATI DI MERCATO (agenti)

Gli agenti raccolgono dati da fonti esterne (rete) o da file MT4, poi scrivono file di contesto letti da orchestrator.

| Agente | Fonte dati | File scritto | Frequenza | Interpretazione |
|--------|-----------|-------------|-----------|-----------------|
| news_agent | Investing.com RSS (rete) | `news_context.txt` | 600s | Sentiment positivo/negativo/neutro da keyword |
| social_agent | Google News RSS (rete) | `social_context.txt` | 600s | Sentiment + volume + intensità 1-5 |
| volume_agent | `volume_data.json` (EA MT4, 5s) | `volume_context.txt` | 60s | Divergenza prezzo-volume, score -0.3/0/+0.3 |
| cycle_agent | yfinance EURUSD=X 5y daily (rete) | `cycles_context.txt` | 86400s | Media prezzo mensile (stagionalità) |
| technical_agent | yfinance EURUSD=X 15m (rete) + `volume_data.json` | `technical_context.txt` | 900s | EMA9/21, RSI, ADX, OBV, Bollinger, ATR, direzione LONG/SHORT/STAND_ASIDE |
| experience_agent | nessuna (solo sleep 3600s) | nessuna output | 3600s | Non produce output (involucro vuoto) |
| kronos_agent | `data/orders.json` (sandbox) | `/tmp/kronos_score.txt` | 60s | Score da diff open/close ultimo ordine |
| nzt_agent | `data/orders.json` (sandbox) | `/tmp/nzt_score.txt` | 60s | Range Frankfurt 8:00-16:00 Berlino |
| market_anomaly | `dati_storici_eurusd.csv` (originale) | `report_anomalie.txt` | 3600s | Anomalie volume e gap lunedì |
| signal_observer | `signals/signals.json` (originale) | `verified_signals.json`, `report.json` | 3600s | Verifica coerenza SL/TP entry |
| strategy_validator | `strategie_trovate.txt` (originale) | `strategie_valide.json` | 3600s | Chiama `strategy_tester_agent.py` (INESISTENTE) |
| reflection_agent | `decision_log.jsonl`, `orders.json` | `trading_memory.md` | 1800s | Lezioni deterministiche (no LLM) |

**Problema**: 3 dei 5 segnali usati da orchestrator (news, cycle, experience) scrivono in percorso diverso da quello letto da orchestrator (vedi Anomalia B2, B3, B4 in AUDIT_0730_B). social e volume arrivano ma possono avere fino a 10 min e 60s di età. technical_agent ha peso 0 in orchestrator (solo log).

---

## 2. INFORMAZIONI CHE ARRIVANO A ORCHESTRATOR

Orchestrator legge (per codice `orchestrator.py`):

1. `news_context.txt` — `/home/carlo/Progetti/AI_Trading/news_context.txt` (riga 310)
2. `social_context.txt` — `/home/carlo/Progetti/AI_Trading/social_context.txt` (riga 321)
3. `cycles_context.txt` — `/home/carlo/Progetti/AI_Trading/cycles_context.txt` (riga 332)
4. `volume_context.txt` — `/home/carlo/Progetti/AI_Trading/volume_context.txt` (riga 354)
5. `trading_memory.md` — `/home/carlo/Progetti/AI_Trading/trading_memory.md` (riga 365)
6. `triggers.json` — `/home/carlo/Progetti/AI_Trading/triggers.json` (riga 149) [rottura: trigger_engine scrive in sandbox]
7. `event_risk.json` — `/home/carlo/Progetti/AI_Trading/event_risk.json` (riga 732)
8. `account.json` — MT4 Files (riga 66, 78)
9. `orders.json` — MT4 Files (riga 78, 176, 382)
10. `ea_params.json` — MT4 Files (riga 37)
11. `technical_context.txt` — `/home/carlo/Progetti/AI_Trading/technical_context.txt` (righe 91, 106, 227, 759, 777)
12. yfinance EURUSD=X 15m (rete) per prezzo/ATR (righe 236, 442, 465, 482)

**Non arrivano a orchestrator**:
- Output di kronos_agent, nzt_agent, market_anomaly, signal_observer, strategy_validator (nessuno scrive file letti da orchestrator).
- Output di experience_agent (non scrive nulla).
- Output di trigger_engine (scrive in percorso diverso).
- Output di news_agent, cycle_agent, reflection_agent (scrivono in percorso diverso).

---

## 3. COME ORCHESTRATOR DECIDE BUY / SELL / NO TRADE

Il flusso decisionale è in `orchestrator.py`, funzione `main()` (riga 691) e `get_signal()` (riga 307).

### 3.1 Punteggio composito (`get_signal`, righe 307-430)

Legge 5 file contesto e assegna punteggi:
- `news`: -0.3 / 0 / +0.3 (peso 0.10)
- `social`: -0.2 / 0 / +0.2 (peso 0.15)
- `cycle`: -0.2 / 0 / +0.2 (peso 0.15)
- `volume`: variabile (peso 0.30)
- `experience`: -0.2 / 0 / +0.2 (peso 0.30)

Calcola `final_score` pesato (righe 392-404) ma **non lo usa per decidere**.

La decisione BUY/SELL/HOLD usa `bull_score` vs `bear_score` (righe 409-423): somma NON pesata di segnali positivi/negativi, con margine 0.05.
- Se `bull_score > bear_score + 0.05` → BUY
- Se `bear_score > bull_score + 0.05` → SELL
- Altrimenti → HOLD

**Contraddizione**: `final_score` calcolato e loggato ma ignorato nella decisione. I pesi configurati non influenzano l'esito reale.

### 3.2 Filtri di blocco (in `main()`, dopo `get_signal`)

Nell'ordine di esecuzione nel loop principale (righe 710-925):

1. `check_time_stop()` — chiude ordini >24h (riga 711)
2. `check_break_even()` — sposta SL a break-even (riga 712)
3. `check_trailing_stop()` — trailing stop dinamico (riga 713)
4. `check_friday_profit()` — C1 venerdì 15:00 UTC (riga 714)
5. `check_friday_close()` — C2 venerdì 20:00 UTC (riga 715)
6. `is_trading_hours(session)` — blocco fuori orario (riga 717)
7. `count_open_orders()` >= `max_orders` — blocco limite ordini (riga 722-744)
8. `check_triggers()` — gate trigger_engine (riga 725) [rottura percorso]
9. `event_risk.json` block — blocco notizie macro (riga 731-739)
10. `signal in ("BUY","SELL") and venerdì >= 19:00 UTC` — P013 blocco apertura (riga 751)
11. Filtro candela `signal: long` / `signal: short` in technical_context (riga 758-772)
12. Filtro trend EMA21 prezzo vs EMA (riga 775-804)
13. Filtro P055 trend bear/bull (riga 807-817)
14. Filtro RSI >70 / <30 (riga 819-830)
15. `check_triggers(check_fresh=True)` — trigger fresco <60s (riga 834)
16. `risk_manager.get_risk_decision()` — drawdown, side limit, margin, daily loss (riga 873)

Se tutti i filtri passano, invia comando all'EA via `AI_BRIDGE_CMD.txt` (riga 891-905).

---

## 4. ORCHESTRATOR CONSIDERA REALMENTE I RISULTATI DEGLI AGENTI?

**Parzialmente.**

- social_agent e volume_agent: i loro file vengono letti (stesso percorso), ma possono essere vecchi (fino a 10 min e 60s).
- news_agent, cycle_agent, reflection_agent: scrivono in percorso diverso, quindi i loro risultati NON arrivano a orchestrator (rotture B2, B3, B4).
- experience_agent: non scrive output; il segnale experience legge `trading_memory.md` scritto da reflection_agent (percorso diverso, quindi dati vecchi/assenti).
- technical_agent: peso 0, solo log.
- kronos, nzt, market_anomaly, signal_observer, strategy_validator: nessun output letto da orchestrator.

Conclusione: orchestrator considera solo 2 dei 5 segnali specialisti previsti, e potenzialmente obsoleti.

---

## 5. FILTRI CHE BLOCCANO BUY O SELL

| Filtro | File:riga | Condizione di blocco | Effetto |
|--------|-----------|---------------------|---------|
| Orario trading | orchestrator.py:49-61, 717 | fuori sessione configurata | salta ciclo |
| Max ordini | orchestrator.py:64-73, 722-744 | `open_count >= max_orders` | salta ciclo |
| Trigger gate | orchestrator.py:145-171, 725 | `trade_allowed=False` | salta ciclo |
| Trigger fresco | orchestrator.py:158-168, 834 | timestamp >60s | blocca apertura |
| Event risk | orchestrator.py:731-739 | `block=True` | salta ciclo |
| P013 venerdì sera | orchestrator.py:751-755 | venerdì e hour>=19 UTC | blocca apertura |
| Filtro candela | orchestrator.py:758-772 | manca `signal: long`/`short` | blocca BUY/SELL |
| Filtro trend EMA21 | orchestrator.py:775-804 | prezzo vs EMA21 contrario | blocca BUY/SELL |
| Filtro P055 | orchestrator.py:807-817 | trend bear con BUY / bull con SELL | blocca |
| Filtro RSI | orchestrator.py:819-830 | RSI>70 con BUY / RSI<30 con SELL | blocca |
| Risk drawdown | risk_manager.py:53-65 | drawdown >= max_drawdown_pct | halt |
| Risk side limit | risk_manager.py:95-107 | >=2 ordini stesso lato | halt |
| Risk margin | risk_manager.py:68-78 | free_margin <20% | halt |
| Risk daily loss | risk_manager.py:81-92 | daily_loss >= daily_loss_limit_pct | halt |

---

## 6. CONTRADDIZIONI TRA AGENTI

### Contraddizione C1 — pesi documentati vs codice
CONTESTO.md sez 3b: news 0.20, social 0.20, cycle 0.15, volume 0.25, experience 0.20.
Codice orchestrator.py righe 392-398: news 0.10, social 0.15, cycle 0.15, volume 0.30, experience 0.30.
**Conseguenza**: la documentazione non corrisponde al codice; non è verificabile quale peso guidi realmente.

### Contraddizione C2 — final_score vs bull_score/bear_score
`get_signal` calcola `final_score` pesato (righe 392-404) ma decide con somma non pesata `bull_score`/`bear_score` (righe 409-423).
**Conseguenza**: un segnale con `final_score` > +0.10 (soglia BUY documentata in CONTESTO.md) può risultare HOLD se `bull_score` <= `bear_score + 0.05`, e viceversa.

### Contraddizione C3 — esperienza fisso vs dinamico
Il segnale `experience` ha peso 0.30 (il più alto) ma `experience_agent.py` non scrive nulla e `reflection_agent` scrive in percorso diverso. Nel `decision_log.jsonl` storico `experience` è fisso a -0.2.
**Conseguenza**: il peso più alto si basa su dati statici o assenti.

### Contraddizione C4 — trigger fail-open vs blocco
`check_triggers()` su file assente restituisce `True` (fail-open, riga 170-171): mancanza di dati = commercia lo stesso. Ma `check_triggers(check_fresh=True)` su trigger >60s blocca (riga 164-166).
**Conseguenza**: assenza totale di gate → si commercia; gate presente ma vecchio → si blocca. Logica incoerente.

---

## 7. DETERMINAZIONE DI VOLUME, SL, TP

### Volume (lots)
`risk_manager.get_risk_decision(atr_value, action)` (riga 110-140):
- Carica `config/risk_budget.json` (max_lots=0.01, max_risk_pct=2.0, atr_multiplier=2.0, initial_balance=100000).
- Carica `account.json` (MT4).
- Check drawdown, side limit, margin, daily loss. Se halt → lots=0.
- `calculate_position_size()` (riga 30-50): `lots = risk_amount / (sl_distance * contract_size)`, `risk_amount = equity * max_risk_pct`, `sl_distance = atr * atr_multiplier`, `contract_size = 100000`. Arrotondato a 2 decimali, min 0.01, max max_lots.
- Orchestrator applica `risk["lots"]` (riga 879). Se <=0 → 0.01. Se social_confirm=="contradict" → lots/2 (riga 886).

### SL e TP (in orchestrator, riga 842-865)
- Scarica yfinance EURUSD=X 15m, calcola ATR (rolling 14: high-low).
- `sl_distance = atr * 1.0`, `tp_distance = atr * 1.5`.
- `sl_pips = abs(price - sl) / pip`, `tp_pips = abs(tp - price) / pip`, pip=0.0001.
- Comando inviato: `buy|sell lots sl_pips tp_pips` (riga 891).

### SL/TP dinamici post-apertura (O8)
- `check_break_even()` (riga 497-531): se profitto >= soglia dinamica (max(20 pip, ATR*2)), sposta SL a entry ±2 pip. Scrive `sl_commands.json`.
- `check_trailing_stop()` (riga 554-597): se prezzo > entry + 1.5*ATR (BUY) o < entry - 1.5*ATR (SELL), sposta SL. Scrive `sl_commands.json`.
- `check_friday_profit()` (riga 600-617): venerdì 15:00 UTC, chiude se PNL>0.
- `check_friday_close()` (riga 620-640): venerdì 20:00 UTC, chiude se PNL > -5 EUR.

**Problema**: `sl_commands.json` scritto da orchestrator ma l'EA .mq4 in sandbox non mostra lettura esplicita né `OrderModify` (rottura B6). Non verificabile che venga applicato.

---

## 8. GESTIONE DINAMICA DELLE POSIZIONI (O8) — CONFORMITÀ A SPECIFICHE

CONTESTO.md sez 3d descrive O8:
1. check_time_stop: chiude >24h — presente in orchestrator.py (riga 433-460).
2. check_break_even: SL a entry+2pip dopo 20pip profitto — presente (riga 497-531), soglia dinamica max(20, ATR*2) (P056, riga 519).
3. check_friday_profit (C1): venerdì 15:00 UTC PNL>0 — presente (riga 600-617).
4. check_friday_close (C2): venerdì 20:00 UTC chiusura se PNL>-5 — presente (riga 620-640).

**Tutti i 4 controlli sono eseguiti ad ogni ciclo (300s), anche fuori orario (riga 711-715).**

Problemi di conformità:
- `check_break_even` e `check_trailing_stop` scrivono `sl_commands.json` ma non c'è prova che l'EA li applichi (rottura B6).
- `check_time_stop` pulisce `open_time.json` solo se chiude per >24h (riga 456-459). I ticket chiusi per TP/SL/C1/C2 restano nel file (P070) → accumulo infinito.
- `check_friday_close` ritenta ogni 5 min se fallisce (P014) → log rumorosi.
- `check_friday_profit` e `check_friday_close` usano UTC; l'EA usa `Hour()` (orario MT4, forse non UTC) → possibile disallineamento giorno/venerdì.

---

## 9. RUOLO DEL SUPERVISOR NELLE DECISIONI E CONTROLLO RISCHIO

`supervisor_agent.py`:
- Ciclo 300s (riga 291).
- `agent_status()` (riga 102-103): controlla processi vivi tramite `ps`.
- `check_financial_limits()` (riga 114-140): 
  1. `check_consecutive_losses()` (riga 143-157): 3 ordini chiusi consecutivi in perdita → blocco.
  2. Drawdown totale vs initial_balance (>=8% → blocco).
  3. PNL giornaliero (balance vs equity, >=3% → blocco).
- Se limite superato: `kill_orchestrator()` (riga 160-167) uccide tmux session `ai_workforce`, scrive `ALERT.md` (riga 207-221), non riavvia.
- Se tutto OK: riavvia agenti critici fermi (`CRITICAL` = ai_workforce, trigger_engine, news_agent, social_agent, cycle_agent).
- Scrive `audit_status.json` ogni 300s (riga 223-241).

**Limiti del supervisor**:
- Non verifica qualità delle comunicazioni (solo processo vivo).
- Non controlla freschezza file output agenti.
- Non monitora `scouting_agent` (non in `SCRIPTS`).
- Se venv rotto (`/home/carlo/AI_Trading_Agents/venv/bin/python3`, riga 31), non può riavviare nulla.
- `agent_alive()` matcha qualsiasi `python3` con script negli args → falso positivo potenziale (P068).
- Non ha potere decisionale sulle aperture orchestrator: può solo uccidere l'intera sessione.

---

## 10. COSA RICEVE IL BRIDGE

L'EA MT4 (`AI_BRIDGE_EA.mq4` v3.4 in sandbox, v3.5-bis documentato in produzione) riceve:
- `AI_BRIDGE_CMD.txt` — comando da orchestrator: `buy|sell lots sl_pips tp_pips` o `close ticket`.
- Legge `AI_BRIDGE_CMD.txt` in `OnTick`, esegue, cancella il file (one-shot).
- Scrive esito in `AI_BRIDGE_RES.txt`: `OK: ticket` o `ERR: errore`.
- Scrive `account.json` ogni 5s (OnTimer).
- Scrive `volume_data.json` ogni 5s (OnTimer).
- `ea_params.json` con MaxOrders (documentato).
- Dovrebbe scrivere `orders.json` ma `UpdateOrdersFile()` è vuoto nel .mq4 sandbox.

**Problema**: orchestrator invia SL/TP in PIPS (riga 891), CONTESTO.md sez 3c documenta prezzi assoluti (`sl_price`, `tp_price`). L'EA .mq4 interpreta come PIPS (righe 138-140). Codice e EA concordano su PIPS; documentazione discordante.

---

## 11. CONFRONTO ORDINE RICHIESTO / TRASMESSO / REGISTRATO

Non esistono dati sufficienti nella sandbox per confrontare ordine richiesto, trasmesso e registrato end-to-end:

- `decision_log.jsonl` storico (14-16/10/2026) ha tutti `ticket: null` (tranne alcune linee con `ea_err` e ticket null).
- Nessun `orders.json`/`account.json` attuale in sandbox (percorsi MT4 esterni, accesso vietato).
- Nessun log bridge attuale in sandbox.
- Nessun Magic Number, ticket o commento correlabile tra orchestrator e MT4 nei dati sandbox.

**Dichiarazione**: la correlazione tra ordine richiesto da orchestrator, ordine trasmesso all'EA e ordine eseguito su MT4 **non è dimostrabile** dai dati disponibili in sandbox. Il `decision_log.jsonl` storico mostra casi di `ea_err` (errore bridge, ordine non eseguito, ticket null) e `action_taken: "none"` (maggioranza, motivo `score_neutro`).

---

## 12. DUPLICAZIONI, CANCELLAZIONI, REINSERIMENTI DI ORDINI PENDENTI

Nel codice sandbox non risultano meccanismi di duplicazione o reinserimento anomalo di ordini pendenti:

- `check_time_stop` pulisce ticket chiusi solo se chiuso per >24h (riga 456-459). Ticket chiusi per TP/SL/C1/C2 restano in `open_time.json` (accumulo, P070).
- `sl_commands.json` viene append-only (riga 534-548): ogni chiamata aggiunge un comando, non sovrascrive. Se lo stesso ticket riceve più comandi, l'EA potrebbe applicarli in sequenza. Nessun tracciamento dell'ultimo SL inviato per evitare riscritture duplicate (P071).
- `open_time.json` viene scritto con timestamp iniziale (riga 447) e aggiornato solo a chiusura time-stop.

**Anomalia**: `sl_commands.json` append-only senza dedup → possibile invio di molti comandi SL per lo stesso ticket se il ciclo si ripete. `open_time.json` accumulo infinito di ticket chiusi.

---

## 13. GESTIONE DELLE POSIZIONI GIA' APERTE

Orchestrator gestisce posizioni aperte tramite:
- `count_open_orders()` da `account.json` (riga 64-73): conta `open_orders`. Su eccezione restituisce 0 (rischio: crede 0 ordini aperti anche se MT4 ne ha uno).
- `get_open_order()` da `orders.json` (riga 76-86): restituisce primo ordine con status "open". Su eccezione restituisce None.
- `get_asymmetric_thresholds()` (riga 173-189): analizza ultimi 3 ordini chiusi per soglie asimmetriche buy/sell.
- `check_time_stop`, `check_break_even`, `check_trailing_stop`, `check_friday_profit`, `check_friday_close` agiscono sull'ordine aperto restituito da `get_open_order()`.

**Problema critico**: `orders.json` non è scritto da nessuno (EA `UpdateOrdersFile()` vuoto, rottura B5). Se il file è assente o vecchio:
- `count_open_orders()` su eccezione → 0 → orchestrator crede di non avere posizioni aperte → rischio aperture duplicate.
- `get_open_order()` su eccezione → None → nessun controllo su posizione esistente (break-even, trailing, time-stop non applicati).

---

## 14. PROBLEMI STORICI DOCUMENTATI — ANCORA PRESENTI?

I problemi documentati in `docs/STATO_SISTEMA.md` (sez 3, righe 226-233) e `docs/PENDENZE.md`:

| Problema storico | Stato nel codice sandbox | Ancora presente? |
|-----------------|------------------------|------------------|
| EA UpdateOrdersFile accumula ordini senza cancellazione | `AI_BRIDGE_EA.mq4` righe 201-204: `UpdateOrdersFile()` vuoto | SÌ (non scrive orders.json) |
| supervisor venv rotto | `supervisor_agent.py` riga 31: PY path hardcoded | SÌ (codice non modificato) |
| web_app ridotto | `web_app.py` presente, funzionalità limitate | SÌ |
| saldo non letto da MT4 | `account.json` percorso MT4 esterno, non verificabile | NON VERIFICABILE |
| loop sell non diagnosticato | Nessuna modifica nella logica sell | SÌ (non verificabile senza dati MT4) |
| Supervisor falso positivo P001 | `supervisor_agent.py` v3-bis con `ps -eo comm,args` | RISOLTA in codice (ma P068 falso positivo potenziale) |
| Agenti muti P004 | `experience_agent` non scrive; altri scrivono file | SÌ per experience_agent |
| CLOSE maiuscolo P012 | `orchestrator.py` riga 125: `f"close {ticket}\n"` (minuscolo) | RISOLTA |
| Nessun blocco venerdì sera P013 | `orchestrator.py` riga 751: blocco >=19:00 UTC venerdì | RISOLTA |
| Ordine 319798 weekend P015 | Storico, non ripetuto nel codice | N/D (storico) |
| tools/ archivio fossile | Spostato in archive | RISOLTA |

**Conclusione**: i problemi strutturali (orders.json non scritto, sl_commands non letto dall'EA, supervisor venv, experience_agent vuoto) risultano ancora presenti nel codice sandbox. I problemi di formato comando (CLOSE maiuscolo) e blocco venerdì sono risolti.

---

## TABELLA RIEPILOGATIVA ANOMALIE DECISIONALI

| Anomalia | Decisione attesa | Decisione effettiva | Dati disponibili | Componente | Prova tecnica | Conseguenza |
|----------|-----------------|---------------------|------------------|------------|---------------|-------------|
| Rottura trigger | Gate mercato blocca/apre | commercia senza gate (fail-open) | `triggers.json` assente nel percorso letto | orchestrator `check_triggers` | riga 149 vs trigger_engine riga 26 | operazioni senza validazione volume/candela/trend |
| Segnali mancanti | news/cycle/experience influenzano | sempre 0.0 o assenti | file in percorso diverso | orchestrator `get_signal` | righe 310, 332, 365 | punteggio composito incompleto |
| final_score ignorato | decisione basata su final_score pesato | basata su bull_score/bear_score non pesato | `final_score` calcolato | orchestrator `get_signal` | righe 392-423 | pesi configurati non influenzano |
| orders.json assente | conteggio ordini reali | 0 ordini (eccezione→0) | file non scritto da nessuno | orchestrator `count_open_orders` | riga 64-73 | rischio aperture duplicate |
| sl_commands non letto | SL modificato dall'EA | non verificabile | EA non legge sl_commands.json | orchestrator `write_sl_command` | riga 534-548 | break-even/trailing potenzialmente ineseguiti |
| fresh-check 60s vs loop 300s | trigger fresco autorizza | trigger >60s scartato | trigger scritto ogni 15s, letto ogni 300s | orchestrator `check_triggers` | riga 164 vs riga 25 | aperture bloccate per trigger "vecchio" |
| Pesi doc vs codice | pesi CONTESTO.md | pesi diversi nel codice | configurazione | orchestrator `get_signal` | CONTESTO.md sez 3b vs righe 392-398 | comportamento non documentato |
| Esperienza statica | experience aggiornato da reflection | -0.2 fisso (storico) | `trading_memory.md` percorso diverso | reflection → orchestrator | riga 6 reflection vs riga 365 orchestrator | peso 0.30 su dati statici |
| open_time accumulo | ticket chiusi rimossi | ticket restano per sempre | `open_time.json` | orchestrator `check_time_stop` | riga 456-459 | accumulo infinito file |
| sl_commands append-only | dedup per ticket | comandi duplicati | `sl_commands.json` | orchestrator `write_sl_command` | riga 534-548 | molti comandi SL stesso ticket |
| Fusi orari misti | timestamp confrontabili | non confrontabili | decision_log (locale) vs triggers (UTC) | tutti i componenti | orchestrator riga 673 vs trigger_engine riga 175 | confronti temporali errati |

---

## 15. SINTESI

La catena decisionale va dalla raccolta dati (agenti contesto) al punteggio composito, attraverso molti filtri di blocco, fino all'invio del comando all'EA MT4.

Tuttavia, la catena è interrotta in diversi punti:
- 3 dei 5 segnali specialisti non raggiungono orchestrator (percorsi diversi).
- `orders.json` non è scritto da nessuno: orchestrator non conosce le posizioni reali.
- `sl_commands.json` scritto ma non verificato come letto dall'EA.
- `final_score` calcolato ma ignorato nella decisione reale.
- Nessuna distinzione tra dato aggiornato, vecchio, mancante, non valido.
- Nessun confronto dimostrabile tra ordine richiesto, trasmesso e registrato (dati MT4 assenti in sandbox).

Il supervisor controlla solo processi vivi e limiti finanziari, non la qualità delle comunicazioni né la correttezza delle decisioni orchestrator.

Non sono state apportate modifiche ai file. Nessun processo avviato o arrestato. Nessuna operazione MT4 effettuata.

Fine rapporto. Attendere prossimo incarico.