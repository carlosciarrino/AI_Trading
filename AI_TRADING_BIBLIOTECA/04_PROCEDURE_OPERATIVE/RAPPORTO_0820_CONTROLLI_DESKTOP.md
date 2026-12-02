# RAPPORTO 08.20 — CONTROLLI DESKTOP AI TRADING CANDIDATE

**Data**: 2026-12-01
**Tipo**: Implementazione e collaudo. Modifiche alla candidata.
**Repository di lavoro**: `/home/carlo/Progetti/AI_Trading_candidate/` (sola lettura per audit su originale)
**Rapporto salvato in**: `/home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0820_CONTROLLI_DESKTOP.md`

---

## 1. OBIETTIVO

Completare il lavoro 08.19 (controllo ciclo operativo AVVIA/SPEGNI/RESET/EMERGENZA/STATO) aggiungendo tre collegamenti grafici desktop direttamente accessibili da Linux per la candidata, senza toccare il repository operativo.

---

## 2. VERIFICA PRELIMINARE

### 2.1 Contenuto di `gestisci_ciclo.sh`

Verificato. Lo script supporta i comandi AVVIA, SPEGNI, RESET, EMERGENZA, STATO. Lavora esclusivamente in `/home/carlo/Progetti/AI_Trading_candidate/`. Usa lock file per mutua esclusione, stato persistente in `stato.json`, rilevamento processi ristretto a `python3.*AI_Trading_candidate`, esclusione del PID genitore (`$PPID`) per evitare autocidio, e `kill -KILL` per processi orfani refrattari.

### 2.2 Funzionamento di `pulizia_iniziale()` nei test

**Rischio rilevato**: usava `tmux kill-server` che arresta TUTTE le sessioni tmux, incluse quelle estranee alla candidata.

**Correzione applicata**: sostituito con chiusura mirata delle sole sessioni appartenenti alla candidata (iterazione su `TUTTI_AGENTI` con `tmux kill-session -t <nome>`).

### 2.3 Uso di `tmux kill-server`

Rimosso da `pulizia_iniziale()` nei test. Lo script `gestisci_ciclo.sh` non usa mai `tmux kill-server`: usa `tmux kill-session -t <nome>` per ogni sessione singola della candidata.

### 2.4 Criteri di identificazione dei processi

Verificati. Pattern `python3.*AI_Trading_candidate` con esclusione di `grep` e del PID genitore (`$PPID`). Applicato in `pids_orfani`, `pids_orfani_reset`, `pids_orfani_emer` e `lista_processi_progetto`.

### 2.5 Funzione di arresto con `kill -KILL`

Verificata. Usata come fallback diretto (SIGKILL) sui processi orfani sopravvissuti a `tmux kill-session`, senza `wait` intermedio che poteva causare hang. Applicata in SPEGNI, RESET e EMERGENZA.

### 2.6 Percorso dell'ambiente Python usato dai test

Verificato: `/home/carlo/AI_Trading_Agents/venv/bin/python3`. Corretto e coerente con quanto usato da `gestisci_ciclo.sh` (variabile `PYTHON`).

---

## 3. CREAZIONE DEI TRE COLLEGAMENTI GRAFICI

### 3.1 Cartella di destinazione

`/home/carlo/Scrivania/AI_Trading/` (stessa cartella del launcher operativo, senza sovrascriverlo)

### 3.2 File creati

| # | File | Comando richiamato | Percorso target |
|---|------|-------------------|-----------------|
| 1 | `AI_Trading_CANDIDATE_AVVIA.desktop` | AVVIA | `gestisci_ciclo.sh` (candidata) |
| 2 | `AI_Trading_CANDIDATE_SPEGNI.desktop` | SPEGNI | `gestisci_ciclo.sh` (candidata) |
| 3 | `AI_Trading_CANDIDATE_RESET.desktop` | RESET | `gestisci_ciclo.sh` (candidata) |

### 3.3 Script wrapper di supporto

