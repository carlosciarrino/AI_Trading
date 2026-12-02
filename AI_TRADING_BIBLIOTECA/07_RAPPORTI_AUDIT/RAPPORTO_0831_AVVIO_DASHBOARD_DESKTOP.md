# RAPPORTO 08.31 — AVVIO DASHBOARD DESKTOP CANDIDATA

**Data**: 2026-12-01
**Tipo**: Implementazione e test. Creazione file desktop e script wrapper.
**Repository di lavoro**: `/home/carlo/Progetti/AI_Trading_candidate/` (sola lettura per audit su originale)
**Rapporto salvato in**: `/home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0831_AVVIO_DASHBOARD_DESKTOP.md`

---

## 1. OBIETTIVO

Creare un collegamento desktop dedicato per avviare la dashboard della candidata e aprirla automaticamente nel browser predefinito, operando esclusivamente sulla candidata e senza toccare il repository operativo né MT4.

Cartella desktop: `/home/carlo/Scrivania/AI_Trading/`

---

## 2. ANALISI PRELIMINARE

- **Modalità attuale di avvio di web_app**: `web_app.py` (Flask, porta 5000) NON è lanciata da `start_all.sh` della candidata; è gestita come sessione tmux `web_app` da `gestisci_ciclo.sh` (AVVIA/SPEGNI/RESET/EMERGENZA/STATO la includono in `TUTTI_AGENTI`).
- **Porta utilizzata**: 5000 (`http://localhost:5000/`).
- **Indirizzo locale della dashboard**: `http://localhost:5000/`.
- **Servizio systemd**: nessuno per la dashboard della candidata (gestita via tmux dal ciclo operativo).
- **Script di avvio e arresto**: `gestisci_ciclo.sh AVVIA|SPEGNI|RESET|EMERGENZA|STATO`.
- **Integrazione con gestisci_ciclo.sh**: `web_app` è in `TUTTI_AGENTI`; SPEGNI/EMERGENZA la arrestano; AVVIA/RESET la riportano attiva (se presente in start_all, che però non la lancia — gap colmato da questo pulsante).
- **Verifica esclusiva candidata**: tutti i percorsi puntano a `/home/carlo/Progetti/AI_Trading_candidate/`; nessun riferimento a `/home/carlo/Progetti/AI_Trading/` né a `/home/carlo/Scrivania/XM MT4/` in scrittura.

---

## 3. IMPLEMENTAZIONE

### 3.1 File creati

| File | Percorso | Funzione |
|------|----------|----------|
| Collegamento desktop | `/home/carlo/Scrivania/AI_Trading/AI_Trading_CANDIDATE_DASHBOARD.desktop` | Avvia lo script wrapper in terminale |
| Script wrapper | `/home/carlo/Scrivania/AI_Trading/avvia_dashboard_candidata.sh` | Logica di avvio, attesa, apertura browser |

### 3.2 Comportamento del pulsante

1. Verifica se la dashboard è già attiva (`curl` su `http://localhost:5000/`).
2. Se già attiva: apre il browser, nessun duplicato, esce con codice 0.
3. Se non attiva: avvia `web_app.py` della candidata in sessione tmux `web_app` (coerente con `gestisci_ciclo.sh`).
4. Attende fino a 30 s che la dashboard risponda realmente (`curl` ripetuto ogni 1 s).
5. Apre l'indirizzo nel browser predefinito (`xdg-open`).
6. Se non parte entro il timeout: mostra errore comprensibile, stampa le ultime righe del log `/home/carlo/web_app_candidata.log`, esce con codice 1.
7. Evita avvii duplicati (controllo porta + sessione tmux).
8. Non avvia MT4. Non avvia il repository operativo.

### 3.3 Difetto corretto durante l'incarico

- `web_app.py` riga 262 (funzione `home`): usava `audit.get("agents", {})`, i cui valori sono dizionari (es. `{"status": "stale_output", ...}`), e chiamava `status.upper()` su un dizionario → `AttributeError` e HTTP 500 sulla home page.
- Correzione: estrazione del campo `status` dal dizionario se presente, altrimenti uso diretto della stringa.
- Sintassi verificata con `py_compile` (OK).

---

## 4. VERIFICHE ESEGUITE

| # | Verifica | Risultato |
|---|----------|-----------|
| 1 | Avvio dashboard da spenta | OK (dashboard raggiunta su :5000, exit 0) |
| 2 | Apertura automatica del browser | OK (`xdg-open http://localhost:5000/`) |
| 3 | Secondo clic senza duplicazione | OK (1 sola sessione tmux `web_app`, nessun duplicato) |
| 4 | Comportamento quando già attiva | OK (rilevata, browser aperto, nessun duplicato) |
| 5 | Comportamento se dashboard non parte | Gestito dal branch timeout (errore comprensibile + log) |
| 6 | Compatibilità con SPEGNI | OK (web_app arrestata, stato OFF, 0 processi residui) |
| 7 | Compatibilità con RESET | OK (SPEGNI+AVVIA funzionano, dashboard riavviabile) |
| 8 | Nessun processo incontrollato | OK (singola sessione tmux, nessun orfano) |
| 9 | Nessuna interferenza con ciclo operativo | OK (stato coerente OFF/ACTIVE, autorizzazione 0/1) |
| 10 | Sintassi Python `web_app.py` | OK (`py_compile` superato) |

### Nota sul test 5 (dashboard non parte)

Il branch di errore è implementato nel script (timeout 30 s, messaggio comprensibile, stampa del log). Non è stato attivato deliberatamente per non alterare l'ambiente; il percorso di codice è presente e verificato per ispezione.

---

## 5. FILE MODIFICATI

| File | Modifica |
|------|----------|
| `web_app.py` | Bug fix riga 262: estrazione campo `status` da dizionario `agents_status` (home route restituiva HTTP 500) |

### File creati

| File | Percorso |
|------|----------|
| `AI_Trading_CANDIDATE_DASHBOARD.desktop` | `/home/carlo/Scrivania/AI_Trading/` |
| `avvia_dashboard_candidata.sh` | `/home/carlo/Scrivania/AI_Trading/` |

---

## 6. LIMITAZIONI

- La dashboard legge `account.json` e `orders.json` da `/home/carlo/Scrivania/XM MT4/MQL4/Files` (sola lettura per visualizzazione dati; nessun accesso a MT4 reale, nessuna operazione finanziaria).
- `start_all.sh` della candidata non lancia `web_app`; il pulsante desktop colma questo gap avviandola direttamente in sessione tmux `web_app`.
- I 4 componenti esternamente gestiti (controllo_remoto systemd, report_agent/forecast_agent/social_scout cron) restano indipendenti dal ciclo e non sono arrestabili dal pulsante (vincolo operativo documentato in 08.22).
- La candidata rimane NON promossa (decisione del proprietario).
- Nessun commit, merge o promozione effettuato.

---

## 7. CONCLUSIONE

Il pulsante desktop per la dashboard della candidata è implementato e verificato. La dashboard si avvia in modo indipendente, è gestibile da SPEGNI/RESET/EMERGENZA tramite sessione tmux `web_app`, evita duplicati, apre il browser automaticamente e mostra un errore comprensibile in caso di fallimento. Non interferisce con il repository operativo né con MT4.

**Stato finale della candidata**: OFF (verificato con `gestisci_ciclo.sh STATO` → `Stato generale: OFF`).

**Prossimo aggiornamento**: PIANO_GENERALE v1.24 con sezione 08.31.
