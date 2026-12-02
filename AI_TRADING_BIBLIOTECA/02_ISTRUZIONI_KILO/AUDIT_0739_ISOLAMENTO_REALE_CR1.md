# AUDIT_0739_ISOLAMENTO_REALE_CR1

## Verifica isolamento reale test T1-T9 su copie temporanee

Sandbox: `/home/carlo/Progetti/AI_Trading_sandbox`
Vincoli rispettati: nessun file di progetto modificato/creato/copiato/cancellato (solo il presente rapporto), nessun agente/funzione/test/processo eseguito, nessun MT4/EA/Orchestrator/Supervisor/start_all, nessun ordine/commit, nessun accesso a `/home/carlo/AI_Trading` o all'originale.

---

## 0. PREMISSA SULLA REINDIRIZZABILITÀ

Solo tre moduli usano variabili d'ambiente per i path:
- `trigger_engine.py`: `TRIGGER_BASE` (r.11), `TRIGGER_VOLUME_JSON` (r.24).
- `nzt_agent.py`: `NZT_CONFIG`, `NZT_ORDERS`.
- `kronos_agent.py`: `KRONOS_CONFIG`, `KRONOS_ORDERS`.

**Tutti gli altri** (news, cycle, technical, volume, social, event_risk, reflection, orchestrator, risk_manager, supervisor, start_all) usano **path assoluti hardcoded** (letterali o `expanduser("~/...")`). Copiare la Sandbox in `/tmp/kilo/cr1_test` **non** reindirizza questi path: restano puntati a B1/B2/sandbox-originale. La copia è utile solo per i moduli con env (trigger_engine).

---

## 1. T1 — AGENTI

| Agente | Letture | Scritture | Reindirizzabile? | Rischio residuo | Isolamento |
|--------|---------|-----------|------------------|-----------------|------------|
| news_agent | — | B1 `/home/carlo/AI_Trading/news_context.txt` (hardcoded r.9) | NO (no env) | scrive B1 (root, fail) | **NO** |
| cycle_agent | — | B1 `/home/carlo/AI_Trading/cycles_context.txt` (r.4) | NO | scrive B1 (fail) | **NO** |
| technical_agent | MT4 `volume_data.json` (r.15) | B2 `/home/carlo/Progetti/AI_Trading/technical_context.txt` (r.13) | NO | scrive B2 originale | **NO** |
| volume_agent | MT4 `volume_data.json` (r.5) | B2 `volume_context.txt` (r.6), `volume_history.json` (r.7) | NO | scrive B2 originale | **NO** |
| social_agent | — | B2 `social_context.txt` (r.5), `social_history.json` (r.6) | NO | scrive B2 originale | **NO** |
| event_risk | — | B2 `/home/carlo/Progetti/AI_Trading/event_risk.json` (r.8) | NO | scrive B2 originale | **NO** |

HTTP read-only (investing/google/forexfactory/yfinance); nessuna scrittura locale di cache (yfinance/requests non persistono cache su disco). **T1 NON isolabile** con sole env: path hardcoded.

---

## 2. T2 — get_signal()

- **Letture:** B2 `news_context.txt` r.310, `social_context.txt` r.321, `cycles_context.txt` r.332, `volume_context.txt` r.354, `trading_memory.md` r.365; MT4 `orders.json` r.382 (hardcoded).
- **Scritture:** NESSUNA.
- **Reindirizzabile?** NO (path letterali).
- **Rischio residuo:** legge B2 originale (no scrittura).
- **Isolamento:** **NO** (non reindirizzabile; ma sola lettura, non modifica originali).

---

## 3. T3 — trigger_engine.main()

- **Letture:** `TECH_CONTEXT`=BASE/technical_context.txt (r.23,98); `VOLUME_JSON` (r.24,46); `VOLUME_HISTORY_FILE`=BASE/volume_history.json (r.25,57).
- **Scritture:** `VOLUME_HISTORY_FILE` r.63; `OUTPUT_JSON`=BASE/triggers.json r.181.
- **Reindirizzabile?** **SÌ**: `TRIGGER_BASE=/tmp/kilo/cr1_test`, `TRIGGER_VOLUME_JSON=/tmp/kilo/cr1_test/volume_data.json`.
- **Rischio residuo:** HTTP yfinance read-only; nessun ordine.
- **Isolamento:** **SÌ** (env).

---

## 4. T4 — process_pending()

- **Letture:** B1 `decision_log.jsonl` r.7,67,115; MT4 `orders.json` r.128; B1 `trading_memory.md` r.6,43; `/proc/meminfo` r.26.
- **Scritture:** B1 `trading_memory.md` r.60 **solo se generated>0** (r.182).
- **Reindirizzabile?** NO (expanduser hardcoded).
- **Rischio residuo:** in codice attuale scrive B1 (root, fail) → **storico B3 non toccato**; dopo fix CR1 (→B3) potrebbe sovrascrivere B3 storico.
- **Isolamento:** **NO** con sole env.

---

## 5. T5-T8 — SOLA LETTURA

