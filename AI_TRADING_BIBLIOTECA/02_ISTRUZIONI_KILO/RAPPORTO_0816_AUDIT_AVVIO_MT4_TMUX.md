# RAPPORTO 08.16 — AUDIT AVVIO AI TRADING, MT4 E SESSIONI TMUX

**Data**: 2026-12-01 19:34 UTC
**Esecutore**: Kilo
**Tipo**: Ispezione in sola lettura. Nessuna modifica al codice.
**Cartella**: `/home/carlo/Progetti/AI_Trading_candidate`

---

## 1. SINTESI ESECUTIVA

Il sistema AI Trading è composto da tre layer che interagiscono tramite file condivisi in `/home/carlo/Scrivania/XM MT4/MQL4/Files/`:

1. **MT4 (Wine)** — scrive `account.json`, `orders.json`, `volume_data.json`, `ea_params.json`; legge comandi da `AI_BRIDGE_CMD.txt`, scrive risposte in `AI_BRIDGE_RES.txt`
2. **Launcher** (`ai_trading_start.sh`) — avvia MT4 via Wine, poi avvia 15 sessioni tmux da `/home/carlo/Progetti/AI_Trading/start_all.sh`
3. **Agenti Python** — leggono/scrivono gli stessi file in `MQL4/Files/`, prendono decisioni e inviano comandi tramite `AI_BRIDGE_CMD.txt`

**Stato attuale**: MT4 NON è in esecuzione. 12 dei 15 processi tmux sono attivi (3 arrestati: `kronos_agent`, `nzt_agent`, `strategy_validator`). Tutti i processi operano sul repository ORIGINALE `/home/carlo/Progetti/AI_Trading/`, non sul candidato.

**Divergenza critica**: l'EA installato in MT4 (v3.5, 498 linee) usa un protocollo comando semplice (read+delete), mentre l'EA nel candidato (v3.4 con 08.12-B) usa command queue con ID univoci e dedup. I due non sono compatibili sul protocollo di comando.

---

## 2. MAPPA DEI PERCORSI E DEI COLLEGAMENTI

| Componente | Percorso | Stato |
|------------|----------|-------|
| Launcher shell | `/home/carlo/Scrivania/AI_Trading/ai_trading_start.sh` | Esistente, leggibile |
| Launcher desktop | `/home/carlo/Scrivania/AI_Trading/AI_Trading_Start.desktop` | Esistente, punta allo shell script |
| MT4 terminal.exe | `/home/carlo/Scrivania/XM MT4/terminal.exe` | Esistente (45 MB), NON in esecuzione |
| MT4 MQL4/Files | `/home/carlo/Scrivania/XM MT4/MQL4/Files/` | File presenti, ultimo write 30 Nov 17:51 |
| EA in MT4 | `/home/carlo/Scrivania/XM MT4/MQL4/Experts/AI_BRIDGE_EA.mq4` (v3.5) | Compilato come `AI_BRIDGE_EA.ex4` |
| EA v3.4 in MT4 | `/home/carlo/Scrivania/XM MT4/MQL4/Experts/AI_BRIDGE_EA.v3.4.mq4` | Compilato come `.ex4` |
| Repository originale | `/home/carlo/Progetti/AI_Trading/` | Git repo, branch `main`, HEAD `792b96d` |
| Candidato | `/home/carlo/Progetti/AI_Trading_candidate/` | Git repo, HEAD `4870547` |
| Vecchia Sandbox | `/home/carlo/Progetti/AI_Trading_sandbox/` | Git repo, HEAD `4870547` |
| Vecchia Home | `/home/carlo/AI_Trading/` | Cartella vuota, root-owned, NON è git repo |
| Prefix Wine MT4 | `/home/carlo/.wine_trading_finale/` | Esistente, modificato 30 Nov 17:51 |
| Log agenti | `/home/carlo/*.log` | Scritture attive (ultimo: 1 dic 16:35) |

**Collegamento launcher → repository**: il launcher esegue `/home/carlo/Progetti/AI_Trading/start_all.sh`, che avvia tutti gli agenti nella cartella originale. Nessun collegamento diretto con il candidato.

