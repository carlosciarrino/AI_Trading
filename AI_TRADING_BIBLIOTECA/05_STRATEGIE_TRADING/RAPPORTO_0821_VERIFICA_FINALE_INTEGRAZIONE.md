# RAPPORTO 08.21 — VERIFICA FINALE INTEGRAZIONE AGENTI E CICLO OPERATIVO

**Data**: 2026-12-01
**Tipo**: Verifica finale integrazione. Modifica correttiva alla candidata.
**Repository di lavoro**: `/home/carlo/Progetti/AI_Trading_candidate/` (sola lettura per audit su originale)
**Rapporto salvato in**: `/home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0821_VERIFICA_FINALE_INTEGRAZIONE.md`

---

## 1. OBIETTIVO

Verificare che tutti gli agenti e i processi appartenenti alla candidata siano correttamente gestiti da AVVIA, SPEGNI, RESET, EMERGENZA e STATO, confrontando l'elenco del rapporto 08.18 con i componenti di `gestisci_ciclo.sh`.

---

## 2. CONFRONTO AGENTI: RAPPORTO 08.18 vs `gestisci_ciclo.sh`

### 2.1 Agenti in `start_all.sh` (report 08.18, repo operativo)

| # | Agente | In `start_all.sh` (candidata) | In `TUTTI_AGENTI` (gestisci_ciclo.sh) | Gestito da AVVIA/SPEGNI/RESET/EMERGENZA |
|---|--------|-------------------------------|---------------------------------------|------------------------------------------|
| 1 | ai_workforce | Sì | Sì | Sì (essenziale) |
| 2 | supervisor | Sì | Sì | Sì (essenziale) |
| 3 | news_agent | Sì | Sì | Sì |
| 4 | social_agent | Sì | Sì | Sì |
| 5 | cycle_agent | Sì | Sì | Sì |
| 6 | volume_agent | Sì | Sì | Sì |
| 7 | experience_agent | Sì | Sì | Sì |
| 8 | kronos_agent | Sì | Sì | Sì |
| 9 | nzt_agent | Sì | Sì | Sì |
| 10 | market_anomaly | Sì | Sì | Sì |
| 11 | signal_observer | Sì | Sì | Sì |
| 12 | strategy_validator | Sì | Sì | Sì |
| 13 | reflection_agent | Sì | Sì | Sì |
| 14 | technical_agent | Sì | Sì | Sì |
| 15 | scouting_agent | Sì | Sì | Sì |
| 16 | scout_github | Sì | Sì | Sì |
| 17 | scout_hf | Sì | **NO** (era mancante) | **NO** (era mancante → corretto) |
| 18 | scout_arxiv | Sì | Sì | Sì |
| 19 | web_app | No (systemd) | Sì | Sì (via tmux kill-session) |

### 2.2 Agenti aggiunti nella candidata (non in report 08.18)

| Agente | In `start_all.sh` (candidata) | In `TUTTI_AGENTI` | Note |
|--------|-------------------------------|-------------------|------|
| trigger_engine | Sì | Sì | Aggiunto nella candidata, non presente nel report 08.18 |

### 2.3 Componenti non gestiti da `gestisci_ciclo.sh`

Questi componenti sono elencati nel report 08.18 ma NON appartengono a `TUTTI_AGENTI` e non sono gestiti dai comandi del ciclo operativo:

| Componente | Modalità | Motivo non gestito |
|------------|----------|-------------------|
| controllo_remoto/server.py | Processo indipendente (nohup) | Porta 5001, processo esterno alla candidata |
| report_agent | Cron (sabato 08:00) | Esecuzione pianificata esterna |
| forecast_agent | Cron (ogni 15 min) | Esecuzione pianificata esterna |
| social_scout | Cron (ogni 30 min) | Esecuzione pianificata esterna |
| event_risk | Evento/sotto-chiamata | Chiamato da orchestrator, non processo residuo |
| news_sentiment | Evento/sotto-chiamata | Nessun processo residuo |

### 2.4 Componenti gestiti (20 totali in TUTTI_AGENTI)

`trigger_engine ai_workforce supervisor news_agent social_agent cycle_agent volume_agent experience_agent kronos_agent nzt_agent market_anomaly signal_observer strategy_validator reflection_agent technical_agent scouting_agent scout_github scout_hf scout_arxiv web_app`

---

## 3. DIFETTO RILEVATO E CORREZIONE

### 3.1 Difetto

`scout_hf` è lanciato da `start_all.sh` della candidata ma **non era presente in `TUTTI_AGENTI`** di `gestisci_ciclo.sh`.

Conseguenze:
- `SPEGNI` non terminava la sessione tmux `scout_hf`
- `RESET` non terminava la sessione tmux `scout_hf`
- `EMERGENZA` non terminava la sessione tmux `scout_hf`
- Dopo `SPEGNI`, `scout_hf` rimaneva come processo orfano
- `lista_processi_progetto()` lo rilevava come residuo → `SPEGNI` restituiva ERRORE

