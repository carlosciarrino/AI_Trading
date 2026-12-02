# RAPPORTO 08.14 — INDAGIONE SESSIONI E RECUPERO

**Data**: 2026-12-01 19:19 UTC
**Esecutore**: Kilo
**Tipo**: Diagnosi e verifica in sola lettura. Nessuna modifica al codice.
**Cartella**: `/home/carlo/Progetti/AI_Trading_candidate`

---

## A. 13 SESSIONI TMUX — INDAGIONE

### A.1 Riepilogo sessioni

Tutte le 13 sessioni tmux sono state create il **30 Novembre 2026** (14:32:43–14:32:44) e puntano tutte al percorso **`/home/carlo/Progetti/AI_Trading/`** (progetto ORIGINALE), non al candidato `/home/carlo/Progetti/AI_Trading_candidate/`.

| # | Sessione | Creazione | Comando eseguito | Cartella di lavoro | Processo attivo | PID processo |
|---|----------|-----------|------------------|--------------------|-----------------|--------------|
| 1 | `ai_workforce` | 30 Nov 14:32:43 | `python3 orchestrator.py` | `/home/carlo/Progetti/AI_Trading` | SÌ | 3102 |
| 2 | `supervisor` | 30 Nov 14:32:43 | `python3 supervisor_agent.py` | `/home/carlo/Progetti/AI_Trading` | SÌ | 3107 |
| 3 | `news_agent` | 30 Nov 14:32:43 | `python3 news_agent.py` | `/home/carlo/Progetti/AI_Trading` | SÌ | 3110 |
| 4 | `social_agent` | 30 Nov 14:32:43 | `python3 social_agent.py` | `/home/carlo/Progetti/AI_Trading` | SÌ | 3116 |
| 5 | `cycle_agent` | 30 Nov 14:32:43 | `python3 cycle_agent.py` | `/home/carlo/Progetti/AI_Trading` | SÌ | 3121 |
| 6 | `volume_agent` | 30 Nov 14:32:43 | `python3 volume_agent.py` | `/home/carlo/Progetti/AI_Trading` | SÌ | 3129 |
| 7 | `experience_agent` | 30 Nov 14:32:43 | `python3 experience_agent.py` | `/home/carlo/Progetti/AI_Trading` | SÌ | 3128 |
| 8 | `market_anomaly` | 30 Nov 14:32:43 | `python3 market_anomaly_agent.py` | `/home/carlo/Progetti/AI_Trading` | SÌ | 3142 |
| 9 | `signal_observer` | 30 Nov 14:32:43 | `python3 signal_observer_agent.py` | `/home/carlo/Progetti/AI_Trading` | SÌ | 3146 |
| 10 | `reflection_agent` | 30 Nov 14:32:43 | `python3 reflection_agent.py` | `/home/carlo/Progetti/AI_Trading` | SÌ | 3158 |
| 11 | `technical_agent` | 30 Nov 14:32:43 | `python3 technical_agent.py` | `/home/carlo/Progetti/AI_Trading` | SÌ | 3162 |
| 12 | `web_app` | 30 Nov 14:32:44 | `python3 web_app.py` | `/home/carlo/Progetti/AI_Trading` | SÌ | 3198 |
| 13 | `strategy_validator` | 30 Nov 14:32:43 | `python3 strategy_validator.py` | `/home/carlo/Progetti/AI_Trading` | NO (non in `ps`) | — |

Ogni sessione è una finestra tmux con un processo bash che esegue lo script Python corrispondente, redirigendo output su `/home/carlo/<nome>.log`.

### A.2 Albero processi

Tutti i processi discendono da `tmux new-session -d -s ai_workforce` (PID 3099, avviato 30 Nov 14:32:43). Il processo `supervisor_agent.py` è un figlio diretto della stessa sessione `ai_workforce`, non di una sessione tmux separata `supervisor` — tuttavia `tmux list-sessions` riporta `supervisor` come sessione distinta. Questo suggerisce che la sessione `supervisor` potrebbe essere stata creata dopo o che il processo supervisor è avviato sia da tmux che come figlio di `ai_workforce`.

### A.3 Scritture recenti nella cartella di destinazione

Nella cartella `/home/carlo/Progetti/AI_Trading/` (originale):

| File | Dimensione | Ultima modifica | Note |
|------|-----------|-----------------|------|
| `decision_log.jsonl` | 1.480.863 byte | 1 dic 2026 16:18 | In crescita attiva (scrittura recente) |
| `audit_status.json` | 764 byte | 1 dic 2026 16:15 | Scrittura recente (supervisor) |
| `restart_log.json` | 4.007 byte | 24 ott 2026 | Non recente |
| `social_scout.log` | 4.785 byte | 11 nov 2026 | Non recente |

