# AUDIT_0734_VERIFICA_FINALE_CR1

## Verifica finale della soluzione B3 per CR1

Sandbox: `/home/carlo/Progetti/AI_Trading_sandbox`
Fonti: codice sorgente diretto della Sandbox, ispezione filesystem.
Vincoli rispettati: nessun file di progetto modificato, nessun processo avviato/arrestato, nessun accesso all'originale `/home/carlo/Progetti/AI_Trading`, nessuna operazione MT4, nessun commit, nessuna correzione applicata.

---

## 1. CINQUE PERCORSI — STATO ATTUALE E B3

### 1.1 news_context.txt
- **Scrive:** `news_agent.py` → `save_context()` r.9 (cost), r.79/92 (open).
- **Legge:** `orchestrator.py` → `get_signal()` r.310.
- **Percorso attuale:** scrittore B1 `/home/carlo/AI_Trading/news_context.txt`; lettore B2 `/home/carlo/Progetti/AI_Trading/news_context.txt`. **DISCORDANTI.**
- **B3 proposto:** `/home/carlo/Progetti/AI_Trading_sandbox/news_context.txt`.
- **Altri componenti:** `news_sentiment.py` r.6 legge B2 (stesso percorso di orchestrator, non del writer).

### 1.2 cycles_context.txt
- **Scrive:** `cycle_agent.py` → `analyze_cycles()` r.4 (cost), r.15 (open).
- **Legge:** `orchestrator.py` → `get_signal()` r.332.
- **Percorso attuale:** scrittore B1 `/home/carlo/AI_Trading/cycles_context.txt`; lettore B2. **DISCORDANTI.**
- **B3 proposto:** `/home/carlo/Progetti/AI_Trading_sandbox/cycles_context.txt`.
- **Altri componenti:** nessuno.

### 1.3 trading_memory.md
- **Scrive:** `reflection_agent.py` → `save_memory()` r.6 (cost), r.60 (open "w").
- **Legge:** `orchestrator.py` → `get_signal()` r.365; `reflection_agent.py` → `load_memory()` r.6 (stesso B1).
- **Percorso attuale:** scrittore B1 `/home/carlo/AI_Trading/trading_memory.md`; lettore orchestrator B2. **DISCORDANTI.**
- **B3 proposto:** `/home/carlo/Progetti/AI_Trading_sandbox/trading_memory.md` (STORICO PRESENTE, 3489 B).
- **Altri componenti:** nessuno oltre reflection/orchestrator.

### 1.4 decision_log.jsonl
- **Scrive:** `orchestrator.py` → `write_decision()` r.18 (cost), r.685 (open "a").
- **Legge:** `reflection_agent.py` → `load_decision_context()`/`process_pending()` r.7 (cost), r.67/115 (open).
- **Percorso attuale:** orchestrator scrive B2 `/home/carlo/Progetti/AI_Trading/decision_log.jsonl`; reflection legge B1 `/home/carlo/AI_Trading/decision_log.jsonl`. **DISCORDANTI.**
- **B3 proposto:** `/home/carlo/Progetti/AI_Trading_sandbox/decision_log.jsonl` (STORICO PRESENTE, 848 KB).
- **Altri componenti:** nessuno.

### 1.5 triggers.json
- **Scrive:** `trigger_engine.py` → `main()` r.26 (cost `OUTPUT_JSON=os.path.join(BASE,"triggers.json")`, BASE=B3), r.181 (open).
- **Legge:** `orchestrator.py` → `check_triggers()` r.149, `get_ema_volume_signal()` r.213.
- **Percorso attuale:** scrittore B3 `/home/carlo/Progetti/AI_Trading_sandbox/triggers.json`; lettore B2 `/home/carlo/Progetti/AI_Trading/triggers.json`. **DISCORDANTI.**
- **B3 proposto:** `/home/carlo/Progetti/AI_Trading_sandbox/triggers.json` (writer già B3; fix solo lettore).
- **Altri componenti:** `backtest_sim/sim_runner.py` r.48 scrive un proprio `triggers.json` in `CONTEXT_DIR` (percorso separato, non produzione).

---

## 2. CONFIG.JSON — VERIFICA

