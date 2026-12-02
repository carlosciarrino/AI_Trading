# AUDIT_0730_FASE1_INVENTARIO

## Inventario completo dei componenti nella Sandbox

Percorso sandbox: `/home/carlo/Progetti/AI_Trading_sandbox`
Progetto originale (NON toccato, NON letto durante l'audit): `/home/carlo/Progetti/AI_Trading`

---

## 1. ORCHESTRATORE (cervello)

**File responsabile**: `orchestrator.py` (932 righe)
**Funzione prevista**: legge i 5 segnali di contesto, calcola un punteggio composito, decide BUY/SELL/HOLD, applica filtri (trend, RSI, candela, trigger fresco), calcola volume/SL/TP tramite risk_manager, invia comando all'EA tramite `AI_BRIDGE_CMD.txt`, legge esito da `AI_BRIDGE_RES.txt`, gestisce posizione aperta (time-stop, break-even, trailing stop, chiusura venerdì), logga decisioni in `decision_log.jsonl`.
**Ciclo**: `MAIN_LOOP_SLEEP = 300` secondi (5 minuti).
**Input ricevuti**: `news_context.txt`, `social_context.txt`, `cycles_context.txt`, `volume_context.txt`, `trading_memory.md`, `technical_context.txt`, `triggers.json`, `event_risk.json`, `account.json` (MT4), `orders.json` (MT4), `ea_params.json` (MT4), prezzo/ATR da yfinance (rete).
**Output prodotti**: `AI_BRIDGE_CMD.txt` (MT4), `sl_commands.json` (MT4), `open_time.json` (MT4), `decision_log.jsonl` (per ora nel percorso originale `/home/carlo/Progetti/AI_Trading/decision_log.jsonl`).
**Comunica con**: risk_manager (import diretto), EA MT4 (file comando/risposta), tutti i file di contesto.
**Stato verifiche**: sintassi Python non eseguita dall'audit (divieto modificare, ma compilazione leggibile). File `decision_log.jsonl` presente in sandbox con storico 14-16/10/2026 (tutti i ticket `null`, quasi tutti HOLD).
**Dipendenze mancanti/non verificabili**: `config.json` referenziato a riga 6 (`~/Progetti/AI_Trading/config.json`) ma NON presente in sandbox (solo `config/risk_budget.json`). `yfinance` (rete) necessario per prezzo/ATR. Ollama referenziato (`OLLAMA_URL`, `MODEL = "qwen2.5:0.5b"`) ma non usato nel flusso decisionale attivo.

---

## 2. SUPERVISORE (watchdog e blocco finanziario)

**File responsabile**: `supervisor_agent.py` (298 righe)
**Funzione prevista**: controlla che gli agenti critici siano attivi (tramite `ps`), verifica limiti finanziari (drawdown max 8%, perdita giornaliera max 3%, 3 perdite consecutive), se superati KILLA l'orchestratore e scrive `ALERT.md`, aggiorna `audit_status.json` ogni 300s, riavvia agenti critici fermi.
**Ciclo**: `INTERVAL = 300` secondi.
**Input ricevuti**: `orders.json` (MT4), `account.json` (MT4), `config/risk_budget.json`, output di `ps` (processi).
**Output prodotti**: `audit_status.json` (percorso originale `~/Progetti/AI_Trading/audit_status.json`), `ALERT.md` (`docs/ALERT.md`), `restart_log.json`.
**Comunica con**: nessun componente diretto; legge processi e file di stato. Non comunica con orchestrator se non uccidendo la tmux session `ai_workforce`.
**Componenti monitorati (SCRIPTS, 15 voci)**: ai_workforce (orchestrator), trigger_engine, supervisor, news_agent, social_agent, cycle_agent, volume_agent, experience_agent, kronos_agent, nzt_agent, market_anomaly, signal_observer, strategy_validator, reflection_agent, technical_agent.
**Critici (CRITICAL)**: ai_workforce, trigger_engine, news_agent, social_agent, cycle_agent.
**Nota**: `scouting_agent` (lanciato da `start_all.sh`) NON è nel dizionario SCRIPTS del supervisor → non monitorato.
**Percorso venv**: `PY = /home/carlo/AI_Trading_Agents/venv/bin/python3` (riga 31). Se venv assente/rotto, gli agenti non partono e il supervisor non li può riavviare.
**BUG noto documentato (P001, ORGANIGRAMMA)**: il supervisor controlla solo nome sessione tmux / processo figlio, non sempre il processo figlio reale.
**Stato verifiche**: `docs/STATO_SISTEMA.md` segnala "supervisor venv rotto (percorso venv non corretto o mancante)" come problema noto.

---

## 3. BRIDGE / EA MT4 (esecuzione ordini sul mercato)

**File responsabili**: `AI_BRIDGE_EA.mq4` (v3.4 in sandbox, 222 righe) e `AI_BRIDGE_EA.v3.3.mq4` (v3.3, 175 righe). Docs riportano v3.5-bis in `/home/carlo/Scrivania/XM MT4/MQL4/Experts/AI_BRIDGE_EA.mq4` (fuori sandbox, non verificabile).
**Funzione prevista**: gira su MT4 (Wine), esegue ordini OP_BUY/OP_SELL con SL/TP, legge comando da `AI_BRIDGE_CMD.txt`, scrive esito in `AI_BRIDGE_RES.txt`, scrive telemetria conto (`account.json`, ogni 5s via `OnTimer`), dovrebbe scrivere `orders.json`.
**Ciclo**: `OnTick` ad ogni tick; `OnTimer` ogni 5 secondi.
**Input ricevuti**: `AI_BRIDGE_CMD.txt` (da orchestrator), prezzo Bid/Ask da MT4.
**Output prodotti**: `AI_BRIDGE_RES.txt` (OK: ticket / ERR: errore), `account.json` (ogni 5s), `volume_data.json` (ogni 5s), `ea_params.json` (MaxOrders), `orders.json` (VEDI nota sotto).
**Comunica con**: orchestrator (file comando/risposta), MT4 (ordini reali).
**Stato verifiche**: compila 0 errori/0 warning (per docs HANDOFF). `UpdateOrdersFile()` è VOLUTAMENTE VUOTA (riga 201-204: "Intentionally left empty as per instructions: do not touch orders.json") → l'EA NON mantiene `orders.json`. Chi lo mantenga in produzione è NON VERIFICABILE dal codice sandbox.
**Filtro orario EA**: `Start_Trade_Hour=8`, `Stop_Trade_Hour=22` (ora server MT4, fuso non specificato, possibile non-UTC).
**Limite posizione**: `Limit_One_Position=true` → max 1 posizione aperta contemporaneamente.
**Formato comando atteso dall'EA**: `buy|sell lots sl_pips tp_pips` (parti separate da spazio, SL/TP in PIPS, riga 123-140). Documento `CONTESTO.md` sez. 3c riporta invece prezzi assoluti (`sl_price`, `tp_price`) → discrepanza documentazione vs codice (NON VERIFICABILE quale sia la versione in produzione).

---

## 4. TRIGGER ENGINE (gate di mercato)

**File responsabile**: `trigger_engine.py` (190 righe)
**Funzione prevista**: valida condizioni di mercato (volume spike 1.5x su media ultimi 5, candela forte corpo > 50% ATR, trend EMA21 allineato), scrive `triggers.json` con `trade_allowed` e direzione.
**Ciclo**: `time.sleep(15)` (15 secondi, per "Regola del Surfista", docs LESSONS.md).
**Input ricevuti**: `technical_context.txt` (close, ema21, atr), `volume_data.json` (MT4, volume reale), `volume_history.json` (sandbox, storico ultimi 5 volumi), yfinance (rete, open candela e ATR fallback).
**Output prodotti**: `sandbox/triggers.json` (`timestamp`, `market_open`, `trade_allowed`, `reason`).
**Comunica con**: orchestrator (dovrebbe, VEDI rottura FASE2).
**Guardia di sicurezza**: rifiuta se `BASE` punta a `/home/carlo/Progetti/AI_Trading` (originale) o fuori sandbox. Accetta solo percorso sandbox.
**Stato verifiche**: logica presente, non eseguita dall'audit.
**Dipendenze**: `yfinance` per ATR fallback e open prezzo (rete).

---

## 5. GESTIONE DINAMICA DI VOLUME, SL, TP

**File responsabile**: `risk_manager.py` (140 righe)
**Funzione prevista**: calcola `lots` in base a ATR, equity, rischio percentuale; verifica drawdown, margine libero, perdita giornaliera, limite 2 ordini per lato. Ritorna `{lots, halt, reason}`.
**Input ricevuti**: `atr_value` (da orchestrator), `action` (buy/sell), `config/risk_budget.json` (max_lots=0.01, max_risk_pct=2.0, max_drawdown_pct=8.0, daily_loss_limit_pct=3.0, atr_multiplier=2.0, initial_balance=100000), `account.json` (MT4), `orders.json` (MT4).
**Output prodotti**: decisione di rischio (lots, halt).
**Comunica con**: orchestrator (chiamata diretta `risk_manager.get_risk_decision` riga 873).
**Config**: `config/risk_budget.json` presente in sandbox.
**SL/TP dinamici (post-apertura O8)**: in `orchestrator.py` (`check_break_even`, `check_trailing_stop`, `send_close_command`, `write_sl_command`). SL spostato a entry ±2 pip dopo 20 pip profitto; trailing stop 1.5x ATR; chiusure venerdì C1 (15:00 UTC profitto>0) e C2 (20:00 UTC chiusura se PNL > -5 EUR).
**Comandi SL**: scritti in `sl_commands.json` (MT4), letti dall'EA (documentato, ma `UpdateOrdersFile` vuoto e gestione sl_commands nell'EA non visibile nel .mq4 sandbox).

