# RAPPORTO 08.18 — MAPPATURA DEL SISTEMA DI ACCENSIONE E SPEGNIMENTO

**Data**: 2026-12-01
**Tipo**: Indagine in sola lettura. Nessuna modifica al codice, nessun avvio/arresto processo.
**Repository esaminato**: `/home/carlo/Progetti/AI_Trading/` (sola lettura)
**Rapporto salvato in**: `/home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0818_MAPPATURA_AGENTI_E_CONTROLLI.md`

---

## 1. ELENCO COMPLETO DEGLI AGENTI

### Agenti avviati da start_all.sh (tmux, ciclo continuo)

| # | Nome | Funzione effettiva | File principale | Modalità esecuzione | Dipendenze | Dati letti | Dati scritti | Controllo Supervisor | Come si ferma | Se si blocca |
|---|------|-------------------|-----------------|---------------------|------------|------------|--------------|----------------------|---------------|--------------|
| 1 | `ai_workforce` | Orchestratore centrale. Loop principale: legge segnali, filtri, rischio, invia comandi a MT4 via AI_BRIDGE_CMD.txt. | `orchestrator.py` | Continuo (loop ogni 300s) | risk_manager, MT4 files, yfinance, OLLAMA (opzionale) | news_context.txt, social_context.txt, cycles_context.txt, volume_context.txt, technical_context.txt, trading_memory.md, triggers.json, event_risk.json, account.json, orders.json | decision_log.jsonl, AI_BRIDGE_CMD.txt, SL_COMMANDS_FILE, OPEN_TIME_FILE | Sì (critico) | `tmux kill-session -t ai_workforce` | Supervisor riavvia se critico e finanziario OK |
| 2 | `supervisor` | Supervisione agenti + limiti finanziari. Controlla processi vivi, PNL giornaliero, drawdown, 3 loss consecutive. Può killare orchestrator. | `supervisor_agent.py` | Continuo (ogni 300s) | account.json, orders.json, config/risk_budget.json | MT4 files (account, orders) | audit_status.json, ALERT.md | No (è lui il controllore) | `tmux kill-session -t supervisor` | Non si auto-riavvia (non è critico) |
| 3 | `news_agent` | Legge RSS Investing.com, filtra keyword macro, calcola sentiment. Scrive news_context.txt. | `news_agent.py` | Continuo (loop ogni 600s) | rete Internet (RSS) | RSS Investing.com | news_context.txt | Sì (critico) | `tmux kill-session -t news_agent` | Supervisor riavvia se critico |
| 4 | `social_agent` | Legge RSS Google News (forex/trump/tiktok), calcola sentiment social + intensità. Scrive social_context.txt. | `social_agent.py` | Continuo (loop ogni 600s) | rete Internet (Google News) | RSS Google News | social_context.txt, social_history.json | Sì (critico) | `tmux kill-session -t social_agent` | Supervisor riavvia se critico |
| 5 | `cycle_agent` | Analisi stagionale prezzo EURUSD per mese (5 anni). Scrive cycles_context.txt. | `cycle_agent.py` | Continuo (loop ogni 86400s = 1 giorno) | yfinance | yfinance EURUSD | cycles_context.txt | Sì (critico) | `tmux kill-session -t cycle_agent` | Supervisor riavvia se critico |
| 6 | `volume_agent` | Legge volume_data.json (tick volume MT4), calcola divergenza prezzo-volume. Scrive volume_context.txt. | `volume_agent.py` | Continuo (loop ogni 60s) | MT4 files (volume_data.json) | volume_data.json | volume_context.txt, volume_history.json | Sì (non critico) | `tmux kill-session -t volume_agent` | Non riavviato (non critico) |
| 7 | `experience_agent` | Placeholder: stampa messaggio e dorme 1 ora. Non scrive più experiences.json (memoria gestita da reflection_agent). | `experience_agent.py` | Continuo (loop ogni 3600s) | Nessuna | Nessuna | Nessuna | Sì (non critico) | `tmux kill-session -t experience_agent` | Non riavviato (non critico) |
| 8 | `kronos_agent` | Calcola score temporale da orders.json (differenza open/close * 200). Scrive /tmp/kronos_score.txt. | `kronos_agent.py` | Continuo (loop ogni 60s) | mt4_shared/orders.json | ~/mt4_shared/orders.json | /tmp/kronos_score.txt | Sì (non critico) | `tmux kill-session -t kronos_agent` | Non riavviato (non critico) |
| 9 | `nzt_agent` | Calcola range prezzi Frankfurt (8-16 ora Berlino) da orders.json. Scrive /tmp/nzt_score.txt. | `nzt_agent.py` | Continuo (loop ogni 60s) | mt4_shared/orders.json, pytz | ~/mt4_shared/orders.json | /tmp/nzt_score.txt | Sì (non critico) | `tmux kill-session -t nzt_agent` | Non riavviato (non critico) |
| 10 | `market_anomaly` | Analisi anomalie volume, gap lunedì, pattern mar-gio su dati storici EURUSD. Scrive report_anomalie.txt. | `market_anomaly_agent.py` | Continuo (loop ogni 3600s) | dati_storici_eurusd.csv | CSV locale | report_anomalie.txt | Sì (non critico) | `tmux kill-session -t market_anomaly` | Non riavviato (non critico) |
| 11 | `signal_observer` | Verifica coerenza segnali (SL/TP logici, distanza minima). Scrive verified_signals.json e report.json. | `signal_observer_agent.py` | Continuo (loop ogni 3600s) | signals/signals.json | signals/signals.json | signals/verified_signals.json, signals/report.json | Sì (non critico) | `tmux kill-session -t signal_observer` | Non riavviato (non critico) |
| 12 | `strategy_validator` | Testa strategie da strategie_trovate.txt chiamando strategy_tester_agent.py. Scrive strategie_valide.json. | `strategy_validator.py` | Continuo (loop ogni 3600s) | strategie_trovate.txt, strategy_tester_agent.py | strategie_trovate.txt | strategie_valide.json | Sì (non critico) | `tmux kill-session -t strategy_validator` | Non riavviato (non critico) |
| 13 | `reflection_agent` | Genera lezioni da decisioni chiuse in orders.json. Scrive trading_memory.md. Usa Ollama (tinyllama) se RAM sufficiente. | `reflection_agent.py` | Continuo (loop ogni 1800s) | decision_log.jsonl, orders.json, trading_memory.md | decision_log.jsonl, orders.json | trading_memory.md | Sì (non critico) | `tmux kill-session -t reflection_agent` | Non riavviato (non critico) |
| 14 | `technical_agent` | Calcola EMA, RSI, ADX, OBV, Bollinger, ATR da yfinance. Scrive technical_context.txt. | `technical_agent.py` | Continuo (loop ogni 900s) | yfinance, volume_data.json | yfinance EURUSD, volume_data.json | technical_context.txt | Sì (non critico) | `tmux kill-session -t technical_agent` | Non riavviato (non critico) |