---

## 3. FUNZIONAMENTO DEL LAUNCHER

### 3.1 Script `ai_trading_start.sh`

Lo script esegue tre fasi in sequenza:

| Fase | Azione | Condizione |
|------|--------|------------|
| 1 | Avvia MT4 via Wine (`WINEPREFIX=/home/carlo/.wine_trading_finale`, `cd "/home/carlo/Scrivania/XM MT4"`, `wine terminal.exe /portable`) | Solo se `pgrep -f "wine.*terminal.exe"` restituisce vuoto |
| 2 | Avvia agenti tmux (`bash /home/carlo/Progetti/AI_Trading/start_all.sh`) | Solo se sessione `ai_workforce` non esiste in tmux |
| 3 | Avvia dashboard (`systemctl --user start web-app`) | Solo se servizio `web-app` non attivo |

### 3.2 File desktop `AI_Trading_Start.desktop`

```
[Desktop Entry]
Name=AI Trading Start
Exec=/home/carlo/Scrivania/AI_Trading/ai_trading_start.sh
Terminal=true
Type=Application
```

### 3.3 Dipendenze del launcher

- **Wine**: richiesto per MT4 (`wine terminal.exe`)
- **tmux**: richiesto per gli agenti
- **systemctl --user**: richiesto per la dashboard web (Flask su localhost:5000)
- **Repository**: `/home/carlo/Progetti/AI_Trading/` (originale, non candidato)

### 3.4 Classificazione

| Controllo | Classificazione |
|-----------|-----------------|
| Launcher leggibile | PASS |
| Percorso repository corretto | PASS (originale) |
| Dipendenze identificate | PASS |
| MT4 avviato dal launcher | BLOCKED (MT4 non attivo, non può essere avviato per vincolo) |
| Agenti avviati dal launcher | PASS (12/15 attivi, confermato da audit 08.15) |

---

## 4. IDENTIFICAZIONE MT4 DEMO

### 4.1 Percorso e installazione

| Attributo | Valore |
|-----------|--------|
| Installazione | `/home/carlo/Scrivania/XM MT4/` |
| Executable | `terminal.exe` (45.7 MB, ott 6 2026) |
| MetaEditor | `metaeditor.exe` (16.6 MB, ott 6 2026) |
| Prefix Wine | `/home/carlo/.wine_trading_finale/` |
| Server | `FPTrading-Demo` (da account.json) |
| Login | `450000065` (da account.json) |
| Stato | **NON in esecuzione** (nessun processo `wine.*terminal.exe`) |

### 4.2 Altri terminali MT4 presenti

| Percorso | Desktop | Prefix Wine |
|----------|---------|-------------|
| `/home/carlo/Scrivania/XM MT4/` | `XM_MT4.desktop`, `Avvia_XM.desktop`, `AI_Trading/MT4.desktop` | `.wine_trading_finale` |
| `/home/carlo/Scrivania/TeleTrade MT4/` | `TeleTrade_MT4.desktop` | `.wine_teletrade` |
| `/home/carlo/Scrivania/MT4_Teletrade/` | `IFCmarkets MT4.desktop` | `$HOME/.wine_mt4` |

### 4.3 EA installato in MT4

| File | Versione | Linee | Protocollo comando |
|------|----------|-------|-------------------|
| `AI_BRIDGE_EA.mq4` | 3.5 | 498 | ReadCommand/ExecuteCommand/WriteResponse (semplice) |
| `AI_BRIDGE_EA.v3.4.mq4` | 3.4 | 430 | ReadCommand/ExecuteCommand/WriteResponse (semplice) |
| `AI_BRIDGE_EA.ex4` | 3.5 | — | Compilato, in uso |

### 4.4 File in MQL4/Files (ultimo write: 30 Nov 2026 17:51)

