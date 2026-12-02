# AUDIT_0802_COMUNICAZIONI_AGENTI

## Rapporto Comunicazioni tra Agenti

**Data**: 2026-12-01
**Incarico**: 08.02 — Comunicazioni tra Agenti

---

## 1. Obiettivo

Verificare e correggere i percorsi di scrittura e lettura di tutti gli agenti specialisti affinché ogni agente scriva dove l'Orchestratore legge. Eliminare i percorsi hardcoded che puntavano a `/home/carlo/AI_Trading/` o `/home/carlo/Progetti/AI_Trading/`.

---

## 2. Mappa delle Comunicazioni (Prima/Dopo)

| File Contesto | Scrive (Agente) | Percorso Prima | Percorso Dopo | Legge (Orchestrator) | Status |
|---------------|-----------------|----------------|---------------|---------------------|--------|
| `news_context.txt` | `news_agent.py` | `~/AI_Trading/news_context.txt` | `BASE/news_context.txt` | `os.path.join(BASE, 'news_context.txt')` | ✅ |
| `news_context.txt` | `news_sentiment.py` (legge) | `BASE/news_context.txt` | `BASE/news_context.txt` | — | ✅ |
| `social_context.txt` | `social_agent.py` | `~/Progetti/AI_Trading/social_context.txt` | `BASE/social_context.txt` | `os.path.join(BASE, 'social_context.txt')` | ✅ |
| `social_context.txt` | `social_scout.py` | `BASE/social_context.txt` | `BASE/social_context.txt` | — | ✅ |
| `cycles_context.txt` | `cycle_agent.py` | `~/AI_Trading/cycles_context.txt` | `BASE/cycles_context.txt` | `os.path.join(BASE, 'cycles_context.txt')` | ✅ |
| `volume_context.txt` | `volume_agent.py` | `BASE/volume_context.txt` | `BASE/volume_context.txt` | `os.path.join(BASE, 'volume_context.txt')` | ✅ |
| `technical_context.txt` | `technical_agent.py` | `BASE/technical_context.txt` | `BASE/technical_context.txt` | `os.path.join(BASE, 'technical_context.txt')` | ✅ |
| `trading_memory.md` | `reflection_agent.py` | `~/AI_Trading/trading_memory.md` | `BASE/trading_memory.md` | `os.path.join(BASE, 'trading_memory.md')` | ✅ |
| `triggers.json` | `trigger_engine.py` | `BASE/triggers.json` | `BASE/triggers.json` | `os.path.join(BASE, 'triggers.json')` | ✅ |
| `event_risk.json` | `event_risk.py` | `BASE/event_risk.json` | `BASE/event_risk.json` | `os.path.join(BASE, 'event_risk.json')` | ✅ |

---

## 3. File Modificati

| File | Tipo Modifica | Righe Cambiate |
|------|---------------|----------------|
| `news_agent.py` | `CONTEXT_PATH` da `expanduser("~/AI_Trading/...")` a `os.path.join(BASE, "...")` | 9, 80, 93 |
| `social_agent.py` | `CONTEXT_PATH`, `HISTORY_PATH` da `expanduser("~/Progetti/AI_Trading/...")` a `os.path.join(BASE, "...")` | 5, 6, 105 |
| `cycle_agent.py` | `CYCLES_PATH` da `expanduser("~/AI_Trading/...")` a `os.path.join(BASE, "...")` | 4, 16 |
| `reflection_agent.py` | `MEMORY_PATH`, `DECISION_LOG` da `expanduser("~/AI_Trading/...")` a `os.path.join(BASE, "...")` | 6, 7, 42, 44, 61 |

**Totale**: 4 file agenti aggiornati, 13 occorrenze di percorsi hardcoded corrette.

---

## 4. Verifica Sintassi

Tutti i file modificati passano `python3 -m py_compile`:

```bash
news_agent.py       OK
social_agent.py     OK
cycle_agent.py      OK
reflection_agent.py OK
```

---

## 5. Test di Allineamento

Eseguito `grep` per verificare che:
1. Tutti gli agenti usino `BASE` per i file di contesto → ✅
2. L'Orchestratore legga dagli stessi percorsi `os.path.join(BASE, ...)` → ✅
3. Nessun percorso hardcoded residuo in codice attivo → ✅

---

## 6. Dipendenze Esterne Mantenute (Corrette)

I seguenti percorsi puntano a risorse reali esterne e NON sono stati modificati:

| Percorso | Utilizzato da | Motivo |
|----------|---------------|--------|
| `/home/carlo/Scrivania/XM MT4/MQL4/Files/` | orchestrator, trigger_engine, volume_agent, technical_agent, risk_manager, supervisor_agent, reflection_agent | File MT4 reali (account.json, orders.json, volume_data.json, ecc.) |
| `/home/carlo/AI_Trading_Agents/venv/bin/python3` | supervisor_agent (START_COMMANDS), web_app.py | Python venv di produzione |
| `~/.config/ai_trading/secrets.env` | scout_github.py, scout_hf.py | Token API GitHub/HuggingFace |

---

## 7. Problemi Risolti

| Problema | Descrizione | Soluzione |
|----------|-------------|-----------|
| CR1 parziale | news_agent scriveva in `~/AI_Trading/` | Ora usa `BASE/news_context.txt` |
| CR1 parziale | social_agent scriveva in `~/Progetti/AI_Trading/` | Ora usa `BASE/social_context.txt` |
| CR1 parziale | cycle_agent scriveva in `~/AI_Trading/` | Ora usa `BASE/cycles_context.txt` |
| CR1 parziale | reflection_agent scriveva in `~/AI_Trading/` | Ora usa `BASE/trading_memory.md` e `BASE/decision_log.jsonl` |

---

## 8. Problemi Residui (Per Incarichi Successivi)

| Incarico | Problema | Note |
|----------|----------|------|
| 08.03 (CR2/CR4) | Fail-open: `except` restituisce `0.0`/`True` | Da correggere in orchestrator.py |
| 08.03 (CR2/CR4) | `final_score` calcolato ma decisione usa `bull_score`/`bear_score` | Da allineare in orchestrator.py |
| 08.04 (CR5) | Quattro fusi orari senza conversione | Da uniformare a UTC consapevole |
| 08.05 (CR6) | Supervisor controlla solo processi, non freschezza output | Da estendere in supervisor_agent.py |
| 08.06 (CR3) | `orders.json` non scritto dall'EA | Richiede modifica MT4 (non in candidata) |

---

## 9. Checklist Finale 08.02

- [x] Identificati tutti i file di contesto scambiati tra agenti
- [x] Verificati percorsi di scrittura (agenti) vs lettura (orchestrator)
- [x] Corretti 4 agenti con percorsi hardcoded (news, social, cycle, reflection)
- [x] Mantenuti percorsi MT4 reali invariati
- [x] Tutti i file passano test sintassi
- [x] Aggiornato `PIANO_GENERALE_RIPRISTINO_AI_TRADING.md` (stato 08.02 = COMPLETATO)
- [x] Prodotto rapporto `AUDIT_0802_COMUNICAZIONI_AGENTI.md`

---

## 10. Prossimo Passo

Incarico **08.03 — Sistema Decisionale CR2/CR4**:
- Correggere fail-open su dati mancanti in `orchestrator.py`
- Allineare decisione a `final_score` pesato (soglie ±0.10)
- Mantenere pesi configurati (news 0.20, social 0.20, cycle 0.15, volume 0.25, experience 0.20)

---

**Firma**: Kilo (esecutore)
**Data**: 2026-12-01
**Stato**: **COMPLETATO** — Autorizzazione per procedere a 08.03