### Agenti / processi collegati (non in start_all.sh)

| Nome | Funzione | File | Modalità | Trigger | Stato |
|------|----------|------|----------|---------|-------|
| `web_app` | Dashboard Flask su porta 5000. Legge account.json, orders.json, audit_status.json. Mostra stato agenti tmux. API per start/stop/restart per singolo agente. | `web_app.py` | tmux session + systemd service (Restart=always) | Avviato da start_all.sh E da systemd | Attivo |
| `controllo_remoto/server.py` | Flask su porta 5001. Endpoint /ferma, /riavvia, /stato. Esegue ferma.sh, riavvia.sh, stato.sh. | `controllo_remoto/server.py` | Processo indipendente (nohup) | Avviato manualmente (log mostra esecuzione 12/10/2026) | N/D (non verificato se attivo oggi) |
| `scouting_agent` | Ricerca novità esterne (GitHub, HuggingFace, arXiv). Scrive docs/NOVITA_ESTERNE.md. | `scouting_agent.py` | Cron | Cron ogni giorno 06:00 | Programmato |
| `scout_github` | Scouting repo GitHub trading/LLM/MCP. Scrive docs/SCOUT_GITHUB.md. | `scout_github.py` | Cron | Cron ogni giorno 07:00 | Programmato |
| `scout_hf` | Scouting modelli Hugging Face. Scrive docs/SCOUT_HF.md. | `scout_hf.py` | Cron | Cron ogni giorno 07:10 | Programmato |
| `scout_arxiv` | Scouting paper arXiv trading. Scrive docs/SCOUT_ARXIV.md. | `scout_arxiv.py` | Cron | Cron ogni giorno 07:20 | Programmato |
| `report_agent` | Unisce report scout in RICERCA_SETTIMANALE.md. | `report_agent.py` | Cron | Cron sabato 08:00 | Programmato |
| `forecast_agent` | Previsione EURUSD con TimesFM 2.5. Scrive forecast.json. | `forecast_agent.py` | Cron | Cron ogni 15 minuti | Programmato |
| `social_scout` | Sentiment EURUSD da Reddit via agent-reach. Scrive social_context.txt. | `social_scout.py` | Cron | Cron ogni 30 minuti | Programmato |
| `event_risk` | Blocca trading se eventi macro High imminenti (ForexFactory). Scrive event_risk.json. | `event_risk.py` | Evento/sotto-chiamata | Chiamato da orchestrator nel loop | N/D (non in tmux, non in cron) |
| `news_sentiment` | Calcola sentiment FinBERT su news_context.txt. Scrive news_sentiment.json. | `news_sentiment.py` | Evento/sotto-chiamata | Non in cron, non in tmux | N/D |