**Rischio**: i 12 processi attivi scrivono sul progetto ORIGINALE `/home/carlo/Progetti/AI_Trading/`, che per regola AGENTS.md §11 (punto 3) è protetto e non deve essere modificato. Nessuna scrittura è stata rilevata sul candidato `/home/carlo/Progetti/AI_Trading_candidate/` da parte di questi processi.

### A.4 Confronto percorsi

| Percorso | Esiste | Tipo | Contenuto rilevante |
|----------|--------|------|---------------------|
| `/home/carlo/Progetti/AI_Trading/` | SÌ | Progetto originale | 12 processi attivi, scritture recenti su decision_log.jsonl e audit_status.json |
| `/home/carlo/Progetti/AI_Trading_candidate/` | SÌ | Candidato (clone) | Nessun processo tmux attivo, nessun rapporto 08.13 a livello radice |
| `/home/carlo/AI_Trading/` | SÌ | Cartella vuota (root) | 16 byte, proprietario root, nessun contenuto |

I tre percorsi NON sono lo stesso progetto.

### A.5 Collegamento a Kilo o AI Trading

Nessuna delle 13 sessioni è collegata a Kilo. Sono tutte sessioni di produzione del sistema AI Trading (orchestrator, supervisor, agenti specialistici, web app) avviate il 30 Novembre 2026.

---

## B. RECUPERO RAPPORTO 08.13

### B.1 Individuazione file

| Attributo | Valore |
|-----------|--------|
| Nome reale | `RAPPORTO_0813_VALIDAZIONE_INTEGRATA.md` |
| Percorso reale | `</rfl:parameter>home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0813_VALIDAZIONE_INTEGRATA.md` |
| Percorso atteso (radice candidato) | `/home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0813_VALIDAZIONE_INTEGRATA.md` |
| Dimensione | 2.248 byte |
| Data | 1 dic 2026 11:50 |
| Proprietario | carlo:carlo |
| Permessi | `-rw-rw-r--` |

### B.2 Leggibilità e integrità

- **Leggibile**: SÌ (aperto e letto completamente, 47 linee).
- **Integrità contenuto**: Il contenuto appare completo e coerente. Termina con `"Candidata NON promossa. Sistema NON pronto per MT4 reale."` e include tutte le sezioni attese (Modifiche effettive, Test eseguiti, Risultati, Errori trovati, Tentativi falliti, Limiti aperti, Punto di ripristino).
- **Anomalia percorso**: Il file si trova in un percorso corrotto che inizia con `</rfl:parameter>` (directory `<` contenente `rfl:parameter>/home/...`). Questo percorso non è accessibile normalmente tramite shell. Il file NON esiste a livello radice del candidato.

### B.3 Copie valide

Nessuna copia valida del rapporto 08.13 trovata a livello radice del candidato. Esiste una sola copia, nel percorso corrotto.

### B.4 Coerenza con piano generale

Il rapporto 08.13 è coerente con quanto riportato nel piano generale versione 1.15:
- 103/103 test PASS (confermato in RAPPORTO_0812B e RAPPORTO_0813)
- Candidata NON promossa
- Sistema NON pronto per MT4 reale
- Residui aperti: race condition MQL4, atomicità FileRename, pesi doc/codice, experience_agent, agenti individuali

### B.5 Azioni non eseguite (per vincolo)

Non è stato spostato, rinominato o sovrascritto alcun file. Il rapporto rimane nel percorso corrotto.

---

## C. VERIFICA PIANO GENERALE VERSIONE 1.15

### C.1 Divergenze tra piano e stato effettivo