---

## 6. AGENTI DI SEGNALE E CONTESTO

| Agente | File | Scrive | Frequenza | Peso in orchestrator (codice) |
|--------|------|--------|-----------|-------------------------------|
| news_agent | `news_agent.py` (107 righe) | `news_context.txt` | 600s (10 min) | 0.10 |
| social_agent | `social_agent.py` (117 righe) | `social_context.txt` | 600s (10 min) | 0.15 |
| cycle_agent | `cycle_agent.py` (25 righe) | `cycles_context.txt` | 86400s (24h) | 0.15 |
| volume_agent | `volume_agent.py` (112 righe) | `volume_context.txt` | 60s (1 min) | 0.30 |
| experience_agent | `experience_agent.py` (15 righe) | (nessuno, solo logger) | 3600s (1h, fa nulla) | 0.30 (legge `trading_memory.md`) |
| technical_agent | `technical_agent.py` (214 righe) | `technical_context.txt` | 900s (15 min) | PESO 0 (solo log) |

**Altri agenti (non usati per la decisione di trading)**:
- `kronos_agent.py`: scrive `/tmp/kronos_score.txt` da `data/orders.json` (sandbox), 60s. Dormiente per la decisione.
- `nzt_agent.py`: scrive `/tmp/nzt_score.txt` da Frankfurt range su `data/orders.json` (sandbox), 60s. Dormiente.
- `market_anomaly_agent.py`: scrive `report_anomalie.txt` (percorso originale), 3600s. Dormiente.
- `signal_observer_agent.py`: legge `signals/signals.json`, scrive `verified_signals.json` e `report.json` (percorso originale), 3600s. Dormiente.
- `strategy_validator.py`: chiama `strategy_tester_agent.py` (INESISTENTE in sandbox), 3600s. Dormiente, dipendenza mancante.
- `reflection_agent.py`: legge `decision_log.jsonl` e `orders.json`, scrive `trading_memory.md` (lezioni deterministiche, no LLM), 1800s (30 min). Usa Ollama URL configurato ma non chiamato (`ask_reflection` deterministico).
- `scouting_agent.py`: cerca GitHub/HF/arXiv, scrive `docs/NOVITA_ESTERNE.md`. In cron 6:00 per docs. Non parte del flusso trading.