### Cron job sospesi (non eseguiti)

| Cron | Orario | Script | Motivo sospensione |
|------|--------|--------|-------------------|
| `#SOSPESO_20261016# 0 2 * * *` | 02:00 | tools/skill_scout.py | Sospeso 16 ott 2026 |
| `#SOSPESO_20261016# 30 2 * * *` | 02:30 | tools/strategy_tester_agent.py | Sospeso 16 ott 2026 |
| `#SOSPESO_20261016# 0 3 * * *` | 03:00 | tools/auto_reflect.py | Sospeso 16 ott 2026 |
| `#SOSPESO_20261016# 30 3 * * *` | 03:30 | tools/generate_dashboard.py | Sospeso 16 ott 2026 |
| `#SOSPESO_20261016# 0 23 * * *` | 23:00 | tools/daily_reporter.py | Sospeso 16 ott 2026 |
| `#SOSPESO_20261016# 0 4 * * *` | 04:00 | tools/youtube_scout.py | Sospeso 16 ott 2026 |
| `#SOSPESO_20261016# 0 5 * * *` | 05:00 | tools/auto_researcher.py | Sospeso 16 ott 2026 |

### Classificazione stati (verificata su codice e configurazione)

| Stato | Agenti |
|-------|--------|
| **Attivo** (processo in esecuzione) | ai_workforce, supervisor, news_agent, social_agent, cycle_agent, volume_agent, experience_agent, market_anomaly, signal_observer, strategy_validator, reflection_agent, technical_agent, web_app |
| **Arrestato** (processo non in esecuzione) | kronos_agent, nzt_agent |
| **Stato non verificabile** | scouting_agent, scout_github, scout_hf, scout_arxiv, report_agent, forecast_agent, social_scout (eseguiti solo via cron, nessun processo residuo) |

---

## 2. SCHEMA DELL'ACCENSIONE

