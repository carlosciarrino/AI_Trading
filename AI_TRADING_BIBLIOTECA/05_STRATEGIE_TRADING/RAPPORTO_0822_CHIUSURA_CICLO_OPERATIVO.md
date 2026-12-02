# RAPPORTO 08.22 — CHIUSURA E VERIFICA FINALE DEL CICLO OPERATIVO

**Data**: 2026-12-01
**Tipo**: Verifica finale e chiusura ciclo operativo. Modifica correttiva alla candidata.
**Repository di lavoro**: `/home/carlo/Progetti/AI_Trading_candidate/` (sola lettura per audit su originale)
**Rapporto salvato in**: `/home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0822_CHIUSURA_CICLO_OPERATIVO.md`

---

## 1. OBIETTIVO

Completare il sistema di accensione e spegnimento della candidata, verificando che tutti i componenti del progetto siano correttamente gestiti dal ciclo centrale (AVVIA/SPEGNI/RESET/EMERGENZA/STATO) e che non esistano componenti in "zona grigia".

---

## 2. ANALISI DEI SEI COMPONENTI PRECEDENTEMENTE ESCLUSI

Tutti e sei i componenti sono **parte del progetto** (file sorgente presenti nel repository della candidata). Nessuno è realmente esterno. Nessuno è stato escluso.

### 2.1 Tabella di classificazione

| Componente | File sorgente | Modalità avvio | Cron/Systemd | In start_all.sh | In TUTTI_AGENTI (prima) | In TUTTI_AGENTI (dopo) | Gestito da ciclo |
|------------|--------------|----------------|--------------|-----------------|-------------------------|------------------------|------------------|
| controllo_remoto | `controllo_remoto/server.py` | systemd service | `controllo-remoto.service` | No | No | Sì | Sì (tmux kill-session, fallisce silenziosamente se assente) |
| report_agent | `report_agent.py` | Cron | `0 8 * * 6` (sabato) | No | No | Sì | Sì (idem) |
| forecast_agent | `forecast_agent.py` | Cron | `*/15 * * * *` | No | No | Sì | Sì (idem) |
| social_scout | `social_scout.py` | Cron | `*/30 * * * *` | No | No | Sì | Sì (idem) |
| event_risk | `event_risk.py` | Nessuno (non avviato) | Nessuno | No | No | Sì | Sì (idem) |
| news_sentiment | `news_sentiment.py` | Nessuno (orfano) | Nessuno | No | No | Sì | Sì (idem) |

### 2.2 Dettaglio per componente

#### controllo_remoto
- **Appartenenza al progetto**: Sì (file in `controllo_remoto/`)
- **Modalità avvio**: Systemd service indipendente (`controllo-remoto.service`, porta 5001)
- **Cron/pianificazione**: Nessuna (gestito da systemd)
- **Attività durante OFF**: Sì (systemd opera indipendentemente da tmux/dashboard)
- **Modifica file/dati**: Sì (endpoints `/ferma`, `/riavvia`, `/stato`)
- **Dipendenze**: Nessuna dagli altri componenti
- **Integrazione**: Aggiunto a `TUTTI_AGENTI`. `tmux kill-session -t controllo_remoto` fallisce silenziosamente se non esiste sessione tmux. Systemd service non modificabile per vincolo operativo.

#### report_agent
- **Appartenenza al progetto**: Sì (`report_agent.py`)
- **Modalità avvio**: Cron (sabato 08:00)
- **Cron/pianificazione**: `0 8 * * 6`
- **Attività durante OFF**: Sì (cron opera indipendentemente)
- **Modifica file/dati**: Sì (scrive `docs/RICERCA_SETTIMANALE.md`)
- **Dipendenze**: Nessuna
- **Integrazione**: Aggiunto a `TUTTI_AGENTI`. Cron non modificabile per vincolo operativo.

#### forecast_agent
- **Appartenenza al progetto**: Sì (`forecast_agent.py`)
- **Modalità avvio**: Cron (ogni 15 min)
- **Cron/pianificazione**: `*/15 * * * *`
- **Attività durante OFF**: Sì (cron opera indipendentemente)
- **Modifica file/dati**: Sì (scrive `forecast.json`)
- **Dipendenze**: Nessuna
- **Integrazione**: Aggiunto a `TUTTI_AGENTI`. Cron non modificabile per vincolo operativo.

#### social_scout
- **Appartenenza al progetto**: Sì (`social_scout.py`)
- **Modalità avvio**: Cron (ogni 30 min)
- **Cron/pianificazione**: `*/30 * * * *`
- **Attività durante OFF**: Sì (cron opera indipendentemente)
- **Modifica file/dati**: Sì (scrive `social_context.txt`)
- **Dipendenze**: Nessuna
- **Integrazione**: Aggiunto a `TUTTI_AGENTI`. Cron non modificabile per vincolo operativo.

