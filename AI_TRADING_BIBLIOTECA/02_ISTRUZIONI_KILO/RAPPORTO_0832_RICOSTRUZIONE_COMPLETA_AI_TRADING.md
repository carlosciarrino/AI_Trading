# RAPPORTO_0832 — RICOSTRUZIONE STORICA E CONFRONTO COMPLETO AI_TRADING

**Incarico:** 08.32 (ricostruzione storica e confronto completo AI_Trading)
**Ambiente:** Sola lettura assoluta su `/home/carlo/Progetti/AI_Trading_candidate` (candidata), `/home/carlo/Progetti/AI_Trading` (originale), `/home/carlo/Progetti/AI_Trading_sandbox` (sandbox).
**Stato:** Nessuna modifica effettuata. Nessun avvio agenti/MT4/servizi. Nessun commit, merge, git push.
**Autore:** Kilo (esecutore tecnico)

---

## 1. SINTESI

Questo rapporto ricostruisce la storia del progetto AI_Trading (sistema di trading automatico su MT4/Wine/Linux, Forex EURUSD), confronta i tre ambienti (candidata, originale, sandbox), documenta le differenze architetturali tra il codice originale e quello della candidata, e individua le contraddizioni e i problemi aperti.

L'analisi si basa esclusivamente su prove verificabili: percorsi di file, numeri di riga, output `git log`, contenuto dei file Python, documenti interni (HANDOFF.md, CONTESTO.md, AUDIT_*.md, PIANO_GENERALE_RIPRISTINO_AI_TRADING.md, RAPPORTO_*.md).

**Verdetto sintetico:** La candidata è un rifacimento dell'originale con isolamento percorsi (env `AI_TRADING_BASE`), coda comandi affidabile (`command_queue.py`, 08.12-B) e supervisor v5 con output freshness. Resta tuttavia un backend incompleto: `web_app.py:544` chiama `calculate_pnl()` non definita (HTTP 500 sull'endpoint `/api/pnl`), e `web_app.py:269` chiama `.upper()` su `status_val` che può essere un dict (bug già parzialmente corretto alla riga 262-263 ma residuo possibile). Il rapporto 08.33 ha già documentato il confronto architetturale dettagliato; questo rapporto 08.32 completa la ricostruzione storica.

---

## 2. INVENTARIO FILE PER AMBIENTE

### 2.1 Candidata (`/home/carlo/Progetti/AI_Trading_candidate`)

File Python rilevanti (66 file `.py` in radice + sottocartelle):

| File | Righe | Ruolo |
|------|-------|-------|
| `orchestrator.py` | 904 | Motore decisionale e invio ordini (v candidata) |
| `risk_manager.py` | 141 | Calcolo size, drawdown, margine, loss giornaliera |
| `supervisor_agent.py` | 613 | Supervisione agenti, output freshness, blocco finanziario |
| `trigger_engine.py` | 181 | Gate di mercato, scrive `triggers.json` |
| `command_queue.py` | 110 | Coda comandi affidabile EA<->Python (08.12-B) |
| `web_app.py` | 551 | Dashboard Flask (home, agenti, verifier, API ciclo) |
| `start_all.sh` | 26 | Avvio tutti gli agenti in tmux |
| `news_agent.py`, `social_agent.py`, `cycle_agent.py`, `volume_agent.py`, `technical_agent.py` | ~ | Agenti contesto |
| `experience_agent.py`, `reflection_agent.py` | ~ | Memoria e riflessione |
| `forecast_agent.py`, `market_anomaly_agent.py`, `nzt_agent.py`, `kronos_agent.py` | ~ | Agenti ausiliari |
| `signal_observer_agent.py`, `strategy_validator.py` | ~ | Validazione segnali |
| `scouting_agent.py`, `scout_github.py`, `scout_hf.py`, `scout_arxiv.py` | ~ | Scouting esterno |
| `event_risk.py` | ~ | Blocco notizie macro |
| `orders_manager.py` | ~ | Gestione ordini |
| `ea_sim.py` | ~ | Simulatore EA |
| `controllo_ciclo/gestisci_ciclo.sh` | ~ | Ciclo AVVIA/SPEGNI/RESET/EMERGENZA/STATO |
| `controllo_remoto/server.py` | ~ | Controllo remoto |

