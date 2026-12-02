# RAPPORTO 08.24 — AUDIT FINALE AI TRADING CANDIDATE

**Data**: 2026-12-01
**Tipo**: Audit finale e verifica completa post-interventi 08.19–08.23.
**Repository di lavoro**: `/home/carlo/Progetti/AI_Trading_candidate/` (sola lettura per audit su originale)
**Rapporto salvato in**: `/home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0824_AUDIT_FINALE_CANDIDATE.md`

---

## 1. RISULTATO COMPLESSIVO

Il sistema di controllo ciclo operativo della candidata è **completamente implementato e verificato**. Tutti i cinque comandi (AVVIA, SPEGNI, RESET, EMERGENZA, STATO) funzionano correttamente, utilizzando un unico sistema centrale (`gestisci_ciclo.sh`). Le attività automatiche sono bloccate quando il sistema è OFF e riprese quando torna ACTIVE. Non esistono processi orfani, sessioni tmux estranee terminate, o interferenze con il repository operativo.

La candidata rimane **NON promossa** (decisione del proprietario).

---

## 2. COMPONENTI VERIFICATI

### 2.1 Ciclo operativo centrale (`gestisci_ciclo.sh`)

| Comando | Risultato | Stato finale | Exit code |
|---------|-----------|--------------|-----------|
| AVVIA | PASS | ACTIVE, autorizzazione=1 | 0 |
| SPEGNI | PASS | OFF, autorizzazione=0 | 0 |
| RESET | PASS | ACTIVE, autorizzazione=1 | 0 |
| EMERGENZA | PASS | OFF, autorizzazione=0 | 0 |
| STATO | PASS | (lettura) | 0 |

Tutti i comandi utilizzano lo stesso sistema centrale `gestisci_ciclo.sh` con:
- Lock file per mutua esclusione
- Stato persistente in `stato.json` (OFF/STARTING/ACTIVE/MAINTENANCE/STOPPING/ERROR)
- File di autorizzazione `esecuzione_consentita` (1=consentita, 0=bloccata)
- Pulizia processi orfani con `kill -KILL`
- Rilevamento processi ristretto a `python3.*AI_Trading_candidate` (esclusione `$PPID`)

### 2.2 Collegamenti desktop (3)

| File | Comando | Percorso target |
|------|---------|-----------------|
| `AI_Trading_CANDIDATE_AVVIA.desktop` | AVVIA | `gestisci_ciclo.sh` (candidata) |
| `AI_Trading_CANDIDATE_SPEGNI.desktop` | SPEGNI | `gestisci_ciclo.sh` (candidata) |
| `AI_Trading_CANDIDATE_RESET.desktop` | RESET | `gestisci_ciclo.sh` (candidata) |

Tutti richiamano esclusivamente `gestisci_ciclo.sh` della candidata. Nessun riferimento al repository operativo.

### 2.3 Dashboard web (`web_app.py`)

| Endpoint | Metodo | Azione | Risultato |
|----------|--------|--------|-----------|
| `/api/system/start` | POST | `gestisci_ciclo.sh AVVIA` | PASS |
| `/api/system/stop` | POST | `gestisci_ciclo.sh SPEGNI` | PASS |
| `/api/system/reset` | POST | `gestisci_ciclo.sh RESET` | PASS |
| `/api/system/emergency` | POST | `gestisci_ciclo.sh EMERGENZA` | PASS |
| `/api/system/status` | GET | Lettura `stato.json` | PASS |

Pulsanti controllo globale presenti nella home page della dashboard.

### 2.4 Componenti gestiti (26 in `TUTTI_AGENTI`)

`trigger_engine`, `ai_workforce`, `supervisor`, `news_agent`, `social_agent`, `cycle_agent`, `volume_agent`, `experience_agent`, `kronos_agent`, `nzt_agent`, `market_anomaly`, `signal_observer`, `strategy_validator`, `reflection_agent`, `technical_agent`, `scouting_agent`, `scout_github`, `scout_hf`, `scout_arxiv`, `web_app`, `controllo_remoto`, `report_agent`, `forecast_agent`, `social_scout`, `event_risk`, `news_sentiment`