- **Chi lo richiede:** solo `orchestrator.py` r.6 `CONFIG_PATH=~/Progetti/AI_Trading/config.json`, usato da `load_config()` r.30-32, chiamato in `main()` r.706.
- **Configurazione alternativa:** in B3 esiste solo `config/risk_budget.json` (parametri di rischio), che è un file **diverso** e non contiene `session`. Nessun `config.json` in B3.
- **Effetto dell'assenza:** `load_config()` solleva `FileNotFoundError` non gestito → `main()` termina subito. **L'assenza IMPEDISCE L'AVVIO di orchestrator.**
- **Nota:** `risk_budget.json` è richiesto da `risk_manager.py` r.6 (B2), `supervisor_agent.py` r.19 (B2), `nzt_agent.py` r.6 (B3), `kronos_agent.py` r.6 (B3). In B3 è già presente.
- **Conclusione:** B3 non è completa senza `config.json`. Va creato `B3/config.json` (es. `{"session":"all"}`) in fase di correzione, oppure reso `load_config()` tollerante con default. È un **impedimento risolvibile**, non bloccante per la preparazione.

---

## 3. START_ALL E SUPERVISOR — VERIFICA

### start_all.sh
- **Percorsi:** r.3 `cd /home/carlo/Progetti/AI_Trading` (B2); r.6-26 ogni `tmux new-session` fa `cd /home/carlo/Progetti/AI_Trading` (B2).
- **Componenti avviati:** trigger_engine, orchestrator (ai_workforce), supervisor, news_agent, social_agent, cycle_agent, volume_agent, experience_agent, kronos_agent, nzt_agent, market_anomaly, signal_observer, strategy_validator, reflection_agent, technical_agent, scouting_agent, scout_github/hf/arxiv.
- **Cosa impedisce B3:** il `cd` a B2. Poiché i path nel codice sono assoluti, la I/O non cambia col `cd`, ma l'accesso all'originale resta (viola vincolo). Da cambiare in B3.

### supervisor_agent.py
- **Percorsi:** r.14 `BASE=~/Progetti/AI_Trading` (B2) → `AUDIT_JSON`, `RESTART_LOG`, `ALERT_MD` in B2; r.19 `RISK_CONFIG` B2; r.60-74 `START_COMMANDS` con `cd B2`; r.192 legge `technical_context.txt` B2.
- **Componenti avviati/gestiti:** SCRIPTS dict r.38-54 (15 agenti); CRITICAL r.57 = ai_workforce, trigger_engine, news_agent, social_agent, cycle_agent.
- **Cosa impedisce B3:** `BASE` B2 (audit_status.json, restart_log.json, docs/ALERT.md finiscono in B2), `RISK_CONFIG` B2, `START_COMMANDS` `cd B2`, r.192 B2. Da cambiare in B3.
- **Impatto:** se supervisor resta B2 mentre gli agenti vanno B3, `agent_alive()` (ps) funziona comunque (controllo processi), ma audit/status e riavvii restano su B2; `generate_diagnosis()` r.192 leggerebbe B2 (inesistente dopo migrazione) → diagnosi muta.

---

## 4. STORICI B3 DA PRESERVARE

| File | Dimensione | Rischio sovrascrittura | Protezione |
|------|-----------|------------------------|------------|
| `trading_memory.md` | 3489 B | **ALTO** — reflection apre in "w" → sovrascrive | Backup `cp` + md5 prima; ripristino post-test |
| `decision_log.jsonl` | 848 KB | **BASSO** — orchestrator apre in "a" (append); non sovrascrive ma mescola storico/nuovo | Backup + md5; verificare append-only |
| `data/**` (CSV/parquet) | ~67 MB | **NESSUNO** — non toccati dalla correzione | Non modificare |
| `config/risk_budget.json` | 157 B | **NESSUNO** — non toccato | Non modificare |

**Metodo di protezione senza alterare contenuto:** copia byte-per-byte (`cp -p`) + md5 prima; nessun `mv`/`rm`; verifica md5 identico dopo i test. `trading_memory.md` va backuppato obbligatoriamente perché reflection lo riscrive.

---

## 5. SEQUENZA MINIMA DI CORREZIONE CR1 (non eseguita)

