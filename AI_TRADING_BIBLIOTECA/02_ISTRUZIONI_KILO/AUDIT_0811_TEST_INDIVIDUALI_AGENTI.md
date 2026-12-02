# AUDIT 08.11 — Test Individuali degli Agenti

**Data**: 2026-12-01
**Incarico**: 08.11 — Audit diagnostico (FASE E)
**Tipo**: SOLA LETTURA + py_compile. Nessun agente LLM/servizio avviato.

---

## 1. Matrice Agenti

| Agente | File | Funzione | Input | Output | Dipendenze | Test individuali | Eseguibile in sim | Risultato | Copertura mancante |
|--------|------|----------|-------|--------|------------|------------------|-------------------|-----------|--------------------|
| news_agent | news_agent.py | sentiment news | RSS investing.com | news_context.txt | RETE (RSS) | NESSUNO | NO | NOT TESTED | test con RSS mock |
| social_agent | social_agent.py | sentiment social | Google News RSS | social_context.txt | RETE (RSS) | NESSUNO | NO | NOT TESTED | test con RSS mock |
| cycle_agent | cycle_agent.py | stagionalità | yfinance 5y | cycles_context.txt | RETE (yfinance) | NESSUNO | NO | NOT TESTED | test con dati mock |
| volume_agent | volume_agent.py | divergenza volume | volume_data.json (MT4) | volume_context.txt | locale (file MT4) | NESSUNO | PARZIALE | NOT TESTED | test con file fittizio |
| technical_agent | technical_agent.py | EMA/RSI/ADX | yfinance + volume_data | technical_context.txt | RETE (yfinance) | NESSUNO | NO | NOT TESTED | test con dati mock |
| forecast_agent | forecast_agent.py | TimesFM | yfinance | forecast.json | RETE (yfinance) | NESSUNO | NO | NOT TESTED | test con dati mock |
| kronos_agent | kronos_agent.py | previsioni | requests | /tmp/kronos_score.txt | RETE | NESSUNO | NO | NOT TESTED | test con mock |
| market_anomaly_agent | market_anomaly_agent.py | anomalie | locale | report_anomalie.txt | locale | NESSUNO | SÌ (import) | NOT TESTED | test funzione |
| signal_observer_agent | signal_observer_agent.py | osservatore | locale | signals/verified_signals.json | locale | NESSUNO | SÌ (import) | NOT TESTED | test funzione |
| report_agent | report_agent.py | report | locale | docs/RICERCA_SETTIMANALE.md | locale | NESSUNO | SÌ (import) | NOT TESTED | test funzione |
| strategy_validator | strategy_validator.py | validazione | locale | strategie_valide.json | locale | NESSUNO | SÌ (import) | NOT TESTED | test funzione |
| nzt_agent | nzt_agent.py | budget rischio | BASE/data/orders.json | /tmp/nzt_score.txt | locale | NESSUNO | SÌ (import) | NOT TESTED | test funzione |
| experience_agent | experience_agent.py | logger no-op | nessuno | nessuno | nessuno | NESSUNO | SÌ (import) | NOT TESTED | (no-op per design) |
| reflection_agent | reflection_agent.py | memoria | decision_log + orders + Ollama | trading_memory.md | RETE (Ollama) | NESSUNO | NO | NOT TESTED | test con Ollama mock |
| scouting_agent | scouting_agent.py | ricerca | GitHub/HF/arxiv | docs/NOVITA_ESTERNE.md | RETE | NESSUNO | NO | NOT TESTED | test con mock |
| scout_github | scout_github.py | scout | GitHub API | docs/SCOUT_GITHUB.md | RETE | NESSUNO | NO | NOT TESTED | test con mock |
| scout_arxiv | scout_arxiv.py | scout | arxiv API | docs/SCOUT_ARXIV.md | RETE | NESSUNO | NO | NOT TESTED | test con mock |
| scout_hf | scout_hf.py | scout | HF API | docs/SCOUT_HF.md | RETE | NESSUNO | NO | NOT TESTED | test con mock |
| event_risk | event_risk.py | rischio eventi | calendar XML | event_risk.json | RETE | NESSUNO | NO | NOT TESTED | test con mock |

---

## 2. Verifiche Eseguite

| # | Verifica | Esito |
|---|----------|-------|
| 1 | Import e sintassi | PASS (py_compile tutti) |
| 2 | Input/output | DOCUMENTATO (tabella sopra) |
| 3 | Gestione errori | NOT TESTED (no test individuali) |
| 4 | Dati mancanti | NOT TESTED |
| 5 | Output vuoti/corrotti | NOT TESTED |
| 6 | Percorsi hardcoded | RILEVATO (vedi §3) |
| 7 | Rispettano AI_TRADING_BASE | PARZIALE (12/19 SÌ) |
| 8 | Non scrivono fuori candidata | PASS (nessuna scrittura in test) |
| 9 | Dipendenze servizi esterni | 11/19 agenti dipendono da RETE |
| 10 | Test individuali isolati | NESSUNO eseguito (no script dedicati) |

---

## 3. Percorsi Hardcoded Rilevati

| Agente | Percorso hardcoded | Tipo |
|--------|--------------------|------|
| technical_agent:16 | `/home/carlo/Scrivania/XM MT4/MQL4/Files/volume_data.json` | LETTURA MT4 |
| volume_agent:6 | `/home/carlo/Scrivania/XM MT4/MQL4/Files/volume_data.json` | LETTURA MT4 |
| supervisor_agent:19,29 | MT4 account.json, orders.json | LETTURA MT4 |
| reflection_agent:129 | MT4 orders.json | LETTURA MT4 |
| orchestrator:14,16,17 | MT4 orders/account/sl_commands | LETTURA MT4 |
| risk_manager:8,9 | MT4 account/orders | LETTURA MT4 |
| nzt_agent:9 | `BASE/data/orders.json` | PERCORSO DIVERSO |
| kronos_agent:8 | `BASE/data/orders.json` | PERCORSO DIVERSO |

**Nota**: I percorsi MT4 sono letture di dati broker (non scritture). In isolamento sono patchati. `nzt_agent` e `kronos_agent` leggono un orders.json DIVERSO dagli altri (incoerenza CR1 residua).

---

## 4. Classificazione

- **Agenti con dipendenza RETE (11)**: NOT TESTED (richiedono servizi esterni, divieto avvio).
- **Agenti locali (8)**: import OK (PASS sintassi), ma comportamento NON TESTED (nessuno script individuale).
- **experience_agent**: no-op per design.
- **Copertura individuale**: 0/19 agenti con test dedicato.

---

## 5. Conclusione FASE E

**NOT TESTED** per la maggior parte degli agenti. Solo sintassi/import verificato (PASS). Nessun test individuale eseguito per gli agenti locali (nessuno script esistente) e per quelli di rete (servizi non avviabili). Percorsi hardcoded MT4 documentati. Incoerenza path nzt/kronos segnalata.

**Nessun agente LLM/servizio avviato. Nessuna logica creata.**

---
**Firma**: Kilo (esecutore tecnico)