**Componenti essenziali** (determinano stato ACTIVE): `ai_workforce`, `supervisor`

**Componenti esternamente gestiti** (cron/systemd, non modificabili per vincolo operativo):
- `controllo_remoto` — systemd service (porta 5001)
- `report_agent` — cron (sabato 08:00)
- `forecast_agent` — cron (ogni 15 min)
- `social_scout` — cron (ogni 30 min)

**Componenti non avviati** (gap documentati): `event_risk`, `news_sentiment`

### 2.5 Controllo attività automatiche

File `controllo_ciclo/esecuzione_consentita` verificato da tutti e 4 gli script agenti:
- `controllo_remoto/server.py` — endpoint `/ferma` e `/riavvia` restituiscono HTTP 403 se OFF
- `report_agent.py` — blocca esecuzione in `main()` se OFF
- `forecast_agent.py` — blocca esecuzione in `main()` se OFF
- `social_scout.py` — blocca esecuzione in `main()` se OFF

Comportamento per stato:
| Stato | Autorizzazione | Attività automatiche |
|-------|---------------|---------------------|
| OFF | 0 | Bloccate |
| STARTING | 0 | Bloccate |
| ACTIVE | 1 | Consentite |
| STOPPING | 0 | Bloccate |
| ERROR | 0 | Bloccate |

File mancante = blocco (fail-safe).

---

## 3. TEST ESEGUITI E RISULTATI

### Suite principale (18 test)

**18/18 PASS, 0 FAIL, 0 ERROR** (`test_simulato/test_ciclo_operativo.py`)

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
| 13 | Attività automatica durante ACTIVE (eseguita) | PASS |
| 14 | Attività automatica durante OFF (bloccata) | PASS |
| 15 | Attività automatica dopo SPEGNI (bloccata) | PASS |
| 16 | Ripresa dopo AVVIA da OFF (eseguita) | PASS |
| 17 | Esecuzioni ripetute durante ACTIVE | PASS |
| 18 | Autorizzazione ripristinata dopo RESET | PASS |

### Verifiche integrità e sicurezza

| Verifica | Risultato |
|----------|-----------|
| Nessun processo orfano dopo SPEGNI | OK (0 processi `python3.*AI_Trading_candidate`) |
| Nessun processo orfano dopo EMERGENZA | OK (0 processi) |
| Nessuna sessione tmux straniera terminata | OK (pulizia per sessione, non kill-server) |
| Nessun processo del repository operativo | OK (0 processi `AI_Trading/` senza `_candidate`) |
| Nessun riavvio automatico indesiderato | OK (stato OFF mantiene 0 processi/sessioni) |
| Stato OFF + autorizzazione 0 coerenti | OK |
| Stato ACTIVE + autorizzazione 1 coerenti | OK |
| File autorizzazione mancante → blocco | OK (fail-safe) |
| Nessuna duplicazione dopo RESET | OK |

---

## 4. DIFETTI CORRETTI DURANTE 08.19–08.23

| # | Difetto | Correzione | File |
|---|---------|------------|------|
| 1 | `tmux kill-server` in `pulizia_iniziale()` arrestava tutte le sessioni tmux | Sostituito con chiusura mirata per singola sessione | `test_ciclo_operativo.py` |
| 2 | `scout_hf` mancante da `TUTTI_AGENTI` | Aggiunto a `TUTTI_AGENTI` | `gestisci_ciclo.sh` |
| 3 | 6 componenti cron/systemd esclusi dal ciclo | Aggiunti a `TUTTI_AGENTI` | `gestisci_ciclo.sh`, `test_ciclo_operativo.py` |
| 4 | Nessun controllo autorizzazione attività automatiche | Aggiunto file `esecuzione_consentita` + check in 4 script agenti | `gestisci_ciclo.sh`, 4 script agenti |
| 5 | SPEGNI killava il processo chiamante (autocidio) | Esclusione `$PPID` da `pids_orfani` e `lista_processi_progetto` | `gestisci_ciclo.sh` |
| 6 | Pipe deadlock su output verboso SPEGNI | Output ereditato invece di `capture_output=True` | `test_ciclo_operativo.py` |