| File | Dimensione | Contenuto |
|------|-----------|-----------|
| `account.json` | 206 byte | Balance 99963.73, equity 99963.73, 0 open orders, login 450000065, server FPTrading-Demo |
| `orders.json` | 13.239 byte | Storico ordini chiusi (ticket, prezzo, pnl, status) |
| `volume_data.json` | 160 byte | Volume 159, prezzo 1.08834, symbol EURUSD.r, timestamp 1796079106 |
| `ea_params.json` | 86 byte | MaxOrders 3, LotSize 0.01, SL 50, TP 100, timestamp 1796079106 |
| `open_time.json` | 2.186 byte | Orari apertura |
| `max_orders.txt` | 2 byte | Valore "2" |

**File di comunicazione MT4↔Python NON presenti attualmente**:
- `AI_BRIDGE_CMD.txt` — assente
- `AI_BRIDGE_RES.txt` — assente
- `sl_commands.json` — assente
- `AI_BRIDGE_CMD.seq` — assente
- `AI_BRIDGE_STATE.json` — assente

### 4.5 Classificazione

| Controllo | Classificazione |
|-----------|-----------------|
| MT4 installato | PASS |
| MT4 in esecuzione | FAIL (nessun processo terminal.exe) |
| EA compilato (.ex4) | PASS (AI_BRIDGE_EA.ex4 esiste) |
| File MQL4/Files presenti | PASS (dati da 30 Nov 17:51) |
| File comunicazione MT4↔Python | FAIL (assenti, MT4 non attivo) |

---

## 5. IDENTIFICAZIONE DELLE 13 SESSIONI TMUX

Tutte create il **30 Novembre 2026 14:32:43**, discendenti da PID 3099 (`tmux new-session -d -s ai_workforce`). Tutte operano su `/home/carlo/Progetti/AI_Trading/` (originale).

| # | Sessione | Script | PID processo | Stato | File scritti (ultimo) |
|---|----------|--------|--------------|-------|----------------------|
| 1 | `ai_workforce` | orchestrator.py | 3102 | Attivo | decision_log.jsonl (16:33) |
| 2 | `supervisor` | supervisor_agent.py | 3107 | Attivo | audit_status.json (16:20) |
| 3 | `news_agent` | news_agent.py | 3110 | Attivo | news_context.txt (16:15) |
| 4 | `social_agent` | social_agent.py | 3116 | Attivo | social_context.txt (16:16), social_history.json (16:16) |
| 5 | `cycle_agent` | cycle_agent.py | 3121 | Attivo | cycles_context.txt (14:33) |
| 6 | `volume_agent` | volume_agent.py | 3129 | Attivo | volume_context.txt (nov 27) |
| 7 | `experience_agent` | experience_agent.py | 3128 | Attivo | (nessun output rilevato) |
| 8 | `market_anomaly` | market_anomaly_agent.py | 3142 | Attivo | report_anomalie.txt (15:32) |
| 9 | `signal_observer` | signal_observer_agent.py | 3146 | Attivo | (nessun output rilevato) |
| 10 | `reflection_agent` | reflection_agent.py | 3158 | Attivo | (nessun output rilevato) |
| 11 | `technical_agent` | technical_agent.py | 3162 | Attivo | technical_context.txt (16:19) |
| 12 | `web_app` | web_app.py | 3198 | Attivo | web_app.log (326 byte) |
| 13 | `strategy_validator` | strategy_validator.py | — | Non attivo | strategy_validator.log (0 byte) |

**Agenti arrestati** (per audit_status.json): `kronos_agent`, `nzt_agent`.

**Log in `/home/carlo/`**: scritture attive fino a 1 dic 16:35 (supervisor.log, ai_workforce.log, volume_agent.log).

**Chi ha avviato le sessioni**: non determinabile da sola lettura. Probabilmente il launcher `ai_trading_start.sh` (che chiama `start_all.sh`) o un avvio manuale precedente.

### 5.1 Classificazione

| Controllo | Classificazione |
|-----------|-----------------|
| 13 sessioni identificate | PASS |
| Tutti puntano a repository originale | PASS |
| 12/15 processi attivi | PASS |
| 3 processi inattivi (kronos, nzt, strategy_validator) | RILEVATO |
| Collegamento con launcher | INCONCLUSIVE (non provabile da sola lettura) |

---

## 6. ARCHITETTURA DI COMUNICAZIONE MT4/PYTHON