**Peso documentato (CONTESTO.md sez 3b)** vs **peso nel codice (orchestrator.py righe 392-398)**:
- Documentato: news 0.20, social 0.20, cycle 0.15, volume 0.25, experience 0.20.
- Codice: news 0.10, social 0.15, cycle 0.15, volume 0.30, experience 0.30.
→ **DISCREPANZA** tra contratto documentato e codice effettivo.

---

## 7. COMPONENTI DI COMUNICAZIONE, STATO E MEMORIA

| File | Scritto da | Letto da | Percorso nel codice sandbox |
|------|-----------|----------|------------------------------|
| `AI_BRIDGE_CMD.txt` | orchestrator | EA MT4 | `~/Scrivania/XM MT4/MQL4/Files/AI_BRIDGE_CMD.txt` |
| `AI_BRIDGE_RES.txt` | EA MT4 | orchestrator | `~/Scrivania/XM MT4/MQL4/Files/AI_BRIDGE_RES.txt` |
| `orders.json` | (non chiaro, EA non lo scrive) | orchestrator, risk_manager, reflection | MT4 Files |
| `account.json` | EA MT4 (ogni 5s) | orchestrator, risk_manager, supervisor | MT4 Files |
| `volume_data.json` | EA MT4 (ogni 5s) | trigger_engine, volume_agent | MT4 Files |
| `sl_commands.json` | orchestrator | EA MT4 (documentato) | MT4 Files |
| `open_time.json` | orchestrator | orchestrator | MT4 Files |
| `ea_params.json` | EA MT4 | orchestrator (get_max_orders) | MT4 Files |
| `triggers.json` | trigger_engine | orchestrator | sandbox: `triggers.json` / orchestrator legge `/home/carlo/Progetti/AI_Trading/triggers.json` |
| `technical_context.txt` | technical_agent | orchestrator, trigger_engine | `/home/carlo/Progetti/AI_Trading/technical_context.txt` |
| `news_context.txt` | news_agent | orchestrator | sandbox: `~/AI_Trading/news_context.txt` / orchestrator legge `/home/carlo/Progetti/AI_Trading/news_context.txt` |
| `social_context.txt` | social_agent | orchestrator | `~/Progetti/AI_Trading/social_context.txt` |
| `cycles_context.txt` | cycle_agent | orchestrator | sandbox: `~/AI_Trading/cycles_context.txt` / orchestrator legge `/home/carlo/Progetti/AI_Trading/cycles_context.txt` |
| `volume_context.txt` | volume_agent | orchestrator | `~/Progetti/AI_Trading/volume_context.txt` |
| `trading_memory.md` | reflection_agent | orchestrator | sandbox: `~/AI_Trading/trading_memory.md` / orchestrator legge `/home/carlo/Progetti/AI_Trading/trading_memory.md` |
| `decision_log.jsonl` | orchestrator | reflection_agent | orchestrator scrive `/home/carlo/Progetti/AI_Trading/decision_log.jsonl` / reflection legge `~/AI_Trading/decision_log.jsonl` |
| `event_risk.json` | event_risk.py | orchestrator | `/home/carlo/Progetti/AI_Trading/event_risk.json` |
| `audit_status.json` | supervisor | (nessun lettore attivo) | `~/Progetti/AI_Trading/audit_status.json` |
| `config/risk_budget.json` | (manuale) | risk_manager, supervisor | `/home/carlo/Progetti/AI_Trading/config/risk_budget.json` |
| `config.json` | ? | orchestrator | `~/Progetti/AI_Trading/config.json` (NON presente in sandbox) |