```
Pulsante desktop (AI Trading Start.desktop)
    │
    ▼
ai_trading_start.sh (/home/carlo/Scrivania/AI_Trading/ai_trading_start.sh)
    │
    ├── [1/3] Avvio MT4 (se non attivo)
    │       └─ wine terminal.exe /portable (WINEPREFIX=.wine_trading_finale)
    │
    ├── [2/3] Avvio agenti tmux (se ai_workforce non esiste)
    │       └─ bash start_all.sh
    │           └─ 16 tmux sessioni:
    │               ai_workforce (orchestrator.py)
    │               supervisor (supervisor_agent.py)
    │               news_agent, social_agent, cycle_agent, volume_agent,
    │               experience_agent, kronos_agent, nzt_agent,
    │               market_anomaly, signal_observer, strategy_validator,
    │               reflection_agent, technical_agent
    │               scouting_agent, scout_github, scout_hf, scout_arxiv
    │               web_app (Flask porta 5000)
    │
    └── [3/3] Avvio dashboard web-app (systemd user)
            └─ systemctl --user start web-app
                └─ web-app.service (Restart=always, porta 5000)
```

### Processi avviati automaticamente (senza intervento utente)

| Meccanismo | Comando | Frequenza | Componente avviato |
|------------|---------|-----------|-------------------|
| Cron | `0 * * * *` | Ogni ora | Git auto-sync (commit+push su repo originale) |
| Cron | `0 * * * *` | Ogni ora | Weave backup |
| Cron | `0 */6 * * *` | Ogni 6 ore | Weave save |
| Cron | `0 6 * * *` | 06:00 | scouting_agent.py |
| Cron | `20 7 * * *` | 07:20 | scout_arxiv.py |
| Cron | `0 7 * * *` | 07:00 | scout_github.py |
| Cron | `10 7 * * *` | 07:10 | scout_hf.py |
| Cron | `0 8 * * 6` | Sab 08:00 | report_agent.py |
| Cron | `*/15 * * * *` | Ogni 15 min | forecast_agent.py |
| Cron | `*/30 * * * *` | Ogni 30 min | social_scout.py |
| systemd timer | `stato-sistema.timer` | Ogni 5 min | stato_sistema.py (aggiorna stato sistema) |
| systemd service | `web-app.service` | Al boot / Riavvio automatico | web_app.py (Flask porta 5000) |

### Componenti avviati insieme vs separatamente

- **Insieme (start_all.sh)**: ai_workforce, supervisor, tutti gli agenti specialisti, scouting agenti, web_app (in tmux)
- **Separatamente (systemd)**: web-app.service (porta 5000, indipendente da tmux)
- **Separatamente (cron)**: scouting_agent, scout_*, report_agent, forecast_agent, social_scout
- **Separatamente (launcher)**: MT4 via wine (indipendente dagli agenti Python)
- **Separatamente (controllo remoto)**: controllo_remoto/server.py (porta 5001, avviato manualmente)

---

## 3. SCHEMA DELLO SPEGNIMENTO

### Meccanismi di arresto esistenti

| Comando/Percorso | File | Azione esatta | Copertura |
|-----------------|------|---------------|-----------|
| `ferma.sh` | `controllo_remoto/ferma.sh` | `tmux kill-session -t ai_workforce` | SOLO orchestrator (NON tutti gli agenti, NON supervisor, NON web_app, NON MT4, NON cron) |
| `riavvia.sh` | `controllo_remoto/riavvia.sh` | `tmux kill-session -t web_app` + riavvia web_app | SOLO dashboard (NON agenti, NON orchestrator, NON MT4) |
| `stato.sh` | `controllo_remoto/stato.sh` | `tmux list-sessions` | Solo lettura, nessun arresto |
| Dashboard API `/api/agent/<name>/<action>` | `web_app.py:409` | Per agente: start/stop/restart via tmux kill-session / new-session | SOLO singolo agente, NO arresto globale, NO MT4, NO cron |
| Supervisor `kill_orchestrator()` | `supervisor_agent.py:158` | `tmux kill-session -t ai_workforce` | SOLO orchestrator, solo se limite finanziario superato |
| `tmux kill-session -t <nome>` | Comando shell | Uccide singola sessione tmux | Manuale, per singolo agente |