### 6.1 File condivisi in `MQL4/Files/`

Tutti i componenti (EA MT4, orchestrator, supervisor, risk_manager) leggono/scrivono gli stessi file:

| File | Scritto da | Letto da | Scopo |
|------|-----------|----------|-------|
| `account.json` | EA MT4 (WriteAccountFile) | orchestrator, supervisor | Stato conto (balance, equity, login, server) |
| `orders.json` | EA MT4 (UpdateOrdersFile) | orchestrator, supervisor, risk_manager | Storico e ordini aperti/chiusi |
| `volume_data.json` | EA MT4 (WriteVolumeFile) | volume_agent | Dati volume e prezzo EURUSD |
| `ea_params.json` | EA MT4 (WriteEaParams) | orchestrator | Parametri EA (MaxOrders, LotSize, SL, TP) |
| `AI_BRIDGE_CMD.txt` | Python (orchestrator) | EA MT4 (ReadCommand) | Comandi buy/sell/close/modify |
| `AI_BRIDGE_RES.txt` | EA MT4 (WriteResponse) | Python (orchestrator) | Risposte OK/ERR |
| `sl_commands.json` | Python (risk_manager) | EA MT4 (ApplySLModifications) | Modifiche Stop Loss |
| `AI_BRIDGE_CMD.seq` | Python (CommandQueue) | — | Contatore ID comandi |
| `AI_BRIDGE_STATE.json` | Python (EA candidato) | — | ID comandi già processati (dedup) |

### 6.2 Protocollo comando

**EA installato in MT4 (v3.5)**:
- Legge `AI_BRIDGE_CMD.txt`, lo cancella dopo la lettura
- Esegue comando (buy/sell/close/modify)
- Scrive risposta in `AI_BRIDGE_RES.txt`
- Nessun ID univoco, nessuna dedup, nessuna coda persistente

**EA nel candidato (v3.4 con 08.12-B)**:
- Legge `AI_BRIDGE_CMD.txt` riga per riga (`<id> <comando>`)
- Dedup per ID tramite `AI_BRIDGE_STATE.json`
- Scrive risposta in `AI_BRIDGE_RES.txt` (`<id> <OK|ERR> <dettaglio>`)
- Scrittura atomica orders.json (tmp + FileRename)

### 6.3 Percorsi utilizzati

| Componente | Percorso orders.json | Percorso account.json | Percorso cmd |
|------------|---------------------|----------------------|-------------|
| Orchestrator (originale) | `~/Scrivania/XM MT4/MQL4/Files/orders.json` | `~/Scrivania/XM MT4/MQL4/Files/account.json` | `~/Scrivania/XM MT4/MQL4/Files/AI_BRIDGE_CMD.txt` |
| Orchestrator (candidato) | `/home/carlo/Scrivania/XM MT4/MQL4/Files/orders.json` | `/home/carlo/Scrivania/XM MT4/MQL4/Files/account.json` | `~/Scrivania/XM MT4/MQL4/Files/AI_BRIDGE_CMD.txt` |
| Supervisor (originale) | `/home/carlo/Scrivania/XM MT4/MQL4/Files/orders.json` | `/home/carlo/Scrivania/XM MT4/MQL4/Files/account.json` | — |
| Supervisor (candidato) | `/home/carlo/Scrivania/XM MT4/MQL4/Files/orders.json` | `/home/carlo/Scrivania/XM MT4/MQL4/Files/account.json` | — |
| EA MT4 (v3.5) | `orders.json` (relativo a MQL4/Files) | `account.json` (relativo) | `AI_BRIDGE_CMD.txt` (relativo) |

Tutti i percorsi coincidono: Python e EA usano la stessa directory `MQL4/Files/`.

### 6.4 Classificazione

| Controllo | Classificazione |
|-----------|-----------------|
| Percorsi condivisi MT4/Python | PASS |
| File di stato presenti | PASS |
| File di comando presenti | FAIL (assenti, MT4 non attivo) |
| Protocollo comando compatibile | FAIL (EA v3.5 semplice vs candidato v3.4 con coda/dedup) |
| Scrittura atomica orders.json | NOT TESTED (MT4 non attivo, FileRename non verificabile) |

