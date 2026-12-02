# AUDIT 08.11 — Supervisor Agent

**Data**: 2026-12-01
**Incarico**: 08.11 — Audit diagnostico (FASE F)
**Tipo**: SOLA LETTURA + simulazione isolata. Nessun processo/servizio avviato.

---

## 1. Verifiche Eseguite

| # | Verifica | Esito | Prova |
|---|----------|-------|-------|
| 1 | Riconoscimento file mancanti | PASS | SA_fresh_missing (0808) |
| 2 | Riconoscimento output obsoleti | PASS | SA_fresh_stale (0808) |
| 3 | Riconoscimento output corrotti | PASS | SA_fresh_corrupt (0808) |
| 4 | Riconoscimento output vuoti | PASS | SA_fresh_empty (0808) |
| 5 | Riconoscimento errori | PASS | ramo "error" in check_output_freshness |
| 6 | Gestione agenti critici | PASS | CRITICAL list, should_block_orchestrator |
| 7 | Cooldown riavvii | PASS | RESTART_COOLDOWN=600s, can_restart() |
| 8 | Blocco orchestrator | PASS | kill_orchestrator() su limiti finanziari |
| 9 | Output valido vs semanticamente insufficiente | **FAIL** | vedi §2 |
| 10 | Possibilità falsi PASS | **FAIL** | vedi §2 |

---

## 2. Gap Semantico Dimostrato

Test isolato (diagnostica):
- `triggers.json` con contenuto `{}` (JSON valido, nessun `trade_allowed`) → status **healthy**.
- `news_context.txt` con "nessuna notizia" (semanticamente vuoto) → status **healthy**.

**Il Supervisor controlla SOLO la validità FORMALE** (presenza, dimensione, età, parsing JSON), **NON la qualità SEMANTICA** del contenuto.

---

## 3. Possibilità di Falsi PASS

Un agente può scrivere:
- JSON valido ma privo di campi attesi (`{}`).
- File di testo non vuoto ma senza segnale reale ("nessuna notizia").
- Output con mtime fresco ma contenuto stale/duplicato.

In tutti questi casi `check_output_freshness` ritorna `healthy` → **falso PASS**.

---

## 4. Cosa Controlla vs Cosa NON Controlla

| Controlla | NON Controlla |
|-----------|---------------|
| Presenza file | Significato contenuto |
| Dimensione (zero) | Campi attesi (es. trade_allowed) |
| Età (mtime) | Coerenza semantica |
| Parsing JSON | Valori validi nel range |
| — | Correttezza logica segnale |

---

## 5. Classificazione

- **Gravità**: MEDIA.
- **Stato**: FAIL (gap semantico + falsi PASS dimostrati).
- **Prove**: test isolato §2.
- **Impatto**: agenti con output formalmente valido ma insufficiente non vengono rilevati → orchestratore può procedere con dati inaffidabili.
- **Rischio**: decisioni su dati incompleti senza allarme.

---

## 6. Soluzioni Possibili (NON applicate)

1. Aggiungere validazione semantica per tipo di output (campi attesi, range valori).
2. Schema validation (es. JSON Schema per triggers.json).
3. Controllo contenuto minimo (es. news deve contenere "sentiment:").

**Richiede nuova logica → autorizzazione. Non applicata in 08.11.**

---

## 7. Nota su Controlli Formali

I controlli formalI (presenza, età, corruzione, vuoto) sono **PASS** e testati (0808 SA_fresh_*). Il gap è solo sulla qualità semantica.

---
**Firma**: Kilo (esecutore tecnico)