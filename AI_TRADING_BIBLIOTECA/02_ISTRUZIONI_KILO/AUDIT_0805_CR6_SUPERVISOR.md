# AUDIT 08.05 - CR6: SUPERVISOR E CONTROLLO OUTPUT

## Data
2026-12-01

## Obiettivo
Rendere il Supervisor capace di verificare il funzionamento reale degli agenti (non solo presenza processi), controllando freschezza e validità degli output.

## File Modificato
- `supervisor_agent.py` (backup: `supervisor_agent.py.pre_0805`)

## Principali Miglioramenti (v4 → v5)

### 1. Configurazione Output per Agente (`AGENT_OUTPUTS`)
Mappatura completa di 20 agenti con:
- Percorso file output atteso
- Età massima tollerata (`max_age` in secondi)
- Flag `required` (se True, mancato output = criticità)

| Agente | Output | Max Age | Critico |
|--------|--------|---------|---------|
| ai_workforce | decision_log.jsonl | 600s | Sì |
| trigger_engine | triggers.json | 60s | Sì |
| news_agent | news_context.txt | 900s | Sì |
| social_agent | social_context.txt | 900s | Sì |
| cycle_agent | cycles_context.txt | 172800s | Sì |
| volume_agent | volume_context.txt | 180s | No |
| technical_agent | technical_context.txt | 1800s | No |
| forecast_agent | forecast.json | 180s | No |
| reflection_agent | trading_memory.md | 7200s | No |
| market_anomaly | report_anomalie.txt | 7200s | No |
| nzt_agent | /tmp/nzt_score.txt | 180s | No |
| kronos_agent | /tmp/kronos_score.txt | 180s | No |
| signal_observer | signals/verified_signals.json | 7200s | No |
| strategy_validator | strategie_valide.json | 7200s | No |
| experience_agent | (nessuno) | - | No |
| scouting_agent | docs/NOVITA_ESTERNE.md | 86400s | No |
| scout_github | docs/SCOUT_GITHUB.md | 86400s | No |
| scout_arxiv | docs/SCOUT_ARXIV.md | 86400s | No |
| scout_hf | docs/SCOUT_HF.md | 86400s | No |
| report_agent | docs/RICERCA_SETTIMANALE.md | 604800s | No |

### 2. Nuovi Stati Agente (estende "active"/"stopped")
| Stato | Significato |
|-------|-------------|
| `healthy` | Processo vivo + output fresco e valido |
| `stale_output` | Processo vivo + output scaduto (> max_age) |
| `missing_output` | Processo vivo + file output mancante (required) |
| `corrupt_output` | Processo vivo + JSON non parsabile |
| `empty_output` | Processo vivo + file vuoto (0 byte) |
| `output_error` | Processo vivo + errore lettura file |
| `degraded_output` | Processo vivo + solo output opzionali problematici |
| `no_outputs_configured` | Processo vivo + nessun output monitorato |
| `stopped` | Processo non trovato in `ps` |

### 3. Funzione `check_output_freshness(agent_name)`
Controlla ogni output configurato:
- Esistenza file
- Dimensione > 0
- Età (mtime) ≤ `max_age`
- Validità JSON (se .json)
Ritorna: `(status, details)` con elenco dettagliato per output.

### 4. Funzione `should_block_orchestrator(status)`
Blocca l'orchestratore se **qualsiasi** agente critico è in:
- `stopped`
- `missing_output`
- `corrupt_output`
- `stale_output` (nuovo)

### 5. Cooldown Riavvii (`RESTART_COOLDOWN = 600s`)
Evita riavvii ripetuti dello stesso agente entro 10 minuti.

### 6. Audit Dettagliato (`audit_status.json`)
Struttura arricchita per agente:
```json
{
  "agents": {
    "news_agent": {
      "status": "healthy",
      "outputs": [{"path": "...", "status": "healthy", "age": 45, "required": true}],
      "message": ""
    }
  },
  "critical": {"news_agent": "healthy", ...},
  "has_issue": true/false,
  "financial": {...}
}
```

## Test Eseguiti

### Unitari (test_supervisor_logic.py)
1. ✅ File fresco → HEALTHY
2. ✅ File vecchio (2min, max 60s) → STALE
3. ✅ JSON corrotto → CORRUPT
4. ✅ File vuoto (0 byte) → EMPTY
4. ✅ File mancante → MISSING

### Integrazione (test_supervisor_integration.py)
- ✅ `check_output_freshness` per tutti gli stati
- ✅ `agent_status` con mock `ps` (healthy, stale_output, stopped)
- ✅ `should_block_orchestrator`: blocca su stopped/missing/corrupt/stale
- ✅ `write_audit`: struttura corretta, `has_issue` riflette problemi

### Sintassi
- ✅ `/home/carlo/AI_Trading_Agents/venv/bin/python3 -m py_compile supervisor_agent.py`

## Problemi Residui

1. **Agenti senza output configurato**: `experience_agent` non ha output monitorati (solo logger). Stato: `no_outputs_configured`.

2. **Percorsi MT4**: `orders.json`, `account.json` usano timestamp MT4 (fuso sconosciuto). Il controllo freschezza su questi file non è implementato nel Supervisor (gestito da `check_financial_limits`).

3. **Dipendenze circolari evitate**: Il Supervisor non importa altri moduli agenti, usa solo filesystem e `ps`.

4. **Falso positivi possibili**: Se un agente scrive output ma crasha subito dopo, il file può apparire "fresco" ma l'agente è morto. Mitigato da `agent_alive()` check primario.

5. **Riavvio automatico**: Attivato per `stopped`, `missing_output`, `corrupt_output`, `stale_output` su agenti critici. Cooldown 600s previene loop.

## Stato
✅ **COMPLETATO** - Pronto per 08.06 (CR3: Gestione ordini e storico)