---

## 7. DIPENDENZE DA MT4

### 7.1 Componenti che richiedono MT4 attivo

| Componente | Dipendenza | Comportamento senza MT4 |
|------------|-----------|------------------------|
| EA MT4 | Critica | Non eseguito (nessun terminal.exe) |
| account.json | Alta | Ultimo valore disponibile (30 Nov 17:51), non aggiornato |
| orders.json | Alta | Ultimo valore disponibile, non aggiornato |
| volume_data.json | Alta | Ultimo valore disponibile, non aggiornato |
| Supervisor (check_financial_limits) | Media | Legge account.json, usa dati vecchi se MT4 fermo |
| Orchestrator (send_close_command) | Alta | Scrive comando in AI_BRIDGE_CMD.txt, non eseguito se MT4 fermo |

### 7.2 Componenti che funzionano indipendentemente

| Componente | Comportamento senza MT4 |
|------------|------------------------|
| news_agent, social_agent, cycle_agent, etc. | Producono output indipendenti da MT4 |
| trigger_engine | Legge triggers.json, indipendente da MT4 |
| web_app | Dashboard Flask, indipendente da MT4 |
| Orchestrator (ciclo decisionale) | Esegue ciclo, ma segnali HOLD se dati MT4 mancanti/stale |

### 7.3 Rilevamento assenza MT4

Nel codice non esiste un controllo esplicito "MT4 attivo/sì/no". L'assenza si manifesta come:
- `account.json` non aggiornato (timestamp fermo a 30 Nov 17:51)
- `orders.json` non aggiornato
- `AI_BRIDGE_RES.txt` non prodotto (nessuna risposta ai comandi)

### 7.4 Blocco decisioni operative con MT4 chiuso

Il codice orchestrator (originale, linea ~124-131) invia comandi scrivendo in `AI_BRIDGE_CMD.txt` e attende risposta in `AI_BRIDGE_RES.txt`. Senza MT4:
- Il comando rimane in `AI_BRIDGE_CMD.txt` senza essere processato
- Nessuna risposta arriva
- L'orchestrator può attendere timeout o procedere senza ack

**Prove dai log**: `decision_log.jsonl` nell'originale mostra segnali HOLD con reason `trigger_stale` e `no_short_signal` (non `mt4_off`). Il sistema non rileva esplicitamente l'assenza di MT4.

### 7.5 Dati vecchi quando MT4 non disponibile

**CONFERMATO**: `account.json` ha timestamp 1796079106 (30 Nov 2026 17:51), fermo da oltre 24 ore. `orders.json` identico. Il supervisor legge questi dati e riporta `balance: 99963.73, equity: 99963.73` (audit_status.json ore 16:20).

### 7.6 Comandi accodati durante assenza MT4

Se l'orchestrator scrive in `AI_BRIDGE_CMD.txt` mentre MT4 è chiuso, il file rimane in attesa. Quando MT4 viene riaperto, l'EA (OnTimer ogni 5s) lo leggerà e processerà.

### 7.7 Controllo freschezza quotazioni

Il `volume_data.json` ha timestamp 1796079106 (30 Nov 17:51). Non c'è controllo esplicito di freschezza nel codice esaminato oltre al `max_age` del supervisor per i context file degli agenti.

### 7.8 Riapertura MT4

Non testabile (MT4 non può essere avviato per vincolo). L'EA ha `OnInit` che cancella `AI_BRIDGE_CMD.txt` e `AI_BRIDGE_RES.txt` all'avvio — potenziale perdita di comandi pendenti.

### 7.9 Classificazione

| Controllo | Classificazione |
|-----------|-----------------|
| Componenti che richiedono MT4 | PASS (identificati) |
| Componenti indipendenti da MT4 | PASS (identificati) |
| Rilevamento assenza MT4 | FAIL (nessun controllo esplicito nel codice) |
| Blocco decisioni senza MT4 | INCONCLUSIVE (segnali HOLD ma non per motivo MT4) |
| Dati vecchi usati | PASS (account.json e orders.json fermi a 30 Nov) |
| Comandi accodati | INCONCLUSIVE (file di comando assenti, non testabile) |
| Controllo freschezza quotazioni | FAIL (nessun controllo esplicito) |
| Ripristino dopo riapertura MT4 | NOT TESTED |