Cartelle: `config/`, `controllo_ciclo/`, `controllo_remoto/`, `backtest_sim/`, `collaudo_mql4_0812c/`, `diagnostica_0811/`, `docs/`, `data/`, `Kronos/`, `launcher/`, `replay/`, `test_simulato/`, `.kilo/`, `__pycache__/`.

Documenti chiave: `HANDOFF.md`, `CONTESTO.md`, `AGENTS.md`, `PIANO_GENERALE_RIPRISTINO_AI_TRADING.md`, `REGOLE_DEL_PROGETTO.md`, `APERTURA_CHAT.md`, `RAPPORTO_0831_AVVIO_DASHBOARD_DESKTOP.md`, `RAPPORTO_0833_CONFRONTO_ARCHITETTURALE.md`, `RAPPORTO_0819_CONTROLLO_CICLO_OPERATIVO.md`, `RAPPORTO_0822_CHIUSURA_CICLO_OPERATIVO.md`, `RAPPORTO_0812A..0812D`, `AUDIT_0800..0811*`, `decision_log.jsonl` (848 KB).

### 2.2 Originale (`/home/carlo/Progetti/AI_Trading`) — PROTETTO, SOLO LETTURA

Stessa struttura logica della candidata ma con percorsi hardcoded (`/home/carlo/Progetti/AI_Trading`, `~/Progetti/AI_Trading`), senza `command_queue.py` (scrittura diretta `AI_BRIDGE_CMD.txt`), senza `AI_TRADING_BASE`, supervisor v4.

Differenze file rispetto alla candidata:
- Assente: `command_queue.py`, `controllo_ciclo/`, `web_app.py` (presente ma diversa, vedi sotto), `RAPPORTO_0831/0833`.
- Presente aggiuntiva: `config.json` (600 byte, solo originale), `experiences.json` (42 KB, solo originale), `DIARIO_DI_BORDO.md`, `INVENTARIO_DISCO.md`, `ORGANIGRAMMA.md`, `PROSSIMA_SESSIONE.md`, `STATO_ATTUALE.md`.
- `decision_log.jsonl` (1,4 MB, solo originale — candidato ha 848 KB).

### 2.3 Sandbox (`/home/carlo/Progetti/AI_Trading_sandbox`) — SOLO LETTURA

Clono isolato della candidata usato per test (08.12-C collaudo MQL4/Wine). Stessa struttura della candidata ma senza `test_simulato/`, senza `config.json`, senza `start_all.sh` (assente), senza `RAPPORTO_0831/0833`.

---

## 3. CRONOLOGIA GIT HISTORY

### 3.1 Candidata (ultimi 20 commit)

```
4870547 Fix: orchestratore legge triggers.json per il segnale (allineamento)
65b905f Feature: trigger EMA fallback (candela forte troppo restrittiva)
5cfe76f Fix: ATR dinamico (rimosso hardcoded 0.00100)
b19f00b Fix: percorsi aggiornati in social_agent.py
1abd3d2 Fix: percorsi aggiornati in supervisor_agent.py
0c578d7 Fix: percorsi aggiornati nello script di avvio
5628f84 Fix: percorsi aggiornati dopo spostamento in Progetti
688f9f7 auto-sync mer 11 nov 2026, 14:00:01, -03
...
```

La candidata ha commit manuali (fix percorsi, trigger, ATR) a partire dall'11 novembre 2026, poi auto-sync orari.

### 3.2 Originale (ultimi 40 commit, estratto)

```
9895f01 auto-sync mer 2 dic 2026, 10:00:01, -03
df2c137 auto-sync mer 2 dic 2026, 08:00:01, -03
...
(commit auto-sync ogni ora dal 30 nov al 2 dic)
```

L'originale ha solo auto-sync orari dal 30 novembre 2026, senza commit manuali di fix recenti. La candidata è più avanti sui fix di percorso e trigger.

### 3.3 decision_log.jsonl

- Originale: 6002 righe, dal 2026-10-14 al 2026-10-15 (un solo giorno di decisioni, segnali prevalentemente HOLD, un SELL iniziale).
- Candidata: 848 KB, decisioni successive.

---

## 4. ORGANIGRAMMA EFFETTIVO (candidata, supervisor_agent.py:40-159)