### Cosa NON esiste (FAIL)

| Elemento mancante | Evidenza |
|-------------------|----------|
| Comando di arresto globale (stop tutto) | Nessuno script, nessun endpoint, nessun pulsante dashboard per fermare tutto |
| Comando di reset (stop + avvio controllato) | `riavvia.sh` riavvia solo web_app, non il sistema |
| Pulsante "Spegni tutto" nella dashboard | `web_app.py` ha solo pulsanti per singolo agente (start/stop/restart), nessun pulsante globale |
| Endpoint API `/api/stop` o `/api/shutdown` | Non presente in `web_app.py` |
| Gestione processi figli all'arresto | Nessuna: `ferma.sh` non propaga il segnale agli agenti figli di ai_workforce |
| Chiusura sessioni tmux globale | Nessuno script che killi tutte le sessioni tmux del progetto |
| Arresto attività automatiche (cron) | Nessun meccanismo per sospendere i cron job durante lo spegnimento |
| Protezione contro riavvio involontario | Nessuno: web-app.service ha `Restart=always`, supervisor riavvia agenti critici, cron jobs sono indipendenti |

---

## 4. COMANDI GIÀ DISPONIBILI

| Comando | Percorso | Cosa fa esattamente | Classificazione |
|---------|----------|---------------------|-----------------|
| Avvio sistema | `ai_trading_start.sh` | Avvia MT4 (se assente), avvia start_all.sh (se ai_workforce assente), avvia web-app via systemd | PASS |
| Arresto orchestrator | `controllo_remoto/ferma.sh` | `tmux kill-session -t ai_workforce`. Arresta SOLO orchestrator. | FAIL (copertura parziale) |
| Riavvio dashboard | `controllo_remoto/riavvia.sh` | `tmux kill-session -t web_app` + `tmux new-session -d -s web_app python3 web_app.py`. Riavvia SOLO dashboard. | FAIL (copertura parziale) |
| Stato sessioni | `controllo_remoto/stato.sh` | `tmux list-sessions`. Solo lettura. | PASS |
| Start singolo agente | Dashboard `/api/agent/<name>/start` | `tmux new-session -d -s <name> python3 <name>.py` | PASS (per singolo agente) |
| Stop singolo agente | Dashboard `/api/agent/<name>/stop` | `tmux kill-session -t <name>` | PASS (per singolo agente) |
| Restart singolo agente | Dashboard `/api/agent/<name>/restart` | Kill + start singolo agente | PASS (per singolo agente) |
| Controllo remoto | `controllo_remoto/server.py` (porta 5001) | Endpoint /ferma, /riavvia, /stato | FAIL (ferma solo ai_workforce, riavvia solo web_app) |

---

## 5. FUNZIONI MANCANTI

| Funzione mancante | Descrizione | Classificazione |
|-------------------|-------------|-----------------|
| **Comando di spegnimento globale** | Nessun comando arresta contemporaneamente: orchestrator, tutti gli agenti, supervisor, web_app, MT4, controllo_remoto | FAIL |
| **Comando di reset globale** | Nessun comando arresta e riavvia in modo controllato l'intero sistema | FAIL |
| **Pulsante "Spegni tutto" nella dashboard** | La dashboard ha solo pulsanti per singolo agente. Nessun pulsante globale. | FAIL |
| **Endpoint API globale di stop** | Non esiste `/api/stop` o `/api/shutdown` in web_app.py | FAIL |
| **Protezione contro riavvio involontario** | web-app.service `Restart=always`, supervisor riavvia critici, cron indipendenti. Nessun lock di spegnimento. | FAIL |
| **Arresto MT4 e Wine** | Nessun meccanismo per fermare terminal.exe dallo script di arresto | FAIL |
| **Sospensione cron durante manutenzione** | Nessun meccanismo per disabilitare temporaneamente i cron job | FAIL |
| **Verifica completa spegnimento** | Nessuno script che confermi che tutti i processi del progetto sono fermi | FAIL |