---

## 8. AVVIO, ARRESTO E SUPERVISIONE DEI PROCESSI

**File avvio**: `start_all.sh` (26 righe) — lancia 16 sessioni tmux (trigger_engine, ai_workforce/orchestrator, supervisor, news, social, cycle, volume, experience, kronos, nzt, market_anomaly, signal_observer, strategy_validator, reflection, technical, scouting). Ogni sessione redirige log in `/home/carlo/<nome>.log`.
**Intervallo sonno tra avvii**: `sleep 20` iniziale.
**Controllo remoto**: `controllo_remoto/server.py` (servizio systemd user `controllo-remoto`, funzione da definire, P050), `ferma.sh`, `riavvia.sh`, `stato.sh`.
**Lock orchestrator**: `/tmp/orchestrator.lock` (PID). Se lock attivo con processo vivo, orchestrator esce.
**Supervisor**: riavvia agenti critici fermi, uccide orchestrator se limiti finanziari superati.
**NON ci sono script di arresto ordinato dedicati per ogni agente** (tranne controllo remoto generico).
**Dipendenza venv**: tutti gli agenti usano `/home/carlo/AI_Trading_Agents/venv/bin/python3`.

---

## 9. FILE DI CONFIGURAZIONE PRESENTI IN SANDBOX

