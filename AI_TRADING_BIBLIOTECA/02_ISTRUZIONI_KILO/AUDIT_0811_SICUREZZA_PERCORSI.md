# AUDIT 08.11 — Sicurezza e Percorsi

**Data**: 2026-12-01
**Incarico**: 08.11 — Audit diagnostico (FASE G)
**Tipo**: SOLA LETTURA + analisi statica. Nessun accesso a directory protette.

---

## 1. Utilizzo di AI_TRADING_BASE

| Componente | Usa AI_TRADING_BASE | Default |
|------------|---------------------|---------|
| orchestrator.py | SÌ | candidate |
| trigger_engine.py | SÌ | candidate |
| supervisor_agent.py | SÌ | candidate |
| risk_manager.py | SÌ | candidate |
| technical_agent.py | SÌ | candidate |
| volume_agent.py | SÌ | candidate |
| news_agent.py | SÌ | candidate |
| social_agent.py | SÌ | candidate |
| cycle_agent.py | SÌ | candidate |
| forecast_agent.py | SÌ | candidate |
| kronos_agent.py | SÌ | candidate |
| market_anomaly_agent.py | SÌ | candidate |
| reflection_agent.py | SÌ | candidate |
| nzt_agent.py | SÌ | candidate |
| scouting_agent.py | SÌ | candidate |
| signal_observer_agent.py | SÌ | candidate |
| report_agent.py | SÌ | candidate |

**PASS**: tutti i 17 componenti principali usano `AI_TRADING_BASE` con default candidate.

---

## 2. Percorsi Hardcoded (MT4 reali)

| Componente | Riga | Percorso | Tipo |
|------------|------|----------|------|
| orchestrator.py | 11-17 | `~/Scrivania/XM MT4/MQL4/Files/*` | LETTURA |
| risk_manager.py | 8,9 | MT4 account.json, orders.json | LETTURA |
| supervisor_agent.py | 19,29 | MT4 account.json, orders.json | LETTURA |
| reflection_agent.py | 129 | MT4 orders.json | LETTURA |
| technical_agent.py | 16 | MT4 volume_data.json | LETTURA |
| volume_agent.py | 6 | MT4 volume_data.json | LETTURA |
| trigger_engine.py | 24 | MT4 volume_data.json (env TRIGGER_VOLUME_JSON) | LETTURA |

**Nessuna SCRITTURA verso MT4** rilevata nel codice Python (le scritture MT4 sono solo nell'EA `.mq4`).

---

## 3. Scritture Fuori Candidata

- **Python**: nessuna scrittura fuori da `AI_TRADING_BASE` rilevata (eccetto `/tmp/*` per nzt/kronos score, consentito).
- **EA (.mq4)**: scrive in MT4 Files (account.json, orders.json) — è il comportamento previsto dell'EA, non un test.

---

## 4. Accesso a Directory Non Autorizzate

- **Nessun accesso** a `/home/carlo/AI_Trading`, `AI_Trading_sandbox`, `/home/carlo/Scrivania/XM MT4/` durante 08.11.
- Riferimenti statici a tali percorsi presenti nel codice (letture MT4) documentati, non aperti.

---

## 5. Gestione File Temporanei

- `orders_manager`: tempfile + `os.replace` (atomico), cleanup in caso di errore.
- Test: `tempfile.mkdtemp` in `/tmp`, nessun residuo in candidate.
- **PASS**: nessun `.tmp` residuo post-test.

---

## 6. Backup e Ripristino

- Backup `.pre_*` creati per AGENTS.md e PIANO (08.10).
- MD5 verificati.
- **PASS**.

---

## 7. Scrittura Atomica

- `orders_manager.write_orders`: atomica (temp+rename).
- EA `UpdateOrdersFile`: NON atomica (`FILE_WRITE` truncate).
- **FAIL** per EA (vedi AUDIT_0811_RACE_CONDITION_ORDERS).

---

## 8. Gestione Errori

- `orders_manager`: try/except, recovery file corrotto → lista vuota.
- `orchestrator`/`risk_manager`/`supervisor`: try/except con fallback.
- **PASS** (fail-closed dove previsto, CR2).

---

## 9. Separazione Simulazione/Produzione

- Test usano `AI_TRADING_BASE` temporaneo + patch path.
- Nessun test scrive in candidate.
- **PASS**.

---

## 10. Guardia Percorsi (trigger_engine._guard_base)

- Rifiuta BASE che punta all'originale.
- Rifiuta BASE fuori Sandbox/candidate.
- **PASS** (TE_guard_orig_rifiuta, SEC_guard_orig).

---

## 11. Classificazione

| # | Controllo | Esito |
|---|-----------|-------|
| 1 | AI_TRADING_BASE usato | PASS |
| 2 | Hardcoded MT4 (solo lettura) | PASS (documentato) |
| 3 | Scritture fuori candidata | PASS |
| 4 | Accesso dir protette | PASS (nessuno) |
| 5 | File temporanei | PASS |
| 6 | Backup | PASS |
| 7 | Scrittura atomica | FAIL (EA non atomica) |
| 8 | Gestione errori | PASS |
| 9 | Separazione sim/prod | PASS |
| 10 | Guardia percorsi | PASS |

---

## 12. Conclusione FASE G

**PASS** sulla sicurezza percorsi Python (AI_TRADING_BASE, guardia, no scritture fuori candidata, no accesso protette). **FAIL** sulla scrittura atomica EA (non atomica, race condition). Nessuna directory protetta aperta.

---
**Firma**: Kilo (esecutore tecnico)