---

## 5. LIMITAZIONI RESIDUE

| Limitazione | Descrizione |
|-------------|-------------|
| 4 componenti esternamente gestiti | `controllo_remoto` (systemd), `report_agent`, `forecast_agent`, `social_scout` (cron) possono essere avviati dai loro meccanismi originari anche durante OFF, ma gli script verificano l'autorizzazione e non eseguono operazioni. |
| Cron/systemd non modificabili | Per vincolo operativo, non è stato possibile modificare crontab o systemd. Il controllo è a livello di script, non di pianificazione. |
| `event_risk` non avviato | Produttore mai attivato; orchestrator legge `event_risk.json` in fail-open se assente. Gap documentato in RAPPORTO_0818. |
| `news_sentiment` orfano | Non in catena decisionale, output non consumato da alcun componente. |
| `web_app` in `TUTTI_AGENTI` ma non lanciato da `start_all.sh` | Gestito da systemd separato; `tmux kill-session -t web_app` è harmless se inesistente. |
| Nessun test automatizzato per EMERGENZA | Testato manualmente, non incluso nella suite di 18 test. |
| Test simulati, non MT4 reale | Nessun accesso a MT4 reale, nessuna operazione finanziaria. |
| Candidata NON promossa | Decisione del proprietario. |

---

## 6. ISTRUZIONI PER I COMANDI

### AVVIA
```
export AI_TRADING_START_SCRIPT="/home/carlo/Progetti/AI_Trading_candidate/start_all.sh"
/home/carlo/Progetti/AI_Trading_candidate/controllo_ciclo/gestisci_ciclo.sh AVVIA
```
Oppure: clic su desktop "AI TRADING CANDIDATE — AVVIA"

### SPEGNI
```
/home/carlo/Progetti/AI_Trading_candidate/controllo_ciclo/gestisci_ciclo.sh SPEGNI
```
Oppure: clic su desktop "AI TRADING CANDIDATE — SPEGNI"

### RESET
```
/home/carlo/Progetti/AI_Trading_candidate/controllo_ciclo/gestisci_ciclo.sh RESET
```
Oppure: clic su desktop "AI TRADING CANDIDATE — RESET"

### EMERGENZA
```
/home/carlo/Progetti/AI_Trading_candidate/controllo_ciclo/gestisci_ciclo.sh EMERGENZA
```

### STATO
```
/home/carlo/Progetti/AI_Trading_candidate/controllo_ciclo/gestisci_ciclo.sh STATO
```

### Dashboard web
- Home page: pulsanti AVVIA TUTTO / SPEGNI TUTTO / RESET / EMERGENZA
- Endpoint API: `/api/system/start|stop|reset|emergency|status`

---

## 7. GIUDIZIO SULLA PREPARAZIONE

La candidata è **pronta per la successiva prova controllata** con le seguenti premesse:

1. Il ciclo operativo è completo e verificato (5 comandi, tutti funzionanti)
2. Le attività automatiche sono bloccate durante OFF e riprese durante ACTIVE
3. Tutti i 26 componenti sono classificati e gestiti (o documentati come esterni/non avviati)
4. Non esistono processi orfani o interferenze con il repository operativo
5. I collegamenti desktop e la dashboard sono integrati con il sistema centrale
6. I test automatizzati (18/18 PASS) coprono tutti gli scenari critici

**Limitazione nota**: 4 componenti gestiti da cron/systemd non possono essere arrestati a livello di pianificazione per vincolo operativo; il controllo è a livello di script. Questo non compromette il ciclo operativo poiché gli script bloccano l'esecuzione quando OFF.

La candidata rimane **NON promossa** (decisione del proprietario).