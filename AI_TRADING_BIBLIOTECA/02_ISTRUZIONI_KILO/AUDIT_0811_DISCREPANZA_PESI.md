# AUDIT 08.11 — Discrepanza dei Pesi

**Data**: 2026-12-01
**Incarico**: 08.11 — Audit diagnostico (FASE D)
**Tipo**: SOLA LETTURA. Nessun peso modificato.

---

## 1. Situazione Effettiva

I pesi sono **hardcoded** in `orchestrator.get_signal()` (righe 392-398), NON caricati da config:
```python
weights = {
    'news': 0.1,
    'social': 0.15,
    'cycle': 0.15,
    'volume': 0.30,
    'experience': 0.30,
}
```
Somma = 1.0. `load_config()` carica `config.json` ma NON viene usato per i pesi.

---

## 2. Tabella Discrepanza

| Componente | Peso nel codice | Peso nella documentazione | Utilizzato realmente | Discrepanza |
|------------|-----------------|---------------------------|----------------------|-------------|
| news | 0.10 | 0.20 (CONTESTO.md, AUDIT_0802, 0807) | SÌ (0.10) | SÌ |
| social | 0.15 | 0.20 | SÌ (0.15) | SÌ |
| cycle | 0.15 | 0.15 | SÌ (0.15) | NO |
| volume | 0.30 | 0.25 | SÌ (0.30) | SÌ |
| experience | 0.30 | 0.20 | SÌ (0.30) | SÌ |
| **Somma** | **1.00** | **1.00** | — | — |

---

## 3. Fonti

| Fonte | Valori |
|-------|--------|
| `orchestrator.py:392-398` (codice) | 0.10 / 0.15 / 0.15 / 0.30 / 0.30 |
| `CONTESTO.md` sez 3b | 0.20 / 0.20 / 0.15 / 0.25 / 0.20 |
| `AUDIT_0802_COMUNICAZIONI_AGENTI.md:120` | 0.20 / 0.20 / 0.15 / 0.25 / 0.20 |
| `AUDIT_0807_INTEGRAZIONE_COMPONENTI.md:70` | 0.20 / 0.20 / 0.15 / 0.25 / 0.20 |
| `AUDIT_0730_D:66-70` (codice) | 0.10 / 0.15 / 0.15 / 0.30 / 0.30 |
| `AUDIT_0731:84` (codice) | 0.10 / 0.15 / 0.15 / 0.30 / 0.30 |

**Il codice usa 0.10/0.15/0.15/0.30/0.30. La documentazione (CONTESTO.md, 0802, 0807) riporta 0.20/0.20/0.15/0.25/0.20.**

---

## 4. Verifiche

| # | Verifica | Esito |
|---|----------|-------|
| 1 | Valore caricato in esecuzione | 0.10/0.15/0.15/0.30/0.30 (hardcoded) |
| 2 | Valori predefiniti | SÌ (hardcoded, no config) |
| 3 | Config sovrascrive | NO (get_signal non legge config per pesi) |
| 4 | Pesi inutilizzati | NESSUNO (tutti usati nel calcolo) |
| 5 | Somma coerente | SÌ (1.0 in codice e doc) |
| 6 | experience 0.0 altera risultato | SÌ (vedi AUDIT_0811_EXPERIENCE_AGENT) |
| 7 | Rapporti con valori diversi | SÌ (0807/0802 usano valori doc, non codice) |

---

## 5. Conseguenza

- La decisione reale usa i pesi **codice** (0.10/0.15/0.15/0.30/0.30).
- I rapporti 0802/0807 descrivono i pesi **documentazione** (0.20/0.20/0.15/0.25/0.20), NON quelli effettivi.
- Non è verificabile quale set sia "corretto": serve decisione del proprietario.

---

## 6. Classificazione

- **Gravità**: BASSA (solo documentazione; codice coerente e funzionante).
- **Stato**: FAIL (discrepanza dimostrata).
- **Prove**: grep codice vs CONTESTO.md/0802/0807.
- **Decisione originale**: NON ricostruibile dai documenti (contraddizione storica).
- **Autorizzazione necessaria**: SÌ per allineare (decidere quale set è corretto).

**Non cambiato alcun peso. Non deciso autonomamente quale valore sia corretto.**

---
**Firma**: Kilo (esecutore tecnico)