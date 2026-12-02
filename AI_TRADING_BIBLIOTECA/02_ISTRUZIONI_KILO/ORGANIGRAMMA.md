# ORGANIGRAMMA — AI_Trading

Progetto: Sistema multi-agente Forex EUR/USD su MT4 (LIVE)
Percorso: `/home/carlo/Progetti/AI_Trading/`
Aggiornato: 2026-11-29
Basato su: `docs/ORGANIGRAMMA.md` (2026-10-16) + stato Git attuale

---

## 1. Struttura cartelle

```
/home/carlo/Progetti/AI_Trading/
├── .git/                       (storia Git, branch main, auto-sync orario)
├── Kronos/                     (repo esterno per kronos_agent)
├── controllo_remoto/           (server.py, systemd user "controllo-remoto")
├── docs/                       (documentazione + archivio)
│   ├── ORGANIGRAMMA.md         (questo file, versione docs)
│   ├── MAPPA_PROGETTO.md       (ruolo componenti)
│   ├── STATO_SISTEMA.md        (auto-generato)
│   ├── NEXT_SESSION.md         (handoff M16.5)
│   ├── PENDENZE.md             (20 voci aperte)
│   ├── CONTESTO.md             (decisioni D1-D20)
│   ├── HANDOFF.md              (diario sessioni)
│   ├── archive/2026-10/        (DEPRECATED: 32 cartelle, 56 .py, 11 .md, 21 backup)
│   ├── kilo3_evidence/         (prove Kilo)
│   ├── kilo4_evidence/         (prove Kilo)
│   └── research/               (documenti ricerca agenti)
├── signals/                    (usata da signal_observer_agent)
│   ├── signals.json            (fermo 2026-09-06)
│   ├── report.json
│   └── verified_signals.json
├── data/                       (dati locali)
├── config/                     (configurazioni)
├── tools/                      (script utilità)
├── *.py (13 file attivi)       (orchestrator, agenti, web_app, ecc.)
├── *.md (3 file attivi)        (AGENTS.md, APERTURA_CHAT.md, CONTESTO.md, HANDOFF.md, DIARIO_DI_BORDO.md, REGOLE_DEL_PROGETTO.md, INVENTARIO_DISCO.md, trading_memory.md)
├── *.json, *.txt               (config + contesto agenti)
├── *.sh                        (start_all.sh, agents_night_shift.sh)
└── AI_BRIDGE_EA*.mq4           (EA MQL4 v3.5-bis)
```

---

## 2. Componenti attivi

### 2.1 Orchestratore (CERVELLO)
- **File**: `orchestrator.py` (36159 byte, 2026-11-27)
- **Sessione tmux**: `ai_workforce`
- **Ciclo**: 300 secondi (MAIN_LOOP_SLEEP)
- **Ruolo**: Legge 5 file contesto → calcola score → decide BUY/SELL/HOLD → invia comando a EA via `AI_BRIDGE_CMD.txt` → legge esito da `AI_BRIDGE_RES.txt` → logga in `decision_log.jsonl`
- **Logica post-apertura**: check_time_stop, check_break_even, check_friday_profit (C1), check_friday_close (C2)

### 2.2 Agenti segnale (5 ATTIVI)
| Agente | File | Contesto scritto | Segnale | Frequenza |
|---|---|---|---|---|
| news_agent | `news_agent.py` | `news_context.txt` | +0.3 / 0 / -0.3 | 10 min |
| social_agent | `social_agent.py` | `social_context.txt` | +0.2 / 0 / -0.2 | 10 min |
| cycle_agent | `cycle_agent.py` | `cycles_context.txt` | +0.2 / 0 / -0.2 | ~10 min |
| volume_agent | `volume_agent.py` | `volume_context.txt` | Variabile | ~1 min |
| experience_agent | `experience_agent.py` | `experiences.json` (lettura) | -0.2 / 0 / +0.2 | Evento |

### 2.3 Agenti dormienti (4 - log vuoto, P004)
| Agente | File | Nota |
|---|---|---|
| kronos_agent | `kronos_agent.py` | Legge `~/mt4_shared/orders.json` |
| market_anomaly | `market_anomaly_agent.py` | Log vuoto |
| nzt_agent | `nzt_agent.py` | Legge `~/mt4_shared/orders.json` |
| signal_observer | `signal_observer_agent.py` | Usa `signals/`, signals.json fermo 2026-09-06 |
| strategy_validator | `strategy_validator.py` | Log vuoto |