- `config/risk_budget.json`: limiti rischio (max_lots 0.01, drawdown 8%, daily loss 3%).
- `kilo.json`: configurazione permessi Kilo (edit allow, bash allow, rm/git push ask).
- `runtime.txt`: `python-3.11.9`.
- `requirements.txt`: flask, yfinance, gunicorn.
- `config.json`: RIFERITO da orchestrator (riga 6) ma NON presente in sandbox.
- `config/config.json`: NON presente.

---

## 10. LOG E REGISTRI PRESENTI IN SANDBOX

- `decision_log.jsonl`: storico decisioni orchestrator (14-16/10/2026, tutti ticket null).
- `social_scout.log`: log agente scouting social.
- `docs/ALERT.md`: non presente in sandbox (verrebbe creato dal supervisor in caso di blocco).
- `restart_log.json`: non presente in sandbox.
- `audit_status.json`: non presente in sandbox.
- Log tmux: attesi in `/home/carlo/*.log` (fuori sandbox, non verificabili).
- `backtest_sim/report_EURUSD_2024-01-01_2024-01-02.csv`: report backtest storico.

---

## 11. DATI STORICI

- `data/clean_eurusd_m15.csv`: dati M15 da 2026-11-02 (UTC).
- `data/clean_eurusd_m1.csv`: dati M1 da 2026-11-02.
- `data/clean_eurusd_h1.csv`: dati H1 da 2026-11-01.
- `data/clean_eurusd_h1_ott2026.csv`, `data/clean_eurusd_h1_3mesi.csv`: varianti H1.
- `data/h1/Forex/`, `data/m1/Forex/`: sottocartelle (contenuto non ispezionato in dettaglio).
- `data/ff_calendar.csv`: calendario macro storico dal 2007 (dati vecchi, non usati dal sistema live).
- `data/_logs/duka.log`, `data/_meta/instruments.json`, `data/_meta/store.json`: metadati.

---

## 12. BACKTEST E REPLAY (strumenti di test, non produzione)

