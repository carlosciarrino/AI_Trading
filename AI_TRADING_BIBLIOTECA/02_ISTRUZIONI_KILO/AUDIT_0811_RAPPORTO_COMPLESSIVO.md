# AUDIT 08.11 — Rapporto Complessivo Diagnostico

**Data**: 2026-12-01
**Incarico**: 08.11 — Audit diagnostico approfondito (FASE H)
**Tipo**: SOLA LETTURA + test/simulazioni isolate. Nessuna modifica al codice di produzione.
**Cartella**: `/home/carlo/Progetti/AI_Trading_candidate`

---

## 1. Sintesi dei Controlli

| Fase | Area | Esito dominante | Rapporto |
|------|------|-----------------|----------|
| A | Verifica 83 test | PASS | AUDIT_0811_VERIFICA_83_TEST.md |
| B | Race condition EA/Python | FAIL | AUDIT_0811_RACE_CONDITION_ORDERS.md |
| C | experience_agent | INCONCLUSIVE | AUDIT_0811_EXPERIENCE_AGENT.md |
| D | Discrepanza pesi | FAIL | AUDIT_0811_DISCREPANZA_PESI.md |
| E | Test individuali agenti | NOT TESTED | AUDIT_0811_TEST_INDIVIDUALI_AGENTI.md |
| F | Supervisor | FAIL | AUDIT_0811_SUPERVISOR.md |
| G | Sicurezza percorsi | PASS (con 1 FAIL) | AUDIT_0811_SICUREZZA_PERCORSI.md |

---

## 2. Conteggio Classificazioni

| Classificazione | Numero | Note |
|-----------------|--------|------|
| PASS | 20 | 83 test + sicurezza percorsi + sintassi agenti |
| FAIL | 4 | race condition, pesi, gap semantico supervisor, scrittura EA non atomica |
| NOT TESTED | 18 | agenti (11 rete + 7 locali senza test dedicato) |
| BLOCKED | 5 | compilazione MQL4, EA reale, main loop, servizi, Ollama |
| INCONCLUSIVE | 1 | "experience sempre 0.0" non riprodotto |

---

## 3. Problemi Dimostrati (FAIL)

### 3.1 Race condition EA/Python (ALTA)
- EA scrive orders.json non-atomico ogni 5s; Python scrive atomico senza lock.
- Lost update dimostrato (ordine 3 perso).
- 928/1212 letture vuote durante scrittura concorrente.
- **Prova**: diagnostica_0811/diag_race_0811.py.
- **Soluzione**: lock file o coda comandi (richiede autorizzazione + MQL4).

### 3.2 Discrepanza pesi (BASSA)
- Codice: 0.10/0.15/0.15/0.30/0.30. Doc: 0.20/0.20/0.15/0.25/0.20.
- **Prova**: orchestrator.py:392-398 vs CONTESTO.md/0802/0807.
- **Soluzione**: decisione proprietario su quale set è corretto.

### 3.3 Gap semantico Supervisor (MEDIA)
- `{} ` e "nessuna notizia" → healthy (falso PASS).
- **Prova**: test isolato §F.
- **Soluzione**: validazione semantica/schema (nuova logica, autorizzazione).

### 3.4 Scrittura EA non atomica (ALTA)
- `FILE_WRITE` truncate, no temp+rename.
- **Prova**: AI_BRIDGE_EA.mq4:77.
- **Soluzione**: scrittura atomica EA (MQL4, autorizzazione).

---

## 4. Ipotesi Ancora da Verificare

- **"experience sempre 0.0"**: INCONCLUSIVE. Dimostrato che può essere ±0.2. La traccia deriva probabilmente da dati neutri o storico statico.
- **Peso "corretto"**: non ricostruibile; serve decisione proprietario.
- **Comportamento agenti reali**: NOT TESTED (servizi non avviabili).

---

## 5. Test Non Eseguiti

- Compilazione MQL4 / EA reale (BLOCKED: richiede MT4/Wine).
- orchestrator.main() loop (BLOCKED: divieto avvio).
- Servizi/LLM reali (BLOCKED: divieto).
- Test individuali agenti (NOT TESTED: nessuno script dedicato).

---

## 6. Rischi Residui

1. Perdita/duplicazione ordini in produzione (race condition).
2. Decisioni su dati formalmente validi ma insufficienti (gap supervisor).
3. Peso experience 0.30 su dati non validati semanticamente.
4. Divergenza codice/documentazione pesi.
5. Impossibilità validare comportamento live senza MT4.

---

## 7. Priorità Consigliate

1. **ALTA** — Risolvere race condition (lock file o coda comandi).
2. **ALTA** — Rendere atomica la scrittura EA.
3. **MEDIA** — Aggiungere validazione semantica Supervisor.
4. **MEDIA** — Completare/testare agenti locali.
5. **BASSA** — Allineare documentazione pesi (decisione proprietario).

---

## 8. Modifiche che Richiedono Autorizzazione

- Implementazione lock inter-processo (orders_manager + EA).
- Scrittura atomica MQL4.
- Validazione semantica Supervisor.
- Implementazione experience_agent.
- Cambio pesi/soglie.
- Test su MT4/Wine.

**Nessuna di queste applicata in 08.11.**

---

## 9. Proposta Prossimo Incarico

**08.12 — Correzione Race Condition (su autorizzazione)**: implementare lock file separato in `orders_manager` + coordinamento EA, con test di concorrenza. Richiede modifica MQL4 e Python.

In alternativa, se non si vuole toccare MQL4: **08.12 — Validazione Semantica Supervisor** (solo Python).

---

## 10. Verifica Finale

| Controllo | Esito | Prova |
|-----------|-------|-------|
| Nessun file produzione modificato | PASS | md5 baseline invariato |
| Nessuna dir protetta aperta | PASS | nessun accesso |
| Nessun servizio avviato | PASS | nessun main/servizio |
| Nessun test ha modificato dati persistenti | PASS | nessun orders.json in candidate |
| Tutti i rapporti presenti | PASS | 8 file AUDIT_0811_* |
| Piano aggiornato coerentemente | PASS | sezione 08.11 aggiunta |
| Backup recuperabili | PASS | md5 verificati |

---

## 11. Conclusione

**08.11 COMPLETATO**. 4 problemi dimostrati (race condition, pesi, gap supervisor, scrittura EA non atomica). 1 INCONCLUSIVE (experience). 18 NOT TESTED (agenti). 5 BLOCKED (MT4/servizi). Nessuna modifica al codice. Candidata NON promossa. Sistema NON pronto per MT4 reale. Decisione finale al proprietario.

---
**Firma**: Kilo (esecutore tecnico)
**Data**: 2026-12-01