# AUDIT_0740_REVISIONE_PIANO_CR1

## Piano CR1 aggiornato dopo AUDIT_0738/0739

Sandbox: `/home/carlo/Progetti/AI_Trading_sandbox`
Vincoli rispettati: nessun codice modificato, nessuna configurazione creata, nessun agente/test/processo eseguito, nessun servizio/MT4/EA/Orchestrator/Supervisor/start_all, nessun ordine/commit/installazione, nessun accesso all'originale o a `/home/carlo/AI_Trading`.

---

## 1. CR1 ALLA LUCE DI 0738/0739

- 0738: T1-T9 non chiamano `main()`, no ordini, HTTP read-only; storici protetti se reflection scrive B1 (fail).
- 0739: solo `trigger_engine`/`nzt`/`kronos` hanno env; gli altri hanno path **hardcoded** → T1/T2/T4/T9 non isolabili con sole env.
- **Incompatibilità nuova (0740):** `trigger_engine._guard_base` r.14-19 rifiuta ogni BASE fuori da `SANDBOX_ROOT`; quindi `TRIGGER_BASE=/tmp/...` verrebbe **rifiutato**. La guardia va estesa per ammettere una base temp senza aprire a B1/B2.

---

## 2. COMPONENTI CON PERCORSI HARDCODED

| Componente | Riga/e | Tipo |
|------------|--------|------|
| news_agent.py | 9 | B1 hardcoded |
| cycle_agent.py | 4 | B1 hardcoded |
| reflection_agent.py | 6,7 | B1 hardcoded |
| technical_agent.py | 13 (+15 MT4) | B2 hardcoded |
| volume_agent.py | 6,7 (+5 MT4) | B2 hardcoded |
| social_agent.py | 5,6 | B2 hardcoded |
| event_risk.py | 8 | B2 hardcoded |
| orchestrator.py | 6,18,92,106,149,213,227,273,310,321,332,354,365,732,759,777 (+MT4) | B2 hardcoded |
| risk_manager.py | 6 (+7,97 MT4) | B2 hardcoded |
| supervisor_agent.py | 14,19,60-74,192 (+18,28 MT4) | B2 hardcoded |
| start_all.sh | 3,6-26 | cd B2 |
| trigger_engine.py | 11 (env TRIGGER_BASE) + guardia 14-19 | B3 + guardia restrittiva |
| nzt_agent.py / kronos_agent.py | 6,7,8 | env (B3 default) |

---

## 3. METODO UNICO PER INDIRIZZARE A B3

Introdurre una sola variabile **`AI_TRADING_BASE`** (default = `/home/carlo/Progetti/AI_Trading_sandbox`), letta da ogni componente:
```python
BASE = os.environ.get("AI_TRADING_BASE", "/home/carlo/Progetti/AI_Trading_sandbox")
```
Sostituire i path hardcoded di progetto con `os.path.join(BASE, "<file>")`. I path MT4 restano in una costante separata `MT4_FILES` (non `AI_TRADING_BASE`).

---

## 4. AI_TRADING_BASE — VALUTAZIONE

- **Nome:** nuovo, nessuna collisione con `TRIGGER_BASE`, `NZT_*`, `KRONOS_*`.
- **Compatibilità trigger_engine:** trigger_engine usa già `TRIGGER_BASE`+guardia. Va riconciliato: leggere `AI_TRADING_BASE` (o mappare `TRIGGER_BASE`→`AI_TRADING_BASE`) e **estendere la guardia** per ammettere `AI_TRADING_BASE` (temp) continuando a rifiutare B1/B2.
- **Compatibilità nzt/kronos:** possono restare su `NZT_*`/`KRONOS_*` o mappare a `AI_TRADING_BASE`; nessuna incompatibilità.
- **Effetti:** default invariato (B3) → nessun cambio in produzione; env solo per test/temp.
- **Incompatibilità residue:** guardia trigger_engine (da aggiornare); MT4 non segue `AI_TRADING_BASE` (per design).

---

## 5. PERCORSI DI PROGETTO vs MT4 ESTERNI

- **Progetto (→ `AI_TRADING_BASE`):** `*_context.txt`, `trading_memory.md`, `decision_log.jsonl`, `triggers.json`, `event_risk.json`, `volume_history.json`, `config.json`, `config/risk_budget.json`, `audit_status.json`, `restart_log.json`, `docs/ALERT.md`, `signals/*`, `docs/*`.
- **MT4 esterni (→ `MT4_FILES`, NON `AI_TRADING_BASE`):** `orders.json`, `account.json`, `volume_data.json`, `sl_commands.json`, `open_time.json`, `ea_params.json`, `max_orders.txt`, `AI_BRIDGE_CMD.txt`, `AI_BRIDGE_RES.txt`. Lettura only nei test; scrittura MT4 solo in `main()` (escluso).