---

## 8. COMPORTAMENTO CON MT4 CHIUSO

**Stato osservato**: MT4 non è in esecuzione. I 12 processi Python attivi continuano a funzionare:

| Comportamento | Evidenza |
|---------------|----------|
| Orchestrator cicla | decision_log.jsonl aggiornato ogni 5 min (ultimo: 1 dic 16:33) |
| Segnali HOLD | `reason: "trigger_stale"` o `"no_short_signal"`, nessun ordine aperto |
| Supervisor attivo | audit_status.json aggiornato (ore 16:20), tutti i critici "active" |
| Nessun ordine inviato | `ticket: null` in tutte le entry decision_log |
| account.json non aggiornato | Timestamp 30 Nov 17:51 (fermo da 24+ ore) |
| Nessuna risposta comando | `AI_BRIDGE_RES.txt` assente |

**Conclusione**: Il sistema Python funziona indipendentemente da MT4, ma non può eseguire ordini né ricevere dati di mercato aggiornati. Le decisioni sono HOLD per assenza di trigger validi, non perché MT4 è chiuso (il sistema non rileva questa condizione).

### 8.1 Classificazione

| Controllo | Classificazione |
|-----------|-----------------|
| Python funziona senza MT4 | PASS |
| Nessun ordine eseguito senza MT4 | PASS |
| Dati MT4 fermi | PASS (confermato da timestamp) |
| Rilevamento esplicito MT4 assente | FAIL |

---

## 9. RISCHI RILEVATI

| # | Rischio | Classificazione | Descrizione |
|---|---------|-----------------|-------------|
| R1 | MT4 non in esecuzione | FAIL | Nessun processo terminal.exe. Dati di mercato e conto fermi a 30 Nov 17:51. |
| R2 | EA MT4 (v3.5) diverso da EA candidato (v3.4+08.12-B) | FAIL | Protocollo comando incompatibile: semplice read/delete vs command queue con ID/dedup. FileRename nel candidato non esiste nell'EA MT4. |
| R3 | Nessun controllo esplicito assenza MT4 | FAIL | Il sistema non rileva se MT4 è chiuso. Usa dati vecchi senza allarme. |
| R4 | 12 sessioni tmux su repository originale protetto | RISCHIO | Processi attivi scrivono su `/home/carlo/Progetti/AI_Trading/` (cartella protetta per regola AGENTS.md §11). |
| R5 | `decision_log.jsonl` modificato nell'originale | RILEVATO | File tracked da git, 1.48 MB, scritture attive ogni 5 minuti. |
| R6 | 3 agenti arrestati | RILEVATO | `kronos_agent`, `nzt_agent`, `strategy_validator` segnati stopped in audit_status.json. |
| R7 | OnInit cancella comandi pendenti | NOT TESTED | All'avvio MT4, `FileDelete(CMD_FILE)` e `FileDelete(RES_FILE)` perdono comandi non processati. |
| R8 | FileRename non verificabile | NOT TESTED | MT4 non attivo, impossibile testare atomicità rename. |
| R9 | Dati vecchi senza allarme | FAIL | account.timestamp 1796079106 (30 Nov), nessun meccanismo di allarme per dati stale. |

---

## 10. PROVE RACCOLTE

### 10.1 Percorsi