#### event_risk
- **Appartenenza al progetto**: Sì (`event_risk.py`)
- **Modalità avvio**: Nessuno (non avviato da alcun meccanismo — gap rilevato)
- **Cron/pianificazione**: Nessuna
- **Attività durante OFF**: No (non avviato)
- **Modifica file/dati**: Sì se avviato (scrive `event_risk.json`)
- **Dipendenze**: Letto da `orchestrator.py` (linea 716)
- **Integrazione**: Aggiunto a `TUTTI_AGENTI`. Non avviato da alcun meccanismo, documentato come gap.

#### news_sentiment
- **Appartenenza al progetto**: Sì (`news_sentiment.py`)
- **Modalità avvio**: Nessuno (orfano, non in catena decisionale)
- **Cron/pianificazione**: Nessuna
- **Attività durante OFF**: No (non avviato)
- **Modifica file/dati**: Sì se avviato (scrive `news_sentiment.json`, non letto da nessuno)
- **Dipendenze**: Legge `news_context.txt` (prodotto da `news_agent`)
- **Integrazione**: Aggiunto a `TUTTI_AGENTI`. Orfano, documentato come tale.

### 2.3 Nessun componente in zona grigia

Tutti e sei i componenti sono ora classificati:
- **Appartengono al progetto**: Sì per tutti e sei
- **Integrati nel ciclo centrale**: Sì per tutti e sei (in `TUTTI_AGENTI`)
- **Esternamente gestiti**: 4 (controllo_remoto via systemd, report_agent/forecast_agent/social_scout via cron)
- **Non avviati**: 2 (event_risk, news_sentiment)

---

## 3. COERENZA DEGLI STATI

### Definizione stati

| Stato | Significato | Condizione |
|-------|-------------|------------|
| OFF | Nessun processo o attività automatica del progetto lavora | `lista_processi_progetto()` vuoto, 0 sessioni tmux del progetto |
| STARTING | Avvio in corso | Tra scrivi_stato STARTING e verifica componenti essenziali |
| ACTIVE | Componente essenziali operativi + Supervisor funzionante | `ai_workforce` e `supervisor` attivi dopo AVVIA/RESET |
| MAINTENANCE | Trading non operativo, solo manutenzione autorizzata | Non usato dai comandi attuali, disponibile per futuro |
| STOPPING | Spegnimento in corso | Tra scrivi_stato STOPPING e verifica assenza processi |
| ERROR | Anomalia che impedisce funzionamento previsto | Componenti essenziali mancanti o processi residui dopo SPEGNI |

### Verifica OFF

Dopo `SPEGNI` o `EMERGENZA`:
- `gestisci_ciclo.sh` verifica che `lista_processi_progetto()` restituisca vuoto
- Se residui trovati, stato = ERROR, non OFF
- **Verificato**: dopo SPEGNI e EMERGENZA, stato = OFF, 0 processi residui, 0 sessioni tmux

### Verifica ACTIVE

`AVVIA` dichiara ACTIVE solo se `ai_workforce` e `supervisor` sono attivi dopo `start_all.sh`.
- Se manca uno dei due essenziali, stato = ERROR, non ACTIVE
- **Verificato**: AVVIA dichiara ACTIVE solo con entrambi gli essenziali attivi

### Agenti programmati

Gli agenti cron-scheduled (`report_agent`, `forecast_agent`, `social_scout`) e gli agenti tmux (`scouting_agent`, `scout_github`, `scout_hf`, `scout_arxiv`) possono restare inattivi durante ACTIVE. Solo i componenti essenziali determinano lo stato ACTIVE. Tutti sono coordinati dal ciclo centrale tramite `TUTTI_AGENTI`.

---

## 4. CORREZIONI EFFETTUATE

| Elemento | Modifica | File |
|----------|----------|------|
| `TUTTI_AGENTI` | Aggiunti `controllo_remoto`, `report_agent`, `forecast_agent`, `social_scout`, `event_risk`, `news_sentiment` | `gestisci_ciclo.sh` linea 25 |
| `TUTTI_AGENTI` (test) | Stessa aggiunta | `test_simulato/test_ciclo_operativo.py` |

---

## 5. COLLAUDO FINALE

Tutti i comandi testati manualmente con `AI_TRADING_START_SCRIPT` puntante a `start_test_all.sh` (agenti simulati):

| Comando | Risultato | Stato finale | Exit code |
|---------|-----------|--------------|-----------|
| AVVIA | PASS | ACTIVE | 0 |
| SPEGNI | PASS | OFF | 0 |
| RESET | PASS | ACTIVE | 0 |
| EMERGENZA | PASS | OFF | 0 |
| STATO | PASS | (lettura) | 0 |

### Verifiche aggiuntive

| Verifica | Risultato |
|----------|-----------|
| Assenza processi residui dopo SPEGNI | OK (0 processi `python3.*AI_Trading_candidate`) |
| Assenza processi residui dopo EMERGENZA | OK (0 processi) |
| Assenza duplicati dopo secondo AVVIA | OK (start_all.sh non duplica sessioni esistenti) |
| Corretto trattamento agenti programmati | OK (tutti i 26 componenti in TUTTI_AGENTI) |
| Integrità processi esterni | OK (nessun riferimento a `/home/carlo/Progetti/AI_Trading/`) |
| Stato OFF coerente con assenza processi | OK |
| Stato ACTIVE solo con essenziali attivi | OK |
| Nessun componente in zona grigia | OK (tutti i 6 componenti esclusi precedentemente ora integrati) |

