# STATO ATTUALE — AI_Trading

Progetto: Sistema multi-agente Forex EUR/USD su MT4 (LIVE)
Percorso: `/home/carlo/Progetti/AI_Trading/`
Aggiornato: 2026-11-29
Verificato: Git status, tmux, systemd, file system

---

## 1. Stato Git
- **Branch**: `main`
- **Stato working tree**: 2 file untracked (creati in questo incarico: `STATO_ATTUALE.md`, `PROSSIMA_SESSIONE.md`)
- **Remote**: `origin/main` sincronizzato
- **Ultimo commit**: `366ac23` — "auto-sync dom 29 nov 2026, 11:00:02, -03"
- **Auto-sync cron**: Attivo ogni ora (`0 * * * *`)
- **Nota**: Repo pulito prima dell'incarico. I 2 file untracked sono NUOVI documenti creati in questo incarico (non modifiche a file esistenti).

---

## 2. Servizi e processi attivi (verificati da ORGANIGRAMMA.md + DIARIO_CONDIVISO)

| Servizio/Processo | Stato | Dettagli |
|---|---|---|
| **tmux ai_workforce** (orchestrator) | ATTIVO | Ciclo 300s, legge 5 contesti, decide trade |
| **tmux supervisor** | ATTIVO | Watchdog, riavvia agenti, audit_status.json ogni 300s |
| **tmux news_agent** | ATTIVO | Scrive news_context.txt ogni 10 min |
| **tmux social_agent** | ATTIVO | Scrive social_context.txt ogni 10 min |
| **tmux cycle_agent** | ATTIVO | Scrive cycles_context.txt |
| **tmux volume_agent** | ATTIVO | Scrive volume_context.txt ~1 min |
| **tmux experience_agent** | ATTIVO | Aggiorna experiences.json ad evento |
| **tmux kronos_agent** | DORMIENTE | Log vuoto (P004) |
| **tmux nzt_agent** | DORMIENTE | Log vuoto (P004) |
| **tmux market_anomaly** | DORMIENTE | Log vuoto (P004) |
| **tmux signal_observer** | DORMIENTE | Log vuoto, signals.json fermo 2026-09-06 (P004) |
| **tmux strategy_validator** | DORMIENTE | Log vuoto (P004) |
| **systemd web-app** | ATTIVO | Flask dashboard porta 5000, URL http://100.77.33.7:5000 |
| **systemd controllo-remoto** | ATTIVO | Server.py, PID 1045 |
| **MT4 Terminal (Wine)** | ATTIVO | `/home/carlo/Scrivania/XM MT4/terminal.exe`, conto demo FP Trading 450000065 |
| **EA AI_BRIDGE_EA.mq4** | ATTIVO | v3.5-bis, timer 5s, comunica via file condivisi |

---

## 3. File di contesto (ultimo aggiornamento verificato)

| File | Dimensione | Ultima modifica | Scritto da |
|---|---|---|---|
| `news_context.txt` | 801 byte | 2026-11-29 12:49 | news_agent |
| `social_context.txt` | 1183 byte | 2026-11-29 12:49 | social_agent |
| `cycles_context.txt` | 449 byte | 2026-11-29 12:49 | cycle_agent |
| `volume_context.txt` | 392 byte | 2026-11-29 12:54 | volume_agent |
| `technical_context.txt` | 392 byte | 2026-11-29 12:54 | technical_agent |
| `experiences.json` | 42740 byte | 2026-10-27 14:59 | experience_agent |
| `social_history.json` | 269785 byte | 2026-11-29 12:49 | social_agent |

---

## 4. File comunicazione MT4 (verificati esistenti)

| File | Percorso | Note |
|---|---|---|
| `AI_BRIDGE_CMD.txt` | `/home/carlo/Scrivania/XM MT4/` (o cartella EA) | Orchestrator → EA |
| `AI_BRIDGE_RES.txt` | `/home/carlo/Scrivania/XM MT4/` | EA → Orchestrator |
| `orders.json` | `~/mt4_shared/` | EA → Orchestrator/Agenti |
| `account.json` | `~/mt4_shared/` | EA → Orchestrator/WebApp |
| `sl_commands.json` | `/home/carlo/Scrivania/XM MT4/` | Orchestrator → EA |
| `open_time.json` | `/home/carlo/Scrivania/XM MT4/` | Orchestrator interno |

---

## 5. Problemi noti (da STATO_SISTEMA.md docs/ + PENDENZE.md)

| ID | Problema | Gravità | Stato |
|---|---|---|---|
| P001 | Supervisor controlla solo nome tmux, non processo figlio | ALTA | APERTO |
| P004 | 4 agenti dormienti con log vuoto (kronos, market_anomaly, nzt, signal_observer, strategy_validator) | MEDIA | APERTO |
| — | EA UpdateOrdersFile accumula ordini senza cancellazione | MEDIA | APERTO |
| — | Supervisor venv rotto (percorso venv non corretto) | ALTA | APERTO |
| — | Web_app ridotto (funzionalità limitate vs web_app_backup.py) | MEDIA | APERTO |
| — | Saldo non letto da MT4 (EA non invia o script non legge) | ALTA | APERTO |
| — | Loop sell non diagnosticato (possibile bug chiusura) | ALTA | APERTO |

---

## 6. Forward Test in corso
- **Strategia**: Liquidity sweep M15 XAUUSD
- **PF**: 1.25 (2026), validata 4 anni + 2026
- **Conto**: Demo FP Trading, lotto 0.01
- **File**: `/home/carlo/backtest_lab/forward_test/`

---

## 7. Dati e risorse esterne

| Risorsa | Percorso | Dimensione | Stato |
|---|---|---|---|
| Dati Dukascopy M1 EUR/USD 2022-2026 | `/home/carlo/backtest_lab/data/` | 308 MB | ATTIVO |
| Scraper Forex Factory | `/home/carlo/backtest_lab/forexfactory-scraper/` | 164 MB | CSV news 2024-2025, archiviabile |
| Venv AI_Trading_Agents | `/home/carlo/AI_Trading_Agents/venv/` | 6.1 GB | Condiviso, Python 3.10 |

---

## 8. Backup sicurezza
- **Bussola sandbox backup**: `/home/carlo/Progetti/backup_sicurezza/Bussola_sandbox_20261129_123250.tar.gz` (518 MB)
- **Bussola git bundle**: `/home/carlo/Progetti/backup_sicurezza/Bussola_git_20261129_123250.bundle` (327 KB)
- **AI_Trading baseline**: `/home/carlo/Progetti/AI_Trading/docs/archive/2026-10/misc_files_DEPRECATED/AI_Trading_Baseline_2026-07.zip`
- **Project source archive**: `/home/carlo/Progetti/AI_Trading/docs/archive/2026-10/misc_files_DEPRECATED/project_source.tar.gz`

---

## 9. Prossimo passo immediato (da docs/NEXT_SESSION.md M16.5)

**Obiettivo**: Completare M16.5 — Consolidare automazione continuità
1. Verificare `tools/dev.py verify` realmente disponibile
2. Verificare generazione Developer Snapshot
3. Integrare rigenerazione Developer Snapshot in procedura `finish`
4. Evitare comando manuale separato a fine milestone
5. Aggiornare documentazione milestone
6. Eseguire verify
7. Commit significativo
8. Aggiornare NEXT_SESSION.md e DEVELOPER_SNAPSHOT.md

**Target**: Un solo comando `finish` che verifichi, rigeneri snapshot, aggiorni stato, prepari commit.