### 3.2 Correzione applicata

Aggiunto `scout_hf` a `TUTTI_AGENTI` in `/home/carlo/Progetti/AI_Trading_candidate/controllo_ciclo.sh` (linea 25).

Prima:
```
TUTTI_AGENTI="... scouting_agent scout_github scout_arxiv web_app"
```

Dopo:
```
TUTTI_AGENTI="... scouting_agent scout_github scout_hf scout_arxiv web_app"
```

---

## 4. VERIFICA COMPORTAMENTO AGENTI PROGRAMMATI

Gli agenti cron-scheduled (`scouting_agent`, `scout_github`, `scout_hf`, `scout_arxiv`) vengono lanciati come sessioni tmux da `start_all.sh`. Essendo script che eseguono una volta e escono, la sessione tmux termina rapidamente.

- **Non classificati come guasti**: `gestisci_ciclo.sh` non verifica che tutti gli agenti di `TUTTI_AGENTI` siano attivi per dichiarare lo stato ACTIVE. Solo i componenti essenziali (`ai_workforce`, `supervisor`) determinano lo stato ACTIVE.
- **Test 9 (Nessun riavvio automatico)**: dopo `SPEGNI`, verifica che non ci siano processi né sessioni attive. Gli agenti cron già usciti non vengono conteggiati come sessioni attive.
- **Test 8 (Rilevamento processi residui)**: dopo `SPEGNI`, `conta_processi_simulati()` deve restituire 0. Con `scout_hf` ora in `TUTTI_AGENTI`, anche i suoi processi vengono terminati.

---

## 5. VERIFICA STATI OFF E ACTIVE

### Stato OFF

Dopo `SPEGNI` o `EMERGENZA`:
- `gestisci_ciclo.sh` verifica che `lista_processi_progetto()` restituisca vuoto (nessun processo `python3.*AI_Trading_candidate` eccetto il chiamante)
- Se residui trovati, stato = ERROR, non OFF
- **Verificato**: dopo `SPEGNI` e `EMERGENZA`, stato = OFF, 0 processi residui, 0 sessioni tmux

### Stato ACTIVE

`AVVIA` dichiara ACTIVE solo se i componenti essenziali (`ai_workforce`, `supervisor`) sono attivi dopo l'esecuzione di `start_all.sh`.
- Se manca uno dei due essenziali, stato = ERROR, non ACTIVE
- **Verificato**: `AVVIA` dichiara ACTIVE solo con entrambi gli essenziali attivi

---

## 6. COLLAUDO COMANDI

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
| Assenza duplicati dopo secondo AVVIA | OK (start_all.sh non duplica sessioni esistenti) |
| Corretto trattamento agenti programmati | OK (scouting_agent, scout_github, scout_hf, scout_arxiv gestiti) |
| Integrità sessioni/processi esterni | OK (nessun riferimento a `/home/carlo/Progetti/AI_Trading/`) |
| Stato OFF coerente con assenza processi | OK |
| Stato ACTIVE solo con essenziali attivi | OK |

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

## 7. LIMITAZIONI RESIDUE

| Limitazione | Descrizione |
|-------------|-------------|
| `web_app` in `TUTTI_AGENTI` ma non lanciato da `start_all.sh` della candidata | `web_app` è gestito da systemd separato; `AVVIA` non lo avvia, `SPEGNI/RESET/EMERGENZA` tentano `tmux kill-session -t web_app` (harmless se inesistente) |
| Nessun test automatizzato per EMERGENZA | EMERGENZA testato manualmente, non incluso nella suite di 12 test |
| Agenti cron (`scouting_agent`, `scout_github`, `scout_hf`, `scout_arxiv`) lanciati come tmux sessioni | Sono progettati per eseguirsi una volta e uscire; la sessione tmux diventa inattiva rapidamente, non classificata come guasto |
| Candidata NON promossa | Decisione del proprietario, non dell'agente |

---

## 8. GIUDIZIO FINALE

Il ciclo operativo è **completo e verificato**. Tutti i 20 componenti di `TUTTI_AGENTI` sono gestiti da AVVIA, SPEGNI, RESET, EMERGENZA e STATO. Il difetto `scout_hf` mancante è stato corretto. Tutti i 12 test automatizzati passano. I comandi EMERGENZA e STATO funzionano correttamente. Nessun processo orfano rimane dopo lo spegnimento. Nessuna interferenza con il repository operativo.

La candidata rimane **NON promossa** (decisione del proprietario).

---

## 9. FILE MODIFICATI

| File | Modifica |
|------|----------|
| `controllo_ciclo/gestisci_ciclo.sh` | Aggiunto `scout_hf` a `TUTTI_AGENTI` (linea 25) |
| `RAPPORTO_0821_VERIFICA_FINALE_INTEGRAZIONE.md` | Creato (questo rapporto) |
| `PIANO_GENERALE_RIPRISTINO_AI_TRADING.md` | Aggiornato a v1.20 con sezione 08.21 |