| Area | Piano dice | Stato effettivo | Classificazione |
|------|-----------|-----------------|-----------------|
| Tabella stati 08.11 | (era "IN ATTESA" prima della modifica 1.15) | COMPLETATO (rapporti AUDIT_0811_* esistenti) | **CORRETTO** in v1.15 |
| Tabella stati 08.12 | (era "IN ATTESA" prima della modifica 1.15) | IN CORSO (08.12-A through 08.12-D completati, 08.13 in corso) | **CORRETTO** in v1.15 |
| Tabella stati 08.13 | Non presente (prima della modifica) | IN CORSO | **AGGIUNTO** in v1.15 |
| Sezioni 08.12-A through 08.12-D | Presenti nel piano | Rapporti esistenti e leggibili | COERENTE |
| Sessioni tmux attive | Non menzionate | 13 sessioni attive sul progetto ORIGINALE | **DIVERGENZA** (piano non le documenta) |
| `supervisor_agent.py` backup | Piano dice backup obbligatorio (D3) | Rapporto 08.12-B §7 ammette gap: backup non fatto prima della modifica | **DIVERGENZA** (procedurale) |
| Pesi doc vs codice | Piano non risolve | Codice: 0.10/0.15/0.15/0.30/0.30; Doc: 0.20/0.20/0.15/0.25/0.20 | **DIVERGENZA** (decisione proprietario) |
| FileRename MQL4 | Piano sez. 08.12-D: NOT TESTED | Confermato NOT TESTED (manca terminal.exe) | COERENTE |
| Atomicità ordine | Piano sez. 08.12-D: rischio aperto | Confermato: finestra file assente tra FileDelete e FileRename | COERENTE |
| Candidata promossa | Piano: NON promossa | Confermata: NON promossa | COERENTE |

### C.2 Divergenze residue non corrette

Le seguenti divergenze sono state segnalate ma non corrette (sola lettura):

1. **Sessioni tmux sul progetto originale**: 12 processi attivi scrivono su `/home/carlo/Progetti/AI_Trading/` (protetto). Il piano non documenta questa situazione.
2. **Backup supervisor_agent.py mancante prima modifica**: gap procedurale documentato in RAPPORTO_0812B §7.
3. **Pesi doc/codice non allineati**: richiede decisione proprietario.

---

## D. CLASSIFICAZIONI SINTETICHE

| Verifica | Classificazione |
|----------|-----------------|
| 13 sessioni tmux identificate e mappate | PASS |
| Tutte puntano a `/home/carlo/Progetti/AI_Trading/` (originale) | PASS |
| Nessuna sessione tmux sul candidato | PASS |
| Processi attivi su progetto originale protetto | RISCHIO SEGNALATO |
| Rapporto 08.13 trovato nel percorso corrotto | PASS (trovato) |
| Rapporto 08.13 leggibile e integro | PASS |
| Rapporto 08.13 a livello radice del candidato | FAIL (assente) |
| Copia valida del rapporto 08.13 a livello radice | FAIL (nessuna) |
| Piano v1.15 coerente con rapporti 08.12-A through 08.12-D | PASS |
| Piano v1.15 tabella stati allineata | PASS (dopo modifica) |
| Piano v1.15 documenta sessioni tmux | FAIL (non documentate) |
| Piano v1.15 documenta gap backup supervisor | FAIL (non documentato) |
| Piano v1.15 risolve divergenza pesi | FAIL (decisione proprietario) |
| FileRename MQL4 reale testato | NOT TESTED |
| Atomicità FileRename MQL4 verificata | NOT TESTED |

---

## E. RISCHI CHE RICHiedONO UNA DECISIONE DEL PROPRIETARIO

1. **Sessioni tmux sul progetto originale**: 12 processi attivi (orchestrator, supervisor, 10 agenti) scrivono su `/home/carlo/Progetti/AI_Trading/`, cartella protetta per regola AGENTS.md §11. Il proprietario deve decidere se terminare queste sessioni o spostarle sul candidato.

2. **Rapporto 08.13 in percorso corrotto**: il file esiste ma in un percorso non standard. Il proprietario deve decidere se ripristinarlo a livello radice o ricrearlo.

3. **Pesi doc/codice non allineati**: codice usa 0.10/0.15/0.15/0.30/0.30, documentazione usa 0.20/0.20/0.15/0.25/0.20. Decisione spettante al proprietario.

4. **FileRename MQL4 reale non testato**: richiede `terminal.exe` (MT4) in ambiente Wine isolato autorizzato. Non installabile senza autorizzazione separata.

5. **Shim `FileRename` non applicato all'EA operativo**: lo shim esiste in `collaudo_mql4_0812c/src/AI_BRIDGE_EA_SHIM.mq4` ma non è applicato a `AI_BRIDGE_EA.mq4`. Richiede autorizzazione e test MQL4 prima dell'applicazione.

---

**Nessuna modifica al codice è stata effettuata.**
**Nessuna sessione, processo o container è stato terminato.**
**Nessun file è stato spostato, rinominato o sovrascritto.**
**Candidata NON promossa. Sistema NON pronto per MT4 reale.**

**Firma**: Kilo (esecutore tecnico)
**Data**: 2026-12-01 19:19 UTC