- `backtest_finale.py`: backtest H1 su `data/clean_eurusd_m1.csv` (resample a H1), segnali momentum, SL/trailing/time-stop.
- `test_manuale.py`: backtest M15 su `data/clean_eurusd_m15.csv`, momentum, SL/trailing/BE/time-stop.
- `backtest_sim/sim_runner.py`: esegue `orchestrator.py` come subprocesso su dati simulati, spostando/ripristinando i file reali della cartella MT4 Files (interagisce con percorsi reali).
- `backtest_sim/sim_bridge.py`, `sim_loader.py`: bridge e caricatore dati per simulazione.
- `replay/replay_driver.py`: replay storico isolato con `VirtualClock` (orologio virtuale), `PathJail` (reindirizza path a sandbox), `ReplayBridge` (bridge simulato con spread/commissione/swap), `replay_supervisor.py` (supervisor reale sotto jail), `replay_clock.py`, `replay_feed.py`, `replay_jail.py`. Non usa rete (yfinance finto). Riimplementa la logica gate dell'orchestrator in modo indipendente (NON importa `orchestrator.py`).

---

## 13. COMPONENTI PREVISTI MA ASSENTI / INCOMPLETI / NON COLLEGATI

1. `strategy_tester_agent.py` — richiamato da `strategy_validator.py` (riga 21) ma **INESISTENTE** in sandbox → strategy_validator non può funzionare.
2. `config.json` — referenziato da `orchestrator.py` riga 6 ma **ASSENTE** in sandbox (solo `config/risk_budget.json`).
3. `orders.json` mantentore — l'EA `UpdateOrdersFile()` è vuoto; non risulta alcun altro processo che lo scriva in produzione → stato posizioni non verificabile.
4. `tools/stato_sistema.py` — documentato come generatore di `docs/STATO_SISTEMA.md` ma ora in `docs/archive/2026-10/` (DEPRECATED) → `STATO_SISTEMA.md` non si aggiorna più (P023).
5. `docs/KNOWN_ISSUES.md`, `docs/TESTING.md`, `docs/ARCHITECTURE.md`, `docs/AI_HANDOVER.md` — **VUOTI** (0 righe).
6. `web_app.py` — dashboard Flask (22748 byte per docs, in root sandbox), servizio systemd `web-app` porta 5000. Funzionalità ridotte per docs/STATO_SISTEMA.
7. Agenti esterni in MT4 Navigator (AccountWriter, Aurus_*, youtube_agent) — menzionati in P011, non chiariti se in uso.
8. `Kronos/` cartella — **VUOTA** in sandbox (docs dicono repo esterno 26 MB per kronos_agent, fuori sandbox).
9. `backup/` cartella — **VUOTA** in sandbox (nessun backup presente, contrariamente a D3 che richiede backup prima/dopo modifiche).
10. `.gitignore` esclude `*.json` (P009) → potrebbe escludere config utili.

---

## 14. SOMMARIO DIPENDENZE TRA MODULI

- `orchestrator.py` → importa `risk_manager.py`; legge file contesto (tecnica, news, social, ciclo, volume, memoria); legge `triggers.json` (percorso originale, NON quello scritto da trigger_engine in sandbox); legge `event_risk.json`; comunica con EA (file comando/risposta MT4).
- `trigger_engine.py` → legge `technical_context.txt` (percorso sandbox), `volume_data.json` (MT4), yfinance (rete); scrive `sandbox/triggers.json`.
- `risk_manager.py` → legge `config/risk_budget.json`, `account.json`, `orders.json` (MT4).
- `supervisor_agent.py` → legge processi, `orders.json`, `account.json`, `config/risk_budget.json`; scrive `audit_status.json`, `ALERT.md`; gestisce tmux sessioni.
- Agenti contesto → scrivono i rispettivi file `.txt` letti da orchestrator.
- `reflection_agent.py` → legge `decision_log.jsonl` e `orders.json`; scrive `trading_memory.md`.
- `replay/*` → usa `trigger_engine.py` reale, `supervisor_agent.py` reale, `sim_bridge.py`, orologio virtuale (test isolato).

---

**Fine Fase 1.** Tutti i percorsi citati sono verificabili nel codice sorgente della sandbox. I percorsi che puntano fuori dalla sandbox (`/home/carlo/Progetti/AI_Trading`, `/home/carlo/AI_Trading`, `/home/carlo/Scrivania/...`) sono riportati così come scritti nel codice, senza accedere ai relativi file.