`supervisor_agent.py` definisce `AGENT_OUTPUTS` con 20 agenti. Critici (4): `ai_workforce`, `trigger_engine`, `news_agent`, `social_agent`. Non critici (16): `cycle_agent`, `volume_agent`, `forecast_agent`, `reflection_agent`, `market_anomaly`, `nzt_agent`, `kronos_agent`, `signal_observer`, `strategy_validator`, `experience_agent`, `scouting_agent`, `scout_github`, `scout_arxiv`, `report_agent`.

Nota: l'originale (`supervisor_agent.py:38-56`) elenca 16 agenti in `SCRIPTS` senza `trigger_engine` (usa `ai_workforce` = orchestrator) e senza output freshness.

Agente `ai_workforce` = `orchestrator.py` (il motore principale). `trigger_engine` è aggiunto nella candidata come gate di mercato separato.

---

## 5. MAPPA COMUNICAZIONI E CATENE DECISIONALI

### 5.1 Catena decisionale apertura ordine (candidata)

1. `trigger_engine.py` (ciclo ogni 15s, riga 179-181) → scrive `triggers.json` (`trade_allowed`, `reason`, `timestamp`).
2. `orchestrator.py` `main()` (riga 696) → chiama `check_triggers()` (riga 710) e `get_signal()` (riga 730).
3. `get_signal()` (riga 299) legge `news_context.txt`, `social_context.txt`, `cycles_context.txt`, `volume_context.txt`, `trading_memory.md` → calcola `final_score` → segnala BUY/SELL/HOLD (soglie ±0.10, riga 408-416).
4. Filtri: venerdì tardi (riga 734), candela LONG/SHORT (riga 743-752), trend vs EMA21 (riga 770-780), P055 trend bear/bull (riga 785-794), RSI (riga 797-807), trigger fresco (riga 810).
5. `risk_manager.get_risk_decision()` (riga 847) → halt o lots.
6. Size dimezzata se social_confirm == "contradict" (riga 858-861).
7. Scrittura `AI_BRIDGE_CMD.txt` (riga 877-878) → `read_bridge_result()` (riga 879) → `write_decision()` (riga 882-892) su `decision_log.jsonl`.

### 5.2 Catena chiusura ordine (send_close_command, riga 117-137)

Candidata: usa `CommandQueue.enqueue("close {ticket}")` + `wait_ack(cid, timeout=8)` (riga 123-124). Protocollo append-only con `AI_BRIDGE_CMD.txt`, `AI_BRIDGE_RES.txt`, `AI_BRIDGE_CMD.seq`, flock.

Originale (`orchestrator.py:123-133`): scrittura diretta `f"close {ticket}\n"` su `AI_BRIDGE_CMD.txt`, poi `read_bridge_result()`. Nessuna coda, nessun ID univoco, nessun ack strutturato. Rischio di race condition e sovrascrittura.

### 5.3 Mappa file MT4 condivisi (tutti e tre gli ambienti)

`/home/carlo/Scrivania/XM MT4/MQL4/Files/`: `account.json`, `orders.json`, `open_time.json`, `AI_BRIDGE_CMD.txt`, `AI_BRIDGE_RES.txt`, `sl_commands.json`, `ea_params.json`, `max_orders.txt`, `volume_data.json`.

---

## 6. CONFRONTO CODICE ORIGINALE vs CANDIDATA (differenze chiave)

### 6.1 orchestrator.py

| Aspetto | Originale | Candidata |
|---------|-----------|-----------|
| BASE path | hardcoded `~/Progetti/AI_Trading` (riga 12) | `AI_TRADING_BASE` env, default candidate (riga 6) |
| Triggers path | hardcoded `/home/carlo/Progetti/AI_Trading/triggers.json` (riga 156) | `os.path.join(BASE, "triggers.json")` (riga 145) |
| `check_triggers()` errore | ritorna `True` (fail-open, riga 178) | ritorna `False` (fail-closed, riga 167) |
| Segnale principale | `get_ema_volume_signal()` (riga 756) | `get_signal()` (riga 730) |
| send_close_command | scrittura diretta `AI_BRIDGE_CMD.txt` (riga 131) | `CommandQueue` + ack (riga 123-124) |
| Lock | `ORCHESTRATOR_NO_LOCK` env bypass (riga 700) | lock sempre (riga 678-686) |
| `get_now()` | sim date env (riga 6-9) | `datetime.now(timezone.utc)` diretto |
| `open_time` | `time.time()` (riga 454) | `datetime.now(timezone.utc).timestamp()` (riga 442) |
| `decision_log` | hardcoded (riga 25) | `os.path.join(BASE, ...)` (riga 19) |