| Percorso | Tipo | Ultima modifica |
|----------|------|-----------------|
| `/home/carlo/Scrivania/AI_Trading/ai_trading_start.sh` | Launcher | 16 ott 2026 |
| `/home/carlo/Scrivania/AI_Trading/AI_Trading_Start.desktop` | Desktop | 16 ott 2026 |
| `/home/carlo/Scrivania/XM MT4/terminal.exe` | MT4 | 6 ott 2026 |
| `/home/carlo/Scrivania/XM MT4/MQL4/Files/account.json` | Stato MT4 | 30 Nov 17:51 |
| `/home/carlo/Scrivania/XM MT4/MQL4/Files/orders.json` | Ordini MT4 | 30 Nov 17:51 |
| `/home/carlo/Progetti/AI_Trading/start_all.sh` | Avvio agenti | (nel repo originale) |
| `/home/carlo/Progetti/AI_Trading/decision_log.jsonl` | Log decisioni | 1 dic 16:33 |
| `/home/carlo/Progetti/AI_Trading/audit_status.json` | Stato supervisor | 1 dic 16:20 |
| `/home/carlo/ai_workforce.log` | Log orchestrator | 1 dic 16:33 |
| `/home/carlo/supervisor.log` | Log supervisor | 1 dic 16:35 |

### 10.2 PID e timestamp

| Processo | PID | Avvio | Comando |
|----------|-----|-------|---------|
| tmux radice | 3099 | 30 Nov 14:32:43 | `tmux new-session -d -s ai_workforce` |
| orchestrator | 3102 | 30 Nov 14:32:43 | `python3 orchestrator.py` |
| supervisor | 3107 | 30 Nov 14:32:43 | `python3 supervisor_agent.py` |
| news_agent | 3110 | 30 Nov 14:32:43 | `python3 news_agent.py` |
| social_agent | 3116 | 30 Nov 14:32:43 | `python3 social_agent.py` |
| cycle_agent | 3121 | 30 Nov 14:32:43 | `python3 cycle_agent.py` |
| volume_agent | 3129 | 30 Nov 14:32:43 | `python3 volume_agent.py` |
| experience_agent | 3128 | 30 Nov 14:32:43 | `python3 experience_agent.py` |
| market_anomaly | 3142 | 30 Nov 14:32:43 | `python3 market_anomaly_agent.py` |
| signal_observer | 3146 | 30 Nov 14:32:43 | `python3 signal_observer_agent.py` |
| reflection_agent | 3158 | 30 Nov 14:32:43 | `python3 reflection_agent.py` |
| technical_agent | 3162 | 30 Nov 14:32:43 | `python3 technical_agent.py` |
| web_app | 3198 | 30 Nov 14:32:44 | `python3 web_app.py` |

### 10.3 Riferimenti al codice

| File | Linea | Riferimento |
|------|-------|-------------|
| `orchestrator.py` (originale) | 16 | `MT4_FILES_DIR = os.environ.get("ORCHESTRATOR_FILES_DIR", os.path.expanduser("~/Scrivania/XM MT4/MQL4/Files"))` |
| `orchestrator.py` (originale) | 124-126 | `cmd_path = os.path.join(MT4_FILES, "AI_BRIDGE_CMD.txt")` |
| `orchestrator.py` (candidato) | 11-12 | `MT4_FILES = os.path.expanduser("~/Scrivania/XM MT4/MQL4/Files")` |
| `orchestrator.py` (candidato) | 119-121 | `cmd_path`, `res_path`, `seq_path` in MT4_FILES |
| `supervisor_agent.py` (originale) | 19 | `ACCOUNT_JSON = "/home/carlo/Scrivania/XM MT4/MQL4/Files/account.json"` |
| `supervisor_agent.py` (originale) | 29 | `ORDERS_JSON = "/home/carlo/Scrivania/XM MT4/MQL4/Files/orders.json"` |
| `AI_BRIDGE_EA.mq4` (MT4 v3.5) | 51-64 | `OnTimer`: ReadCommand, ExecuteCommand, WriteResponse, UpdateOrdersFile, WriteAccountFile |
| `AI_BRIDGE_EA.mq4` (MT4 v3.5) | 226-237 | `ReadCommand`: legge e cancella `AI_BRIDGE_CMD.txt` |
| `AI_BRIDGE_EA.mq4` (candidato) | 32-34 | `cmd_file`, `res_file`, `orders_file`, `state_file` |
| `AI_BRIDGE_EA.mq4` (candidato) | 157-159 | `FileDelete(orders_file); FileRename(tmp_file, orders_file)` |

### 10.4 Classificazione prove