### 2.4 Supervisor (WATCHDOG)
- **File**: `supervisor_agent.py` (12319 byte, 2026-11-11)
- **Sessione tmux**: `supervisor`
- **Ruolo**: Controlla sessioni tmux, riavvia agenti critici fermi, aggiorna `audit_status.json` ogni 300s
- **BUG NOTO (P001)**: Controlla solo nome sessione tmux, non processo figlio

### 2.5 Dashboard Web
- **File**: `web_app.py` (23978 byte, 2026-11-11)
- **Servizio systemd user**: `web-app` (attivo, porta 5000)
- **URL**: `http://100.77.33.7:5000`
- **Pagine**: `/`, `/trading`, `/agents`, `/verifier`, `/media`, `/ecommerce`

### 2.6 Controllo Remoto
- **File**: `controllo_remoto/server.py`
- **Servizio systemd user**: `controllo-remoto` (attivo)

### 2.7 EA MT4 (LIVE - NON MODIFICARE)
- **File**: `/home/carlo/Scrivania/XM MT4/MQL4/Experts/AI_BRIDGE_EA.mq4`
- **Versione**: v3.5-bis
- **md5 .mq4**: `c728dfa14c3246268dedd260a0542418`
- **md5 .ex4**: `e9df7b1d225b52b9e756d3df72c19f27`
- **Timer**: 5 secondi
- **Ruolo**: Esegue ordini, scrive `account.json` e `orders.json`, legge `AI_BRIDGE_CMD.txt`, scrive `AI_BRIDGE_RES.txt`, legge `sl_commands.json`

---

## 3. File di contesto (usati dall'orchestratore)

| File | Scritto da | Letto da | Frequenza |
|---|---|---|---|
| `news_context.txt` | news_agent | orchestrator | 10 min |
| `social_context.txt` | social_agent | orchestrator | 10 min |
| `cycles_context.txt` | cycle_agent | orchestrator | ~10 min |
| `volume_context.txt` | volume_agent | orchestrator | ~1 min |
| `experiences.json` | experience_agent | orchestrator | Evento |

---

## 4. File comunicazione MT4

| File | Chi scrive | Chi legge | Note |
|---|---|---|---|
| `AI_BRIDGE_CMD.txt` | orchestrator | EA MT4 | One-shot, EA cancella |
| `AI_BRIDGE_RES.txt` | EA MT4 | orchestrator | Esito OK/ERR |
| `orders.json` | EA MT4 | orchestrator, agenti | Stato ordini |
| `account.json` | EA MT4 | orchestrator, web_app | Stato conto |
| `sl_commands.json` | orchestrator | EA MT4 | Break-even SL |
| `open_time.json` | orchestrator | orchestrator | Timestamp apertura |

---

## 5. Servizi systemd user

| Servizio | Stato | Note |
|---|---|---|
| `web-app.service` | ATTIVO | Porta 5000 |
| `controllo-remoto.service` | ATTIVO | PID 1045 |

---

## 6. Sessioni tmux (12)

`ai_workforce`, `supervisor`, `news_agent`, `social_agent`, `cycle_agent`, `volume_agent`, `experience_agent`, `kronos_agent`, `nzt_agent`, `market_anomaly`, `signal_observer`, `strategy_validator`

---

## 7. Cron attivi

- `0 * * * *` auto-sync Git (commit + push orario)

**Sospesi 2026-10-16**: 7 job tools/ (skill_scout, strategy_tester_agent, auto_reflect, generate_dashboard, daily_reporter, youtube_scout, auto_researcher)

---

## 8. Documenti chiave

- `CONTESTO.md` — Decisioni D1-D20 + stato
- `HANDOFF.md` — Diario sessioni
- `docs/PENDENZE.md` — 20 voci aperte
- `docs/ORGANIGRAMMA.md` — Struttura visiva (versione docs)
- `docs/MAPPA_PROGETTO.md` — Ruolo componenti
- `docs/STATO_SISTEMA.md` — Auto-generato
- `docs/NEXT_SESSION.md` — Handoff M16.5 continuità
- `decision_log.jsonl` — Storico decisioni orchestratore
- `APERTURA_CHAT.md` — Pacchetto per nuova chat

---

## 9. Archivio (DEPRECATED)

`docs/archive/2026-10/` contiene il vecchio mondo (fino al 2026-10-16):
- 32 cartelle DEPRECATED
- 56 file .py DEPRECATED
- 11 documenti .md DEPRECATED
- 21 backup .pre_* DEPRECATED
- 40 file vari DEPRECATED

**Nessuno è attivo. Recuperabili se serve.**