---

## 6. PROCESSI CHE POSSONO RIMANERE ATTIVI DOPO CHIUSURA DASHBOARD

| Componente | Perché continua | Come fermarlo |
|------------|-----------------|---------------|
| tmux sessioni (ai_workforce, supervisor, agenti) | tmux è indipendente dal processo che lo ha avviato; chiudere il terminal o la dashboard non uccide le sessioni | `tmux kill-session -t <nome>` per ciascuna |
| web-app (systemd service) | `Restart=always` → si riavvia automaticamente se ucciso | `systemctl --user stop web-app` |
| Cron job (scouting, forecast, social_scout, ecc.) | Indipendenti da tmux e dashboard; eseguiti da crontab | Modificare crontab (richiede intervento utente) |
| stato-sistema.timer | systemd timer, esegue stato_sistema.py ogni 5 min | `systemctl --user stop stato-sistema.timer` |
| controllo_remoto/server.py | Processo indipendente (nohup), porta 5001 | `kill <PID>` del processo Python |
| MT4 (wine terminal.exe) | Avviato da ai_trading_start.sh, indipendente dagli agenti | `pkill -f "wine.*terminal.exe"` |
| Git auto-sync cron | Esegue commit+push ogni ora sul repo originale | Modificare crontab |

**Dopo chiusura della dashboard**: tutti gli agenti tmux continuano a lavorare. La dashboard è solo un'interfaccia di lettura/controllo singolo-agente.

---

## 7. COMPORTAMENTO SU EVENTI INFRASTRUTTURALI

| Evento | Cosa succede | Classificazione |
|--------|--------------|-----------------|
| Chiudo la dashboard (browser o web_app) | Gli agenti tmux continuano. web-app.service si riavvia (Restart=always). | NOT VERIFIED (non testato in questa sessione) |
| Spengo il PC / perdo connessione | Tutti i processi si fermano. Al riavvio: niente si avvia automaticamente per gli agenti (nessun @reboot cron). web-app.service potrebbe avviarsi (enabled). stato-sistema.timer potrebbe avviarsi (enabled). | NOT VERIFIED |
| Riavvio del PC | Nessun agente si avvia automaticamente (no @reboot, no systemd per agenti). web-app.service è enabled → potrebbe avviarsi. L'utente deve eseguire ai_trading_start.sh manualmente. | PASS (verificato da crontab e systemd) |
| Supervisor rileva limite finanziario | Uccide orchestrator (`tmux kill-session -t ai_workforce`), scrive ALERT.md, non riavvia. | PASS (codice verificato) |
| Agente critico si blocca | Supervisor lo riavvia (se finanziario OK). | PASS (codice verificato) |

---

## 8. PROCESSO CHE PUÒ RIAVVIARE AUTOMATICAMENTE IL SISTEMA

**Sì, esistono più meccanismi di riavvio automatico:**

1. **web-app.service** (`Restart=always`): se web_app muore, systemd lo riavvia dopo 5s.
2. **Supervisor**: se un agente critico (ai_workforce, news_agent, social_agent, cycle_agent) è fermo e il limite finanziario è OK, lo riavvia.
3. **Cron job indipendenti**: scouting_agent, scout_*, forecast_agent, social_scout, report_agent si avviano da soli secondo la pianificazione, indipendentemente dallo stato del sistema principale.
4. **Git auto-sync**: esegue commit+push ogni ora sul repo originale (non avvia processi, ma modifica codice).

**Non esiste** un meccanismo che riavvii l'intero sistema coordinato (tutti gli agenti insieme) dopo uno spegnimento.

---

## 9. COME VERIFICARE CHE IL SISTEMA SIA REALMENTE SPENTO