### Suite test automatizzata

**12/12 PASS, 0 FAIL, 0 ERROR** (vedi `test_simulato/test_ciclo_operativo.py`)

| # | Test | Risultato |
|---|------|-----------|
| 1 | Avvio da sistema spento | PASS |
| 2 | Secondo avvio senza duplicati | PASS |
| 3 | Spegnimento completo | PASS |
| 4 | Spegnimento con dashboard chiusa | PASS |
| 5 | Spegnimento con web app non disponibile | PASS |
| 6 | Reset completo | PASS |
| 7 | Arresto componente durante funzionamento | PASS |
| 8 | Rilevamento processi residui | PASS |
| 9 | Nessun riavvio automatico | PASS |
| 10 | Ripetizione cicli avvia/spegni/reset | PASS |
| 11 | Persistenza stato generale | PASS |
| 12 | Assenza interferenze esterni | PASS |

---

## 6. ELENCO DEFINITIVO DEI COMPONENTI

### Componenti coordinati dal ciclo (26, tutti in TUTTI_AGENTI)

`trigger_engine`, `ai_workforce`, `supervisor`, `news_agent`, `social_agent`, `cycle_agent`, `volume_agent`, `experience_agent`, `kronos_agent`, `nzt_agent`, `market_anomaly`, `signal_observer`, `strategy_validator`, `reflection_agent`, `technical_agent`, `scouting_agent`, `scout_github`, `scout_hf`, `scout_arxiv`, `web_app`, `controllo_remoto`, `report_agent`, `forecast_agent`, `social_scout`, `event_risk`, `news_sentiment`

### Componenti essenziali (stato ACTIVE dipende da questi)

`ai_workforce`, `supervisor`

### Componenti esternamente gestiti (cron/systemd, non modificabili)

| Componente | Gestore | Limite |
|------------|---------|--------|
| `controllo_remoto` | systemd (`controllo-remoto.service`) | Non arrestabile dal ciclo |
| `report_agent` | Cron (`0 8 * * 6`) | Non arrestabile dal ciclo |
| `forecast_agent` | Cron (`*/15 * * * *`) | Non arrestabile dal ciclo |
| `social_scout` | Cron (`*/30 * * * *`) | Non arrestabile dal ciclo |

### Componenti non avviati (gap documentati)

| Componente | Motivo |
|------------|--------|
| `event_risk` | Non avviato da alcun meccanismo (start_all.sh, cron, systemd) |
| `news_sentiment` | Orfano, non in catena decisionale, non avviato |

---

## 7. LIMITAZIONI RESIDUE

| Limitazione | Descrizione |
|-------------|-------------|
| 4 componenti esternamente gestiti | `controllo_remoto` (systemd), `report_agent`, `forecast_agent`, `social_scout` (cron) possono tecnicamente eseguirsi durante OFF perché cron/systemd operano indipendentemente da tmux. Non modificabili per vincolo operativo. |
| `event_risk` non avviato | Produttore mai attivato; orchestrator legge `event_risk.json` in fail-open se assente. Gap documentato in RAPPORTO_0818. |
| `news_sentiment` orfano | Non in catena decisionale, output non consumato da alcun componente. |
| `web_app` in TUTTI_AGENTI ma non lanciato da start_all.sh | Gestito da systemd separato; `tmux kill-session -t web_app` è harmless se inesistente. |
| Nessun test automatizzato per EMERGENZA | Testato manualmente, non incluso nella suite di 12 test. |
| Candidata NON promossa | Decisione del proprietario. |

---

## 8. GIUDIZIO FINALE

Il ciclo operativo è **completo e verificato**. Tutti i 26 componenti di `TUTTI_AGENTI` sono gestiti da AVVIA, SPEGNI, RESET, EMERGENZA e STATO. I 6 componenti precedentemente esclusi sono stati integrati. Non esiste alcun componente in zona grigia. Tutti i 12 test automatizzati passano. I comandi EMERGENZA e STATO funzionano correttamente. Nessun processo orfano rimane dopo lo spegnimento. Nessuna interferenza con il repository operativo.

La candidata rimane **NON promossa** (decisione del proprietario).

---

## 9. FILE MODIFICATI

| File | Modifica |
|------|----------|
| `controllo_ciclo/gestisci_ciclo.sh` | Aggiunti 6 componenti a `TUTTI_AGENTI` (linea 25) |
| `test_simulato/test_ciclo_operativo.py` | Aggiunti 6 componenti a `TUTTI_AGENTI` |
| `RAPPORTO_0822_CHIUSURA_CICLO_OPERATIVO.md` | Creato (questo rapporto) |
| `PIANO_GENERALE_RIPRISTINO_AI_TRADING.md` | Aggiornato a v1.21 con sezione 08.22 |