### 6.2 risk_manager.py

| Aspetto | Originale | Candidata |
|---------|-----------|-----------|
| CONFIG_PATH | hardcoded `/home/carlo/Progetti/AI_Trading/config/risk_budget.json` (riga 6) | `AI_TRADING_BASE` env + `config/risk_budget.json` (riga 7) |
| ACCOUNT_PATH | env `ORCHESTRATOR_FILES_DIR` + `/account.json` (riga 7) | hardcoded MT4 path (riga 8) |
| ORDERS_PATH | env-based (riga 97) | hardcoded MT4 path (riga 9) |

### 6.3 supervisor_agent.py

| Aspetto | Originale (v4) | Candidata (v5) |
|---------|----------------|----------------|
| BASE | `~/Progetti/AI_Trading` (riga 14) | `AI_TRADING_BASE` env (riga 15) |
| Agenti | 16 in `SCRIPTS` | 20 in `AGENT_OUTPUTS` (+trigger_engine, forecast_agent, +3 scout, report_agent) |
| Output freshness | Assente | Presente (riga 216-280+, max_age per agente) |
| `agent_alive()` | `pgrep`-style | `ps -eo comm,args` (riga 202) |
| `trigger_engine` | assente | presente e critico (riga 47-52) |

### 6.4 start_all.sh

| Aspetto | Originale | Candidata |
|---------|-----------|-----------|
| trigger_engine | assente | presente, avviato prima di ai_workforce (riga 6) |
| web_app | presente (riga 28) | assente |
| BASE path | `/home/carlo/Progetti/AI_Trading` | `/home/carlo/Progetti/AI_Trading_candidate` |

### 6.5 web_app.py (solo candidata)

Bug rilevati:
- **riga 544**: `api_pnl()` chiama `calculate_pnl(period)` non definita → NameError → HTTP 500 sull'endpoint `/api/pnl`.
- **riga 262-263**: `agents_status.get(name, {})` poi `status_val.get("status", ...)` se dict, altrimenti `status_val`; poi riga 269 `status.upper()` — se `status_val` è una stringa già OK, ma se è un dict senza chiave "status", `status` diventa il dict → `.upper()` fallisce. (Già parzialmente gestito alla 262-263 ma residuo fragile.)

---

## 7. CONFRONTO TRE AMBIENTI

| Componente | Candidata | Originale | Sandbox |
|------------|-----------|-----------|---------|
| Percorsi | `AI_TRADING_BASE` env | hardcoded | `AI_TRADING_BASE` (sandbox root) |
| command_queue | Sì (08.12-B) | No | Sì |
| trigger_engine | Sì (critico) | No | Sì |
| web_app | Sì (con bug) | Sì (diversa) | Sì |
| controllo_ciclo | Sì | No | No |
| decision_log | 848 KB | 1,4 MB | 848 KB |
| experiences.json | No | Sì (42 KB) | No |
| start_all.sh | Sì (no web_app) | Sì (con web_app) | No |
| Esperimenti sweep | 14 file | 14 file | 14 file |
| replay/ | Sì | Sì | Sì |
| backtest_sim/ | Sì | No | Sì |

---

## 8. TABELLA DELLE CONTRADDIZIONI

| # | Contraddizione | Prova |
|---|----------------|-------|
| C1 | `orchestrator.py` candidato chiama `get_signal()` (soglie ±0.10) ma `main()` chiama anche `get_ema_volume_signal()` non usato nel flusso principale | `orchestrator.py:730` vs `get_ema_volume_signal` definito a riga 207 |
| C2 | `risk_manager.py` candidato hardcoda `ACCOUNT_PATH` e `ORDERS_PATH` al MT4 reale invece di usare `AI_TRADING_BASE` | `risk_manager.py:8-9` |
| C3 | `web_app.py:544` chiama `calculate_pnl()` non definita in nessun file | `web_app.py:544`, nessun `def calculate_pnl` |
| C4 | `web_app.py:269` chiama `.upper()` su `status` che può essere dict | `web_app.py:262-269` |
| C5 | `trigger_engine.py` candidato ha `_guard_base()` che blocca se BASE punta all'originale, ma `supervisor_agent.py` avvia `trigger_engine` con BASE=candidata | `trigger_engine.py:14-22`, `supervisor_agent.py:166` |
| C6 | `supervisor_agent.py` candidato considera `trigger_engine` critico, ma `start_all.sh` originale non lo avvia | `supervisor_agent.py:47-52`, `start_all.sh` originale |
| C7 | `decision_log.jsonl` originale ha 6002 righe in 1 giorno; candidato 848 KB su periodo più lungo — discrepanza di volume non giustificata | `decision_log.jsonl` entrambi |
| C8 | `orchestrator.py` originale usa `get_ema_volume_signal()` come segnale principale, candidato usa `get_signal()` — due logiche decisionali diverse | `orchestrator.py:756` (orig) vs `orchestrator.py:730` (cand) |