| File | Funzione |
|------|----------|
| `avvia_candidata.sh` | Esporta `AI_TRADING_START_SCRIPT` alla candidata, chiama `gestisci_ciclo.sh AVVIA`, attende INVIO |
| `spegni_candidata.sh` | Esporta `AI_TRADING_START_SCRIPT` alla candidata, chiama `gestisci_ciclo.sh SPEGNI`, attende INVIO |
| `reset_candidata.sh` | Esporta `AI_TRADING_START_SCRIPT` alla candidata, chiama `gestisci_ciclo.sh RESET`, attende INVIO |

### 3.4 Proprietà dei collegamenti

- Funzionano con un clic (Tipo=Application, Terminal=true)
- Funzionano senza Chrome (non aprono browser)
- Funzionano senza dashboard (chiamano direttamente gestisci_ciclo.sh)
- Mostrano l'esito del comando (output a terminale)
- Segnalano eventuali errori (codice uscita e messaggi di log)
- Non lasciano terminali bloccati (l'utente preme INVIO per chiudere)
- Mai richiamano il repository operativo (nessun riferimento a `/home/carlo/Progetti/AI_Trading/`)

---

## 4. COLLAUDO

### 4.1 Verifiche effettuate

| # | Verifica | Risultato |
|---|----------|-----------|
| 1 | I tre collegamenti esistono | OK |
| 2 | I percorsi puntano alla candidata | OK (tutti su `AI_Trading_candidate`) |
| 3 | Nessun collegamento punta al repository operativo | OK (nessun riferimento a `AI_Trading/` senza `_candidate`) |
| 4 | AVVIA funziona | OK (stato ACTIVE, exit 0) |
| 5 | SPEGNI funziona senza dashboard | OK (stato OFF, exit 0, nessun residuo) |
| 6 | RESET funziona | OK (arresto, verifica OFF, riavvio, stato ACTIVE, exit 0) |
| 7 | Sessioni tmux estranee restano intatte | OK (pulizia_iniziale usa kill-session mirato, non kill-server) |
| 8 | Nessun processo orfano della candidata | OK (nessun residuo dopo SPEGNI) |

### 4.2 Test eseguiti

Comandi testati manualmente con `AI_TRADING_START_SCRIPT` puntante a `start_test_all.sh` (agenti simulati):

- `AVVIA`: stato ACTIVE, componenti essenziali attivi, exit 0
- `SPEGNI`: stato OFF, nessun processo residuo, 0 sessioni tmux, exit 0
- `RESET`: arresto completo, verifica OFF, riavvio coordinato, stato ACTIVE, exit 0

Suite di test automatizzata: **12/12 PASS, 0 FAIL, 0 ERROR** (vedi `test_simulato/test_ciclo_operativo.py`).

---

## 5. CORREZIONI APPLICATE

| Elemento | Problema | Correzione |
|----------|----------|------------|
| `test_ciclo_operativo.py` `pulizia_iniziale()` | `tmux kill-server` arrestava tutte le sessioni tmux, incluse estranee | Sostituito con chiusura mirata per sessione (`tmux kill-session -t <nome>`) su `TUTTI_AGENTI` |

---

## 6. LIMITAZIONI

- I collegamenti usano agenti simulati quando `AI_TRADING_START_SCRIPT` punta a `start_test_all.sh`; per uso produzione puntare a `start_all.sh`
- Nessun accesso a MT4 reale, nessuna operazione finanziaria
- La candidata rimane NON promossa (decisione del proprietario)
- Il repository operativo `/home/carlo/AI_Trading/` non è stato modificato

---

## 7. PERCORSI ESATTI DEI TRE COLLEGAMENTI

1. `/home/carlo/Scrivania/AI_Trading/AI_Trading_CANDIDATE_AVVIA.desktop`
2. `/home/carlo/Scrivania/AI_Trading/AI_Trading_CANDIDATE_SPEGNI.desktop`
3. `/home/carlo/Scrivania/AI_Trading/AI_Trading_CANDIDATE_RESET.desktop`

Tutti richiamano esclusivamente:
`/home/carlo/Progetti/AI_Trading_candidate/controllo_ciclo/gestisci_ciclo.sh`

---