1. **Backup** (md5) di: orchestrator.py, news_agent.py, cycle_agent.py, reflection_agent.py, technical_agent.py, volume_agent.py, social_agent.py, event_risk.py, start_all.sh, supervisor_agent.py; più `trading_memory.md` e `decision_log.jsonl` B3.
2. **Creare `B3/config.json`** (`{"session":"all"}`) per sbloccare l'avvio.
3. **Allineare writer a B3:** news_agent r.9, cycle_agent r.4, reflection_agent r.6,7, technical_agent r.13, volume_agent r.6,7, social_agent r.5,6, event_risk r.8.
4. **Allineare lettore orchestrator a B3:** r.6,18,92,106,149,213,227,273,310,321,332,354,365,732,759,777.
5. **Allineare avvio/supervisore a B3:** start_all.sh r.3,6-26; supervisor_agent.py r.14,19,60-74,192.
6. **Test** (§7). Se falliscono → rollback (§8).
7. **Non toccare** trigger_engine.py (già B3), path MT4, `/tmp`.

Ordine: 1→2→3→4→5→6. Una fase per volta, test dopo ogni fase.

---

## 6. TEST CONCRETI

| ID | Obiettivo | Test | Atteso |
|----|-----------|------|--------|
| T1 | Agente scrive in B3 | Esegui news_agent/cycle_agent/technical/volume/social/event_risk in clone; `ls B3/*_context.txt B3/event_risk.json` | File creati in B3; B1/B2 non scritti |
| T2 | Orchestrator legge quei dati | `orchestrator.get_signal()` con file B3 presenti | `scores` news/social/cycle/volume/experience non tutti 0.0 |
| T3 | triggers allineato | trigger_engine → `B3/triggers.json`; `check_triggers()` | Legge B3; no fallback `True` |
| T4 | decision_log allineato | orchestrator scrive; reflection legge | Stesso `B3/decision_log.jsonl` |
| T5 | Storici integri | md5 `trading_memory.md`/`decision_log.jsonl` prima/dopo | trading_memory invariato (backup); log solo append |
| T6 | Avvio/Supervisor stessa root | `grep "cd /home/carlo/Progetti/AI_Trading\b" start_all.sh supervisor_agent.py` | Nessun `cd` a B2; BASE=B3 |
| T7 | Nessun accesso B1/B2 | `grep -rn "AI_Trading/" *.py` (esclusi MT4, commenti, guardie, replay) | Zero `~/AI_Trading` e zero `/home/carlo/Progetti/AI_Trading` residui |
| T8 | config.json presente | `ls B3/config.json` + avvio orchestrator | Orchestrator parte senza FileNotFoundError |
| T9 | Catena end-to-end | Ciclo completo con tutti i file B3 | `decision_log` con punteggi variabili; nessun dato neutro forzato |

---

## 7. ROLLBACK

1. Ripristino file da `.pre_CR1` (md5 verificato).
2. Ripristino `trading_memory.md` e `decision_log.jsonl` B3 dai backup.
3. Rimozione `B3/config.json` se creato.
4. Verifica: `grep` path tornati B2/B1 come prima; orchestrator/load_config come originali.
5. Nessun commit, nessuna modifica MT4: rollback limitato ai file Python/B3.

---

## 8. CONCLUSIONE

- **CR1 pronta per la correzione: SÌ** (con un impedimento risolvibile: `config.json` da creare in B3).
- **File da modificare:** news_agent.py, cycle_agent.py, reflection_agent.py, orchestrator.py, technical_agent.py, volume_agent.py, social_agent.py, event_risk.py, start_all.sh, supervisor_agent.py; + creazione `config.json` B3. `trigger_engine.py` non richiede modifica.
- **Modifica minima:** un unico `BASE_PATH = B3` per writer e lettori; allineare avvio/supervisore a B3; creare `config.json`.
- **Test necessari:** T1-T9.
- **Rischi residui:** sovrascrittura `trading_memory.md` (mitiga backup); refactoring incompleto (mitiga T7); log storico nel conteggio reflection (verifica T4/T9); `cd` B2 residui (T6).
- **Impedimenti:** `config.json` assente (risolvibile); storici da backuppare; start_all/supervisor da allineare. Nessun impedimento non risolvibile in Sandbox.

**Fine rapporto. Nessuna modifica applicata. Attendere autorizzazione del proprietario.**