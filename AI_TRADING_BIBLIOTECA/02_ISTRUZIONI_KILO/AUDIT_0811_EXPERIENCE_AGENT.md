# AUDIT 08.11 — experience_agent

**Data**: 2026-12-01
**Incarico**: 08.11 — Audit diagnostico (FASE C)
**Tipo**: SOLA LETTURA + test isolato con dati fittizi. Nessuna logica implementata.

---

## 1. Analisi del Componente

`experience_agent.py` (15 righe):
```python
# P031-bis: experience_agent ora e' solo un logger.
# La memoria vera e' in trading_memory.md, gestita da reflection_agent.py.
EXPERIENCE_PATH = os.path.expanduser("~/AI_Trading/experiences.json")
def main():
    print("[experience] Agente avviato. Memoria in trading_memory.md ...")
    while True:
        time.sleep(3600)
```

**Conclusione**: `experience_agent` **non calcola alcuno score**. È un logger no-op per design (P031-bis). Non scrive `experiences.json`, non legge dati, non produce output.

---

## 2. Dove viene Calcolato lo Score "experience"

In `orchestrator.get_signal()` (righe 364-391):
- Legge `trading_memory.md` (gestito da `reflection_agent.py`).
- Divide per `REFLECTION:`, prende ultime 3.
- Conta parole positive/negative.
- `neg > pos` → -0.2; `pos > neg` → +0.2; altrimenti 0.0.
- Se 3 ordini buy consecutivi in perdita → -0.5.

**Lo score experience NON dipende da experience_agent.py**, ma da `trading_memory.md`.

---

## 3. Perché Risulta "Sempre 0.0" (Ipotesi da Verificare)

La traccia "experience sempre 0.0" deriva da:
1. Dati di test con `trading_memory.md` privo di parole sentimento → 0.0.
2. Storico `decision_log.jsonl` con experience fisso -0.2 (documentato in AUDIT_0730_D).
3. `experience_agent.py` no-op che non contribuisce.

**NON è dimostrato che sia "sempre 0.0"**: vedi test §5.

---

## 4. Verifica Punti Richiesti

| # | Verifica | Esito |
|---|----------|-------|
| 1 | Dove calcolato score | orchestrator.get_signal (non experience_agent) |
| 2 | Perché 0.0 | dati test neutri / storico statico |
| 3 | Funzione implementata | experience_agent: NO (logger); score: SÌ in orchestrator |
| 4 | Viene chiamata | experience_agent.main() sì (ma no-op); score experience sì |
| 5 | Riceve dati | experience_agent: NO; score: legge trading_memory.md |
| 6 | Dati elaborati correttamente | SÌ (parole sentimento) |
| 7 | Trasmesso a orchestrator | SÌ (trading_memory.md letto da get_signal) |
| 8 | Peso 0.30 usato | SÌ (weights dict riga 397) |
| 9 | Condizioni che azzerano | SÌ: memory neutra/mancante → 0.0 |
| 10 | Test specifici | NESSUNO |
| 11 | Documentazione descrive funzione non realizzata | PARZIALE (AGENTS.md/piano descrivono "esperienza" con peso, ma experience_agent non la produce) |

---

## 5. Test Isolato con Dati Fittizi

Eseguito (ambiente temporaneo):
- `trading_memory.md` con parole positive → **experience = +0.2**.
- `trading_memory.md` con parole negative → **experience = -0.2**.

**Esito**: lo score experience **NON è sempre 0.0**. Può assumere ±0.2.

---

## 6. Classificazione Causa

- **experience_agent.py**: funzione non implementata (logger no-op per design).
- **score experience in orchestrator**: implementato e collegato a trading_memory.md; NON azzerato sempre.
- **Traccia "sempre 0.0"**: INCONCLUSIVE (non riprodotta; probabilmente artefatto di dati neutri o storico).

---

## 7. Impatto sul Sistema Decisionale

- Peso 0.30 (il più alto) su un segnale che dipende da `trading_memory.md`.
- Se `trading_memory.md` è assente/neutro → experience 0.0 → riduce final_score.
- `experience_agent.py` no-op non aggiunge valore.

---

## 8. Rischio

- **Media**: peso 0.30 basato su un singolo file (trading_memory.md) gestito da reflection_agent; se reflection non gira, experience=0.0.
- Nessun rischio di errore, ma segnale potenzialmente poco affidabile.

---

## 9. Soluzioni Possibili (NON applicate)

1. Implementare experience_agent per leggere trading_memory.md e scrivere un context file (nuova logica → autorizzazione).
2. Documentare che experience deriva da reflection_agent (solo doc).
3. Ridurre peso experience (cambio strategia → autorizzazione).

---

## 10. Autorizzazioni Necessarie

- Implementazione experience_agent: SÌ (nuova funzionalità).
- Cambio peso: SÌ (strategia).
- Solo documentazione: nessuna.

---
**Firma**: Kilo (esecutore tecnico)