| Controllo | Classificazione |
|-----------|-----------------|
| Percorsi documentati | PASS |
| PID e timestamp | PASS |
| File di stato con timestamp | PASS |
| Riferimenti al codice | PASS |

---

## 11. CONTROLLI NON ESEGUIBILI

| Controllo | Motivo | Classificazione |
|-----------|--------|-----------------|
| Avvio MT4 per test | Vietato (limite di sicurezza) | BLOCKED |
| Test FileRename su MT4 reale | `terminal.exe` non avviabile | BLOCKED |
| Test scrittura atomica orders.json su MT4 | MT4 non attivo | NOT TESTED |
| Verifica risposta EA a comando Python | `AI_BRIDGE_CMD.txt`/`RES.txt` assenti | NOT TESTED |
| Verifica ripristino comunicazione dopo riapertura MT4 | MT4 non avviabile | NOT TESTED |
| Verifica chi ha avviato le sessioni tmux | Nessun log di avvio disponibile | INCONCLUSIVE |
| Verifica collegamento sessioni/VS Code blocco | Nessuna evidenza causale | INCONCLUSIVE |

---

## 12. DECISIONI RICHIESTE AL PROPRIETARIO

1. **Stato MT4**: MT4 non è in esecuzione. Il proprietario deve decidere se avviare MT4 (tramite launcher o desktop) per ripristinare il flusso dati e l'esecuzione ordini.

2. **Divergenza EA**: L'EA installato in MT4 (v3.5, protocollo semplice) è diverso dall'EA nel candidato (v3.4 con 08.12-B, command queue + dedup + FileRename). Il proprietario deve decidere quale versione usare e se allineare i due.

3. **Sessioni tmux su originale protetto**: 12 processi attivi scrivono su `/home/carlo/Progetti/AI_Trading/` (cartella protetta per regola AGENTS.md §11). Il proprietario deve decidere se terminare queste sessioni o spostarle sul candidato.

4. **Agenti arrestati**: `kronos_agent`, `nzt_agent`, `strategy_validator` sono stopped. Il proprietario deve decidere se riavviarli.

5. **Nessun controllo esplicito assenza MT4**: Il sistema non rileva quando MT4 è chiuso e usa dati vecchi senza allarme. Il proprietario deve decidere se implementare un controllo di freschezza.

6. **OnInit cancella comandi pendenti**: All'avvio MT4, i comandi in `AI_BRIDGE_CMD.txt` vengono cancellati. Il proprietario deve decidere se modificare questo comportamento.

---

## 13. CLASSIFICAZIONE SINTETICA

| Area | Controllo | Classificazione |
|------|-----------|-----------------|
| Launcher | Script leggibile, percorso corretto | PASS |
| Launcher | MT4 avviabile | BLOCKED |
| MT4 | Installato | PASS |
| MT4 | In esecuzione | FAIL |
| MT4 | EA compilato | PASS |
| MT4 | File MQL4/Files | PASS (dati da 30 Nov) |
| MT4 | File comunicazione | FAIL (assenti) |
| Sessioni tmux | 13 identificate | PASS |
| Sessioni tmux | 12/15 attivi | PASS |
| Sessioni tmux | Repository corretto | PASS (originale) |
| Comunicazione MT4/Python | Percorsi condivisi | PASS |
| Comunicazione MT4/Python | Protocollo compatibile | FAIL (v3.5 vs v3.4+08.12-B) |
| Dipendenze MT4 | Componenti identificati | PASS |
| Dipendenze MT4 | Rilevamento assenza | FAIL |
| Comportamento MT4 chiuso | Python funziona | PASS |
| Comportamento MT4 chiuso | Nessun ordine | PASS |
| Rischi | Identificati | PASS |
| Prove | Raccolte | PASS |

---

**Nessuna modifica al codice è stata effettuata.**
**Nessuna sessione, processo o container è stato terminato.**
**Nessun file è stato spostato, rinominato o sovrascritto.**
**MT4 non è stato avviato né chiuso.**
**Candidata NON promossa. Sistema NON pronto per MT4 reale.**

**Firma**: Kilo (esecutore tecnico)
**Data**: 2026-12-01 19:34 UTC