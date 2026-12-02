# RAPPORTO 08.23 — CONTROLLO ATTIVITA AUTOMATICHE CICLO OPERATIVO

**Data**: 2026-12-01
**Tipo**: Implementazione controllo centralizzato attività automatiche. Modifica alla candidata.
**Repository di lavoro**: `/home/carlo/Progetti/AI_Trading_candidate/` (sola lettura per audit su originale)
**Rapporto salvato in**: `/home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0823_CONTROLLO_ATTIVITA_AUTOMATICHE.md`

---

## 1. OBIETTIVO

Risolvere nella candidata il problema dei componenti gestiti da cron e systemd (controllo_remoto, report_agent, forecast_agent, social_scout) che potevano eseguirsi anche quando il sistema era in stato OFF. Implementare un sistema centrale che impedisca l'esecuzione delle attività automatiche quando il progetto è OFF, permettendo la ripresa quando torna ACTIVE.

---

## 2. ANALISI COMPONENTI

I quattro componenti appartengono tutti al progetto (file sorgente presenti nella candidata). Nessuno è realmente esterno. Nessuno è avviato da `start_all.sh` della candidata; ognuno ha il proprio meccanismo di avvio indipendente:

| Componente | Meccanismo avvio | Configurazione | Gestito da ciclo |
|------------|-----------------|----------------|------------------|
| controllo_remoto | systemd service (`controllo-remoto.service`, porta 5001) | File di servizio sistema | No (esterno al ciclo, endpoint protetti) |
| report_agent | Cron (`0 8 * * 6`, sabato) | Crontab sistema | No (esterno al ciclo, script protetto) |
| forecast_agent | Cron (`*/15 * * * *`, ogni 15 min) | Crontab sistema | No (esterno al ciclo, script protetto) |
| social_scout | Cron (`*/30 * * * *`, ogni 30 min) | Crontab sistema | No (esterno al ciclo, script protetto) |

**Vincolo operativo**: Non è possibile modificare crontab, systemd o configurazioni globali del Linux reale. Non è possibile arrestare servizi reali.

---

## 3. SOLUZIONE IMPLEMENTATA

### 3.1 Meccanismo di autorizzazione centralizzata

Aggiunto file `controllo_ciclo/esecuzione_consentita` che contiene:
- `1` = esecuzione attività automatiche consentita (stato ACTIVE)
- `0` = esecuzione attività automatiche bloccata (stato OFF/STOPPING/ERROR)

### 3.2 Modifiche a `gestisci_ciclo.sh`

| Funzione | Azione autorizzazione |
|----------|----------------------|
| `scrivi_autorizzazione(valore)` | Scrive "1" o "0" nel file AUTH_FILE |
| `leggi_autorizzazione()` | Legge il valore corrente da AUTH_FILE |
| `cmd_avvia()` | Imposta "1" quando stato diventa ACTIVE |
| `cmd_spegni()` | Imposta "0" all'inizio (blocco immediato) |
| `cmd_reset()` | Imposta "0" durante arresto, "1" quando torna ACTIVE |
| `cmd_emergenza()` | Imposta "0" all'inizio (blocco immediato) |

### 3.3 Modifiche agli script agenti

Ogni agente verifica l'autorizzazione all'inizio di `main()`. Se `esecuzione_consentita()` restituisce `False`, l'agente stampa un messaggio di blocco e termina senza eseguire alcuna operazione.

| File | Punto di controllo | Comportamento se OFF |
|------|-------------------|---------------------|
| `controllo_remoto/server.py` | Endpoint `/ferma` e `/riavvia` | Risposta HTTP 403 con messaggio di blocco |
| `controllo_remoto/server.py` | Endpoint `/stato` | Sempre accessibile (sola lettura) |
| `report_agent.py` | Inizio di `main()` | Stampa "Esecuzione bloccata" e restituisce |
| `forecast_agent.py` | Inizio di `main()` | Stampa "Esecuzione bloccata" e restituisce |
| `social_scout.py` | Inizio di `main()` | Stampa "Esecuzione bloccata" e restituisce |

---

## 4. COMPORTAMENTO PER STATO

| Stato | Attività automatiche | Comportamento |
|-------|----------------------|---------------|
| OFF | Bloccate | Tutti gli agenti verificano AUTH_FILE="0" e escono senza operare |
| STARTING | Bloccate | Transitorio, autorizzazione ancora "0" |
| ACTIVE | Consentite | Tutti gli agenti verificano AUTH_FILE="1" e eseguono normalmente |
| MAINTENANCE | Non definito | Disponibile per uso futuro |
| STOPPING | Bloccate | Transitorio durante SPEGNI/RESET, autorizzazione "0" |
| ERROR | Bloccate | Anomalia, autorizzazione rimane "0" |

