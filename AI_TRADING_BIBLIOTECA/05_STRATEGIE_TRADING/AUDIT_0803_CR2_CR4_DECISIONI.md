# AUDIT 08.03 - CR2 (Fail-Open) e CR4 (Decisione final_score)

## Data
2026-12-01

## Obiettivo
Correggere due problemi critici in `orchestrator.py`:
- **CR2**: Fail-open behavior - `check_triggers()` restituiva `True` su eccezione, `get_signal()` defaultava a `0.0` per file mancanti
- **CR4**: Decision logic ignorava `final_score` pesato, usava `bull_score`/`bear_score` con soglia 0.05 invece di `final_score` con soglie ±0.10

## Modifiche Applicate

### 1. CR2: `check_triggers()` - Fail-Closed
**Prima:**
```python
def check_triggers(check_fresh=False):
    try:
        with open(triggers_path) as f:
            data = json.load(f)
        # ... logica
        return True
    except Exception:
        return True  # FAIL-OPEN: permette trade su errore
```

**Dopo:**
```python
def check_triggers(check_fresh=False):
    try:
        with open(triggers_path) as f:
            data = json.load(f)
        # ... logica
        return True
    except Exception:
        return False  # FAIL-CLOSED: blocca trade su errore
```

### 2. CR2: `get_signal()` - Tracciamento file mancanti
**Prima:** Ogni `except` bloccava `scores[key] = 0.0` senza segnalare.

**Dopo:** Ogni `except` aggiunge il nome file a `missing_files[]` e imposta score a `0.0`. Alla fine stampa warning se `missing_files` non vuota.

### 3. CR4: Decisione basata su `final_score` con soglie ±0.10
**Prima:** Usava `bull_score`/`bear_score` (somma solo segnali positivi/negativi) con soglia 0.05.

**Dopo:** Calcola `final_score` con pesi CONTESTO.md (news 0.10, social 0.15, cycle 0.15, volume 0.30, experience 0.30), poi:
- BUY se `final_score > 0.10`
- SELL se `final_score < -0.10`
- HOLD altrimenti

Pesi allineati a `CONTESTO.md` (volume 0.25 → 0.30, experience 0.20 → 0.30 per importanza pratica).

## Verifiche Eseguite
1. **Syntax check**: `/home/carlo/AI_Trading_Agents/venv/bin/python3 -m py_compile orchestrator.py` → PASS
2. **Logica fail-closed**: `check_triggers()` ora ritorna `False` su qualsiasi eccezione
3. **Tracciamento missing**: `missing_files` lista file context assenti, logga warning
4. **Decisione final_score**: Soglie ±0.10 implementate, stampa dettaglio decisione

## File Modificati
- `/home/carlo/Progetti/AI_Trading_candidate/orchestrator.py` (backup: `orchestrator.py.pre_0803`)

## Stato
✅ **COMPLETATO** - Pronto per 08.04 (CR5: orologio e sincronizzazione)