---

## 6. PROTEZIONE STORICI

- `trading_memory.md`: backup `cp -p` + md5 prima; reflection `save_memory` "w" → solo su temp; test con `AI_TRADING_BASE` temp → originale mai aperto in scrittura.
- `decision_log.jsonl`: backup + md5; orchestrator "a" append → solo temp nei test.
- Verifica: md5 originali B3 identici prima/dopo.

---

## 7. VERIFICA SENZA ACCESSO AGLI ORIGINALI

Per ogni file modificato:
1. `python3 -m py_compile <file>`.
2. `grep -n "AI_Trading/\|AI_Trading_sandbox" <file>` → residui B1/B2 solo in MT4/commenti/guardia.
3. `diff` vs `.pre_CR1`.
4. md5 backup vs originale.
5. Test funzione con `AI_TRADING_BASE=/tmp/kilo/cr1_test` (mai `main()`).

---

## 8. NECESSITÀ DI ISOLAMENTO OS

- Con `AI_TRADING_BASE` applicato a tutti, i path di progetto sono reindirizzabili → **non serve** namespace OS per i dati progetto.
- MT4 read-only esterno (no scrittura) → non serve isolamento OS.
- HTTP read-only, no cache disco → non serve.
- **Namespace OS (bwrap/chroot) NON richiesto**; raccomandato solo come difesa aggiuntiva per T1/T9 (HTTP) o per componenti non ancora migrati.

---

## 9. main() ESCLUSO

`orchestrator.main()` (r.691-928) **mai** chiamato in alcun test (scrive `AI_BRIDGE_CMD.txt` r.904 → ordini). Test solo funzioni pure.

---

## 10. STRATEGIA/LOGICA INVARIATE

Nessuna modifica a pesi, soglie, `get_signal`, `final_score`, filtri. Solo path.

---

## CONFRONTO SOLUZIONI

### Soluzione A — Variabile comune `AI_TRADING_BASE`
- **Complessità:** media (edit ~12 file + guardia + config.json).
- **Rischi:** migrazione incompleta (residui hardcoded); guardia trigger_engine; valore config.json; MT4 esterno.
- **Vantaggi:** fix reale e permanente; no root; testabile in temp; default invariato.
- **Limiti:** richiede edit di tutti i componenti; MT4 resta esterno.

### Soluzione B — Namespace OS (bwrap/chroot)
- **Complessità:** alta (bind-mount B1/B2/sandbox→temp per ogni agente).
- **Rischi:** disponibilità bwrap/permessi mount; fragile; HTTP comunque esterno.
- **Vantaggi:** nessun cambio codice; isola gli originali a livello FS.
- **Limiti:** non risolve il bug (path restano errati in produzione); solo isolamento test; richiede privilegi.

### Soluzione combinata
- A come fix primario + temp dir per test; B opzionale per hardening T1/T9.
- **Raccomandata: A + temp; B solo se serve.**

---

## CONCLUSIONE

- **Soluzione raccomandata:** A (`AI_TRADING_BASE` env, default B3) + estensione guardia trigger_engine + test in `/tmp/kilo/cr1_test`; B opzionale.
- **File interessati (12 + 1):** news_agent.py, cycle_agent.py, reflection_agent.py, technical_agent.py, volume_agent.py, social_agent.py, event_risk.py, orchestrator.py, risk_manager.py, supervisor_agent.py, start_all.sh, trigger_engine.py (guardia); + creazione `config.json`.
- **Ordine modifiche:** 1) backup+md5; 2) `config.json`; 3) trigger_engine guardia; 4) news; 5) cycle; 6) technical; 7) volume; 8) social; 9) event_risk; 10) reflection; 11) orchestrator; 12) risk_manager; 13) start_all; 14) supervisor; 15) test T1-T9 (no main).
- **Procedura verifica:** py_compile + grep + diff + md5 per file; test funzione con `AI_TRADING_BASE` temp; md5 storici invariati.
- **Rischi residui:** migrazione incompleta; guardia; config.json; MT4 read reale; HTTP esterno.
- **Criteri per autorizzare CR1:** grep B1/B2 pulito (esclusi MT4/commenti/guardia); `config.json` presente; py_compile OK; T1-T9 pass in temp; md5 storici invariati; `main()` mai chiamato; nessun accesso a B1/B2.

**Fine rapporto. Nessuna modifica applicata. Attendere autorizzazione del proprietario.**