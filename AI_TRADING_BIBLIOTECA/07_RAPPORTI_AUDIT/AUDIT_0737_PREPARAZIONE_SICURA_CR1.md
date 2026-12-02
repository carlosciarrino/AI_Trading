# AUDIT_0737_PREPARAZIONE_SICURA_CR1

## Preparazione sicura CR1 — verifica finale prima dell'autorizzazione

Sandbox: `/home/carlo/Progetti/AI_Trading_sandbox`
Vincoli rispettati: nessun file di progetto modificato/creato (solo il presente rapporto), nessun agente eseguito, nessun Orchestrator/Supervisor/start_all avviato, nessun MT4, nessun commit, nessun accesso all'originale.

---

## 1. CONFIG.JSON

- **Codice effettivo `load_config()`** (orchestrator.py r.30-32):
  ```python
  def load_config():
      with open(CONFIG_PATH) as f:
          return json.load(f)
  ```
  Nessun try/except: se il file manca, solleva `FileNotFoundError` non gestito.
- **Tutti gli utilizzi di config/session:**
  - r.6 `CONFIG_PATH = ~/Progetti/AI_Trading/config.json`.
  - r.706 `config = load_config()`.
  - r.707 `session = config.get("session", "all")`.
  - r.708 stampa sessione.
  - r.717 `is_trading_hours(session)`.
  - `is_trading_hours` (r.49-61) gestisce: `all`, `london`, `newyork`, `tokyo`, `london_newyork`, default `True`.
  - **Unica chiave consumata: `session`.** Nessun altro campo.
- **`{"session":"all"}` è sufficiente?** SÌ: `load_config()` richiede solo un dict; `config.get("session","all")` → `"all"`; `is_trading_hours("all")` → `True` sempre. Funzionalmente equivalente all'assenza di chiave.
- **È corretto?** Riproduce esattamente il default del codice (r.707 `"all"`). Non esiste configurazione precedente nella Sandbox che dimostri un valore diverso.
- **Configurazione precedente in Sandbox:** NESSUNA. `find . -name config.json` (esclusi archive) → nessun risultato. In `config/` esiste solo `risk_budget.json` (file diverso, non contiene `session`).
- **Conclusione:** il valore `"all"` è dimostrabile come default del codice; `{"session":"all"}` è sufficiente e corretto in senso funzionale. La scelta di `"all"` come sessione operativa è decisione del proprietario (strategia), non dimostrabile dal codice. Non proporre altri valori.

---

## 2. PERCORSI