| ID | Letture | Scritture | Reindirizzabile | Rischio | Isolamento |
|----|---------|-----------|-----------------|---------|------------|
| T5 | B3 storici (md5) | NESSUNA | non serve (read) | nessuno (no write) | **SÌ** (read-only) |
| T6 | start_all/supervisor | NESSUNA | non serve | nessuno | **SÌ** |
| T7 | *.py | NESSUNA | non serve | nessuno | **SÌ** |
| T8 | config.json (load_config) | NESSUNA | non serve | nessuno | **SÌ** |

T5-T8 non scrivono: isolamento SÌ (nessuna modifica a originali).

---

## 6. T9 — get_signal + check_triggers + get_ema_volume_signal

- **Letture:** B2 `triggers.json` r.149,213; B2 `technical_context.txt` r.227; B2 `social_context.txt` r.273; MT4 `orders.json` (get_signal r.382); yfinance HTTP.
- **Scritture:** NESSUNA (solo `global _EMA_VOL_LAST_TIME` in memoria).
- **Reindirizzabile?** NO (path letterali).
- **Rischio residuo:** legge B2 originale; no scrittura; no ordini (main non chiamato).
- **Isolamento:** **NO** con sole env (ma sola lettura).

---

## 7. PERCORSI ESTERNI / CONDIVISI / CACHE / DB

- **MT4** `/home/carlo/Scrivania/XM MT4/MQL4/Files/`: `volume_data.json`, `orders.json`, `account.json` — hardcoded in technical/volume/orchestrator/risk_manager/supervisor/reflection/trigger_engine(default). Non reindirizzabili da env (eccetto `TRIGGER_VOLUME_JSON` per trigger_engine). Rischio: lettura di file reali MT4 (no scrittura da questi test; scrittura MT4 solo in main() r.904, non chiamato).
- **Cache/DB:** nessun DB locale; yfinance/requests/bs4 non scrivono cache su disco. `/proc/meminfo` sola lettura.
- **Directory esterne:** `/tmp` (score nzt/kronos, lock orchestrator) — non toccati da T1-T9 (no main).

---

## 8. HTTP E SCRITTURE LOCALI INDIRETTE

yfinance usa `requests` senza cache persistente su disco; pandas/bs4 non scrivono file. Nessuna scrittura locale indiretta rilevata. Solo traffico di rete read-only (esterno, non file).

---

## 9. process_pending() E STORICO ORIGINALE

In codice attuale `MEMORY_PATH`=B1 (root-owned, 755) → `open(MEMORY_PATH,"w")` fallisce (permesso) → **nessuna sovrascrittura** di alcun file. Lo storico B3 `trading_memory.md` non è mai aperto in scrittura da reflection (punta a B1). Quindi storico originale protetto **nel codice attuale**. Dopo fix CR1 (reflection→B3), la protezione richiede isolamento temp o backup.

---

## 10. PULIZIA DIRECTORY TEMPORANEA

`rm -rf /tmp/kilo/cr1_test`: coinvolge solo il path letterale temp. Rischio: se la variabile/path è vuota o errata, `rm -rf` può colpire altro. **Mitigazione obbligatoria:** usare path letterale non variabile, guardia `[ -n "$DIR" ] && [ "$DIR" = "/tmp/kilo/cr1_test" ]` prima di `rm -rf`. Non eseguire in 0739.

---

## 11. TEST NON ISOLABILI CON SOLE ENV/ PARAMETRI

- **T1** (news/cycle/technical/volume/social/event_risk): path hardcoded → NON isolabile.
- **T2** (get_signal): path hardcoded → NON isolabile (solo lettura).
- **T4** (process_pending): path hardcoded → NON isolabile.
- **T9** (get_signal+check_triggers+get_ema_volume_signal): path hardcoded → NON isolabile (solo lettura).
- **Isolabili:** T3 (env trigger_engine), T5-T8 (read-only).

**Causa radice:** solo trigger_engine/nzt/kronos hanno env; gli altri hanno path assoluti. Per isolare T1/T2/T4/T9 servono due opzioni:
(a) introdurre nel fix CR1 un `BASE_PATH` configurabile via env (es. `AI_TRADING_BASE`) onorato da tutti gli agenti e da orchestrator; oppure
(b) isolamento a livello OS (chroot/namespace/bwrap/container) che rimappi B1/B2/sandbox su temp.

---

## CONCLUSIONE

- **T1-T9 isolabili senza toccare gli originali: NO** (T1, T2, T4, T9 non reindirizzabili con sole env; path hardcoded).
- **Storici originali protetti: SÌ** (nel codice attuale reflection scrive B1 che fallisce; nessun test scrive B3 storico; T5-T8 read-only).
- **Percorsi esterni completamente controllabili: NO** (MT4 hardcoded non reindirizzabile da env, eccetto `TRIGGER_VOLUME_JSON`).
- **Test da escludere o modificare nel piano:**
  - **T3, T5, T6, T7, T8:** isolabili, procedere.
  - **T1, T2, T4, T9:** NON isolabili con sole env → (a) differirli dopo fix CR1 con `BASE_PATH` env-configurable, oppure (b) eseguirli in namespace OS (bwrap/chroot) con rimappatura, oppure (c) sostituirli con verifica statica (grep/md5) + code review. **Non eseguirli su originali.**

**Fine rapporto. Nessuna correzione applicata. Nessun test eseguito. Attendere autorizzazione del proprietario.**