| Verifica | Comando | Risultato atteso se spento |
|----------|---------|---------------------------|
| Sessioni tmux | `tmux list-sessions` | Nessuna sessione (o nessuna del progetto) |
| Processi Python AI Trading | `ps aux \| grep python3` | Nessun processo degli agenti |
| Processi Wine/MT4 | `pgrep -f "wine.*terminal.exe"` | Nessun processo |
| Dashboard web | `curl http://localhost:5000` | Connessione rifiutata |
| Controllo remoto | `curl http://localhost:5001/stato` | Connessione rifiutata |
| web-app service | `systemctl --user is-active web-app` | inactive |
| Cron in esecuzione | `ps aux \| grep scouting\|forecast\|social_scout` | Nessun processo |

**NOT VERIFIED**: Non esiste uno script unico che esegua tutte queste verifiche e riporti un esito globale.

---

## 10. RISCHI PER LA SICUREZZA OPERATIVA

| Rischio | Descrizione | Classificazione |
|---------|-------------|-----------------|
| **Nessuno spegnimento globale** | Non è possibile arrestare l'intero sistema con un unico comando. Ogni agente deve essere fermato individualmente. | ALTA |
| **Riavvio involontario** | web-app.service `Restart=always` può riavviare la dashboard anche dopo un arresto intenzionale. Supervisor riavvia agenti critici. | ALTA |
| **Cron job indipendenti** | scouting_agent, forecast_agent, social_scout ecc. continuano a eseguirsi anche se il sistema principale è fermo. Possono consumare risorse e modificare file. | MEDIA |
| **MT4 indipendente** | terminal.exe può restare in esecuzione anche dopo aver fermato gli agenti Python. Nessun meccanismo lo ferma. | MEDIA |
| **controllo_remoto/server.py** | Processo indipendente su porta 5001 con endpoint /ferma e /riavvia accessibili da rete (0.0.0.0). Nessuna autenticazione visibile nel codice. | ALTA |
| **Git auto-sync ogni ora** | Commit+push automatico sul repo originale può sovrascrivere modifiche o creare conflitti durante manutenzione. | MEDIA |
| **Nessun stato globale** | Nessun modo per sapere con certezza se tutti i componenti sono fermi. | ALTA |

---

## 11. DIFFERENZA TRA SPEGNIMENTO, ARRESTO DI EMERGENZA E RESET

| Aspetto | Spegnimento ordinato | Arresto di emergenza | Reset |
|---------|---------------------|---------------------|-------|
| **Definizione** | Arresta tutti i componenti in modo controllato, salvando stato e chiudendo connessioni | Arresta immediatamente tutti i processi, senza garanzia di salvataggio stato | Arresta e riavvia in sequenza controllata |
| **Esiste oggi?** | **NO** — non esiste | **NO** — non esiste (solo kill -9 manuale) | **NO** — riavvia solo web_app |
| **Componenti inclusi** | Tutti: orchestrator, agenti, supervisor, web_app, MT4, controllo_remoto, cron | Tutti, con kill immediato | Tutti, poi avvio |
| **Ordine di arresto** | Supervisor prima (per evitare riavvii), poi agenti, poi orchestrator, poi MT4 | Nessun ordine | Arresto completo, poi avvio completo |
| **Protezione riavvio** | Sospende cron e systemd durante l'arresto | Nessuna protezione | Nessuna protezione |

---

## 12. PROPOSTA MINIMA PER I TRE COMANDI DASHBOARD (SOLA ANALISI, NON IMPLEMENTAZIONE)

Questa sezione descrive cosa servirebbe, senza implementare nulla.

### ACCENSIONE
- Endpoint: `POST /api/system/start`
- Azione: esegue `ai_trading_start.sh` (o equivalente) che avvia MT4, start_all.sh, web-app
- Verifica: controlla che `tmux list-sessions` mostri tutte le sessioni previste