- **trigger_engine scrive già in B3?** SÌ: r.9 `SANDBOX_ROOT`, r.11 `BASE=os.environ.get("TRIGGER_BASE",SANDBOX_ROOT)`, r.26 `OUTPUT_JSON=os.path.join(BASE,"triggers.json")`, r.181 open. Con guardia r.14-22 che rifiuta B2/B1.
- **Percorsi scrittura/lettura (conferma):** 5 discordanti (news B1→B2, cycles B1→B2, trading_memory B1→B2, decision_log B2↔B1, triggers B3→B2) + 4 allineati B2 (technical, volume, social, event_risk). Dettaglio in AUDIT_0734/0735.
- **Riferimenti B1/B2 fuori dai dieci file:**
  - **RILEVANTE per catena decisionale:** `risk_manager.py` r.6 `CONFIG_PATH=/home/carlo/Progetti/AI_Trading/config/risk_budget.json` (importato da orchestrator r.4, usato in `get_risk_decision` r.873). È l'**11° file** da includere per non dipendere da B2.Nota: `risk_manager.load_config()` ha try/except con default → se B2 assente non crasha ma usa default; se B2 presente, accede all'originale.
  - **Orfani/non catena decisionale (B2, non letti da orchestrator):** news_sentiment.py r.6,7; forecast_agent.py r.8; market_anomaly_agent.py r.7,8; signal_observer_agent.py r.6,7,8; report_agent.py r.4; scouting_agent.py r.7; strategy_validator.py r.5,6; scout_github/hf/arxiv r.15; social_scout.py r.8,9; web_app.py r.423,426,438,441; backtest_sim/*.
  - **B1 logger:** experience_agent.py r.7 (non scrive più).
- **start_all e Supervisor possono usare B3 senza dipendere da B2?**
  - start_all.sh: dopo cambio `cd` (r.3,6-26) → B3, nessuna dipendenza B2 (path assoluti nel codice).
  - supervisor_agent.py: dopo cambio BASE (r.14), RISK_CONFIG (r.19), START_COMMANDS (r.60-74), r.192 → B3, nessuna dipendenza B2. `PY` venv (r.31) è esterno al progetto, non B2.
  - **Sì**, entrambi possono operare in B3 senza B2 dopo le modifiche.

---

## 3. MEMORIA STORICA

- **Codice che riscrive `trading_memory.md`:** `reflection_agent.py` → `save_memory()` r.59-62:
  ```python
  def save_memory(entries):
      with open(MEMORY_PATH, "w") as f:
          for e in entries:
              f.write(e["raw"] + SEPARATOR)
  ```
- **Quando avviene la sovrascrittura:** solo in `process_pending()` r.182-184: `if generated: save_memory(entries)`. `generated` conta le nuove lezioni per ordini chiusi (`closed[-10:]`) non già in memoria e non "bad". Quindi la sovrascrittura è **condizionata**: avviene solo se ci sono nuovi ordini chiusi da riflettere. Senza nuovi closed orders → nessuna scrittura.
- **Backup e ripristino verificabili:**
  - Prima: `cp -p trading_memory.md trading_memory.md.pre_CR1` + `md5sum` (registro).
  - Dopo test: `md5sum` deve coincidere col backup se non sono stati generati nuovi ordini; se generati, il file cambia per append di nuove lezioni (storico preservato nei primi N blocchi).
  - Ripristino: `cp -p trading_memory.md.pre_CR1 trading_memory.md` + verifica md5.
- **Non toccare gli storici** in fase 0737: nessuna operazione eseguita.

---

## 4. SICUREZZA DEI TEST T1-T9

Principio: **mai** chiamare `orchestrator.main()` (r.691-928) perché scrive `AI_BRIDGE_CMD.txt` (r.904) e invia ordini all'EA. Usare solo funzioni pure. Eseguire in clone isolato con B3 temporanea e `volume_data.json` temporaneo (via `TRIGGER_VOLUME_JSON`). Nessun tmux/processo (divieto). Agenti: chiamare la funzione singola (non il loop `__main__`).

| ID | Componenti eseguiti | File modificati | Chiamate esterne | Ordini? | Esecuzione sicura |
|----|---------------------|-----------------|------------------|---------|-------------------|
| T1 | news_agent.save_context(); cycle_agent.analyze_cycles(); technical_agent.process(); volume_agent.process(); social_agent.save_context(); event_risk.main() | B3/*_context.txt, B3/event_risk.json | SÌ (HTTP read-only: investing, google news, forexfactory, yfinance) | NO | Clone con B3 temp; una chiamata per funzione; no loop; no MT4 |
| T2 | orchestrator.get_signal() | nessuno (solo lettura) | NO | NO | Funzione pura, file B3 presenti |
| T3 | trigger_engine.main(); orchestrator.check_triggers() | B3/triggers.json, B3/volume_history.json | SÌ (yfinance read-only) + lettura volume_data.json | NO | `TRIGGER_VOLUME_JSON`=temp; no loop; no MT4 reale |
| T4 | orchestrator.write_decision(); reflection_agent.load_decision_context()/process_pending() | B3/decision_log.jsonl | NO (ask_reflection deterministico, no LLM) | NO | Funzioni pure; backup log |
| T5 | md5sum | nessuno | NO | NO | Solo hashing |
| T6 | grep | nessuno | NO | NO | Solo lettura |
| T7 | grep | nessuno | NO | NO | Solo lettura |
| T8 | load_config() (NON main) | nessuno | NO | NO | `ls B3/config.json` + `load_config()` in isolamento; **non** avviare main |
| T9 | get_signal()+check_triggers()+get_ema_volume_signal() in sequenza (NON main) | nessuno (o B3 temp) | get_ema_volume_signal usa yfinance (read-only) | NO | Mai main(); mai AI_BRIDGE_CMD; B3 temp |

**Come evitare ordini/effetti esterni:** (a) non chiamare main(); (b) non scrivere su path MT4; (c) usare B3 temporanea e volume_data.json temporaneo; (d) HTTP solo read-only; (e) nessuna sessione tmux; (f) log/decision su file temp.

---

## 5. PIANO OPERATIVO GRADUALE

1. **Backup:** md5 + `cp -p` di tutti i file da modificare (10 + risk_manager) e degli storici B3 (`trading_memory.md`, `decision_log.jsonl`).
2. **Verifica backup:** md5 dei backup identici agli originali; elencare i `.pre_CR1`.
3. **Modifica un solo componente** (es. news_agent.py r.9 → B3).
4. **Test isolato** (T1 parziale per news + T2 news).
5. **Verifica risultato:** file B3 creato, orchestrator legge, md5 storici invariati.
6. **Passaggio al componente successivo** (ripeti 3-5 per cycle, reflection, technical, volume, social, event_risk, orchestrator, start_all, supervisor, risk_manager; crea config.json dopo conferma).
7. **Rollback in caso di errore:** ripristino da `.pre_CR1` + storici; verifica md5; grep path tornati B2/B1.

Ordine: 1→2→(3→4→5→6)×N→7. Una modifica per volta, test dopo ogni passo.

---

## CONCLUSIONE

- **CR1 sicura da applicare: SÌ** (con riserva: includere `risk_manager.py` come 11° file per compliance "no original"; `config.json` da confermare).
- **Configurazione dimostrata: SÌ** (unico valore dimostrabile `"all"` = default codice r.707; `{"session":"all"}` sufficiente e corretto; nessuna config precedente in Sandbox).
- **Test senza effetti esterni disponibili: SÌ** (funzioni pure, no main(), no MT4, B3 temp, HTTP read-only).
- **Impedimenti:** (1) `config.json` hard dependency (load_config senza try/except) → da creare col default `"all"` dopo conferma proprietario; (2) `risk_manager.py` B2 (11° file) per no-original; (3) T9 non deve mai chiamare main(); (4) agenti T1/T3 fanno HTTP read-only (accettabile in clone).

**Fine rapporto. Nessuna modifica applicata. Attendere autorizzazione del proprietario.**