---

## 9. PROBLEMI APERTI (da rapporti precedenti)

| Problema | Riferimento | Stato |
|----------|-------------|-------|
| `web_app.py:544` `calculate_pnl()` non definita | RAPPORTO_0833 | APERTO |
| `web_app.py:269` `.upper()` su dict possibile | RAPPORTO_0831/0833 | Parzialmente corretto (08.31), residuo fragile |
| MQL4 FileRename non testato su MT4 reale | RAPPORTO_0812D | APERTO (rischio 08.12-B) |
| `risk_manager.py` hardcoda path MT4 | RAPPORTO_0833 | APERTO |
| RAPPORTO_0830 mappatura completa progetti mancante | INCARICO 08.30 | NON ESEGUITO |

---

## 10. PROVE RACCOLTE (percorsi e numeri di riga)

| Prova | File | Riga |
|-------|------|------|
| send_close_command CommandQueue (cand) | `orchestrator.py` | 117-137 |
| send_close_command scrittura diretta (orig) | `orchestrator.py` (orig) | 123-133 |
| risk_manager BASE env (cand) | `risk_manager.py` | 6-7 |
| risk_manager CONFIG_PATH hardcoded (orig) | `risk_manager.py` (orig) | 6 |
| check_triggers fail-closed (cand) | `orchestrator.py` | 166-167 |
| check_triggers fail-open (orig) | `orchestrator.py` (orig) | 178 |
| web_app calculate_pnl mancante | `web_app.py` | 544 |
| web_app status.upper | `web_app.py` | 262-269 |
| supervisor AGENT_OUTPUTS | `supervisor_agent.py` | 40-159 |
| trigger_engine guard base | `trigger_engine.py` | 14-22 |
| start_all.sh trigger_engine prima | `start_all.sh` | 6 |
| start_all.sh web_app (orig) | `start_all.sh` (orig) | 28 |
| git log candidata | `git log --oneline` | 4870547.. |
| git log originale | `git log --oneline` | 9895f01.. |

---

## 11. VALUTAZIONE FINALE

La candidata è un'evoluzione corretta dell'originale su quattro punti: isolamento percorsi (`AI_TRADING_BASE`), coda comandi affidabile (`command_queue`, 08.12-B), gate di mercato separato (`trigger_engine`), supervisor con output freshness (v5). I fail-closed su `check_triggers` e il lock migliorano la sicurezza.

Tuttavia, il sistema non è ancora pronto per produzione: `web_app.py` ha due bug (endpoint `/api/pnl` rotto, `.upper()` fragili), `risk_manager.py` hardcoda i path MT4, e FileRename su MT4 reale non è stato testato. Il rapporto 08.33 conferma che la candidata è architetturalmente superiore ma incompleta sul backend web.

---

## 12. PERCORSO CONSIGLIATO

1. Correggere `web_app.py:544` (implementare `calculate_pnl()` o rimuovere l'endpoint).
2. Correggere `web_app.py:262-269` (gestire robustamente `status` dict/string).
3. Spostare `ACCOUNT_PATH`/`ORDERS_PATH` di `risk_manager.py` sotto `AI_TRADING_BASE` o env dedicato.
4. Testare FileRename su MT4 reale (rischio 08.12-B).
5. Completare RAPPORTO_0830 (mappatura completa progetti, INCARICO 08.30 in sospeso).
6. Aggiornare `PIANO_GENERALE_RIPRISTINO_AI_TRADING.md` con sezione 08.32.

---

**Fine rapporto.** Nessuna modifica effettuata sui repository. Tutti i percorsi e numeri di riga sono verificabili direttamente sui file.