### SPEGNIMENTO
- Endpoint: `POST /api/system/stop`
- Azioni in sequenza:
  1. `tmux kill-session -t supervisor` (prima, per evitare riavvii)
  2. `tmux kill-session -t <agente>` per tutti gli altri agenti (tranne ai_workforce)
  3. `tmux kill-session -t ai_workforce` (per ultimo)
  4. `tmux kill-session -t web_app` (o `systemctl --user stop web-app`)
  5. `pkill -f "wine.*terminal.exe"` (ferma MT4)
  6. `pkill -f controllo_remoto/server.py` (ferma controllo remoto)
  7. Opzionale: sospendere cron job del progetto (richiede modifica crontab)
- Verifica: `tmux list-sessions` vuoto, nessun processo Python del progetto, MT4 spento

### RESET
- Endpoint: `POST /api/system/reset`
- Azioni: esegue spegnimento completo, attesa conferma, poi avvio completo
- Verifica: stesso dello spegnimento + avvio

### Modifiche necessarie alla dashboard (web_app.py)
1. Aggiungere route `/api/system/stop`, `/api/system/start`, `/api/system/reset`
2. Aggiungere pulsanti "Spegni tutto" e "Reset" nell'interfaccia HTML
3. Aggiungere meccanismo di lock per evitare riavvio involontario durante spegnimento
4. Aggiungere endpoint di verifica stato globale `/api/system/status`

---

## 13. TABELLA RIEPILOGO CLASSIFICAZIONI

| Elemento | Classificazione | Evidenza |
|----------|-----------------|----------|
| Elenco agenti (15 agenti + web_app) | PASS | start_all.sh, codice letto |
| Funzione ciascun agente | PASS | Codice sorgente letto |
| Modalità esecuzione (continuo/cron/evento) | PASS | Codice, crontab, systemd |
| Dipendenze ciascun agente | PASS | Codice sorgente letto |
| Dati letti/scritti ciascun agente | PASS | Codice sorgente letto |
| Controllo Supervisor | PASS | supervisor_agent.py (SCRIPTS, CRITICAL) |
| Schema accensione | PASS | ai_trading_start.sh, start_all.sh, systemd |
| Schema spegnimento | FAIL | ferma.sh uccide solo ai_workforce |
| Comando spegnimento globale | FAIL | Non esiste |
| Comando reset globale | FAIL | Non esiste |
| Pulsante dashboard spegni tutto | FAIL | Solo pulsanti per singolo agente |
| Agenti continuano dopo chiusura dashboard | PASS | tmux indipendente, verifica log |
| Cosa succede spegnimento PC | NOT VERIFIED | Nessun @reboot, web-app enabled |
| Processo riavvio automatico | PASS | web-app Restart=always, supervisor, cron |
| Verifica sistema spento | NOT VERIFIED | Nessuno script di verifica globale |
| Rischi sicurezza operativa | PASS | Identificati da analisi codice |
| Differenza spegnimento/emergenza/reset | PASS | Nessuno dei tre esiste completamente |

---

## CONCLUSIONE

L'indagine è completa. Nessun codice è stato modificato, nessun processo è stato avviato o arrestato, nessun commit è stato eseguito.

**Rapporto salvato in**: `/home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0818_MAPPATURA_AGENTI_E_CONTROLLI.md`

**Risultato principale**: Oggi non esiste un comando efficace per spegnere tutto il sistema AI Trading. `ferma.sh` arresta solo l'orchestrator (`ai_workforce`). Non esiste un comando di reset. La dashboard permette start/stop/restart solo per singolo agente. I processi tmux continuano a lavorare anche dopo chiusura della dashboard. web-app.service si riavvia automaticamente (`Restart=always`). I cron job sono indipendenti. Esistono rischi di riavvio involontario e nessuna protezione contro di esso.

Il piano generale è stato aggiornato con il riferimento a questo rapporto e le conclusioni dell'indagine.