---

## 5. COLLAUDO

Tutti i comandi testati manualmente con `AI_TRADING_START_SCRIPT` puntante a `start_test_all.sh` (agenti simulati):

| Comando | Risultato | Stato finale | Exit code |
|---------|-----------|--------------|-----------|
| AVVIA | PASS | ACTIVE, autorizzazione=1 | 0 |
| SPEGNI | PASS | OFF, autorizzazione=0 | 0 |
| RESET | PASS | ACTIVE, autorizzazione=1 | 0 |
| EMERGENZA | PASS | OFF, autorizzazione=0 | 0 |
| STATO | PASS | (lettura) | 0 |

### Suite test automatizzata (18 test)

**18/18 PASS, 0 FAIL, 0 ERROR** (vedi `test_simulato/test_ciclo_operativo.py`)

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

### Verifiche specifiche attività automatiche

| Simulazione | Risultato |
|-------------|-----------|
| report_agent durante ACTIVE | Esegue normalmente |
| report_agent durante OFF | Bloccato ("Esecuzione bloccata") |
| report_agent dopo SPEGNI | Bloccato ("Esecuzione bloccata") |
| report_agent dopo ripresa ACTIVE | Esegue normalmente |
| 3 esecuzioni ripetute report_agent durante ACTIVE | Tutte eseguite |
| report_agent dopo RESET | Esegue normalmente (autorizzazione ripristinata) |

---

## 6. LIMITAZIONI RESIDUE

| Limitazione | Descrizione |
|-------------|-------------|
| 4 componenti esternamente gestiti | `controllo_remoto` (systemd), `report_agent`, `forecast_agent`, `social_scout` (cron) possono tecnicamente essere avviati dai loro meccanismi originari anche durante OFF, ma gli script stessi verificano l'autorizzazione e non eseguono operazioni. |
| Cron/systemd non modificabili | Per vincolo operativo, non è stato possibile modificare crontab o systemd per sospendere le pianificazioni. Il controllo è a livello di script, non di pianificazione. |
| `event_risk` e `news_sentiment` | Non avviati da alcun meccanismo; documentati come gap in RAPPORTO_0822. Non inclusi in questo controllo perché non hanno attività automatiche ricorrenti. |
| Nessun test automatizzato per EMERGENZA | Testato manualmente, non incluso nella suite di 18 test. |
| Candidata NON promossa | Decisione del proprietario. |

---

## 7. FILE MODIFICATI

| File | Modifica |
|------|----------|
| `controllo_ciclo/gestisci_ciclo.sh` | Aggiunti `AUTH_FILE`, `scrivi_autorizzazione()`, `leggi_autorizzazione()`; modificati AVVIA/SPEGNI/RESET/EMERGENZA per gestire autorizzazione |
| `controllo_remoto/server.py` | Aggiunto controllo autorizzazione su endpoint `/ferma` e `/riavvia` |
| `report_agent.py` | Aggiunto controllo autorizzazione in `main()` |
| `forecast_agent.py` | Aggiunto controllo autorizzazione in `main()` |
| `social_scout.py` | Aggiunto controllo autorizzazione in `main()` |
| `test_simulato/test_ciclo_operativo.py` | Aggiunti test 13-18 per controllo attività automatiche; `pulizia_iniziale()` resetta anche autorizzazione |
| `RAPPORTO_0823_CONTROLLO_ATTIVITA_AUTOMATICHE.md` | Creato (questo rapporto) |
| `PIANO_GENERALE_RIPRISTINO_AI_TRADING.md` | Aggiornato a v1.22 con sezione 08.23 |

---

## 8. GIUDIZIO FINALE

Il controllo delle attività automatiche è implementato e verificato. Quando il sistema è in stato OFF, nessuna delle 4 attività automatiche (controllo_remoto, report_agent, forecast_agent, social_scout) può eseguire operazioni, perché ciascuno script verifica il file di autorizzazione centrale prima di agire. Quando il sistema torna ACTIVE, l'autorizzazione viene ripristinata e le attività possono riprendere.

Le pianificazioni originarie (cron/systemd) non sono state modificate, rispettando il vincolo operativo. Il controllo è a livello di script, non di pianificazione.

La candidata rimane **NON promossa** (decisione del proprietario).