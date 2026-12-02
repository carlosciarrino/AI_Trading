# RAPPORTO RECUPERO AUDIT POST-BLOCCO

**Data**: 2026-12-01 19:11 UTC
**Esecutore**: Kilo
**Tipo**: Recupero, verifica e diagnosi in sola lettura. Nessuna modifica al codice.
**Cartella**: `/home/carlo/Progetti/AI_Trading_candidate`

---

## 1. STATO EFFETTIVO DEL PROGETTO

### 1.1 Posizione nel ciclo di incarichi

| Area | Stato |
|------|-------|
| Incarichi 08.00–08.10 | COMPLETATI (verificato da piano e rapporti) |
| Incarico 08.11 | COMPLETATO (audit diagnostico, sola lettura) |
| Incarico 08.12-A | COMPLETATO (analisi tecnica, sola lettura) |
| Incarico 08.12-B | COMPLETATO (modifica codice, test 103/103 PASS) |
| Incarico 08.12-C | COMPLETATO (collaudo MQL4/Wine isolato, parziale) |
| Incarico 08.12-C2 | COMPLETATO (correzione diagnosi, shim isolato) |
| Incarico 08.12-D | COMPLETATO (verifica FileRename, BLOCKED su MQL4 reale) |
| Incarico 08.13 | EVIDENZA PARTIALE (rapporto trovato in percorso corrotto) |

### 1.2 Ultima attività sicuramente completata

L'ultima attività sicuramente completata è **08.12-D — Verifica FileRename**, con rapporto `RAPPORTO_0812D_VERIFICA_FILE_RENAME.md` datato 2026-12-01, ore 12:11.

Prove:
- `RAPPORTO_0812D_VERIFICA_FILE_RENAME.md` presente e leggibile (110 linee).
- `collaudo_mql4_0812c/logs/rename_test_compile.log` con 4 errori `FileRename` (function not defined).
- `collaudo_mql4_0812c/logs/rename_model_run1.log` e `rename_model_run2.log` (modello 7/7 OK, riproducibile).
- `PIANO_GENERALE_RIPRISTINO_AI_TRADING.md` versione 1.15 (aggiornato dopo 08.12-D).
- Backup `.pre_0812d` per `PIANO_GENERALE_RIPRISTINO_AI_TRADING.md` e `RAPPORTO_0812C_COLLAUDO_MQL4_WINE.md`.

### 1.3 Attività interrotte o non verificabili

| Attività | Stato | Motivo |
|----------|-------|--------|
| Incarico 08.13 — Validazione integrata | INTERRUPTED | Rapporto `RAPPORTO_0813_VALIDAZIONE_INTEGRATA.md` trovato solo in percorso corrotto `</rfl:parameter>home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0813_VALIDAZIONE_INTEGRATA.md` (directory `<` creata alle 11:50, contenente il rapporto). Non esiste al percorso corretto di radice. |
| Compilazione EA completo su MT4 reale | BLOCKED | `terminal.exe` assente. MetaEditor 5 (MQL5) non compila `FileRename`. |
| Esecuzione `RENAME_TEST.mq4` su MT4 reale | BLOCKED | Runtime MQL4 assente. |
| Test MQL4 live (atomicità rename) | NOT TESTED | Richiede `terminal.exe` autorizzato. |
| Sessioni tmux attive | RILEVATE | 13 sessioni tmux (ai_workforce, supervisor, agenti vari) in esecuzione da 2026-11-30, ma puntano a `/home/carlo/Progetti/AI_Trading/` (progetto ORIGINALE, non candidato). Nessuna sessione tmux per il candidato. |
| Processi orchestrator/supervisor | ATTIVI | PID 3102 (orchestrator), PID 3107 (supervisor) in esecuzione su `/home/carlo/Progetti/AI_Trating/` (originale). |

### 1.4 File modificati e riscontri

File modificati nel lavoro corrente (rispetto a HEAD di git `main`):

| File | Stato | Backup | Note |
|------|-------|--------|------|
| `AI_BRIDGE_EA.mq4` | MODIFICATO | `.pre_0812b` (MD5: ccea5f3bdce74ad3c488e267271311c7) | Aggiunti: `FileRename` (linea 159), `g_processed[]`, `LoadProcessed`, `SaveProcessed`, `AppendResult`, `ProcessCommand`, coda comandi con dedup. `UpdateOrdersFile` passa da scrivitura diretta a tmp+delete+rename. |
| `orders_manager.py` | MODIFICATO | `.pre_0812b` (MD5: 82aab419cf497541f4747e0dba12c7ab) | Aggiunto `read_orders_safe`. Scrittura atomica temp+rename (Python). |
| `orchestrator.py` | MODIFICATO | `.pre_0812b` (MD5: 2aba8b1dcf9bc0f225153c6feeef8789) | `send_close_command` usa coda con ID + ack. |
| `supervisor_agent.py` | MODIFICATO | `.pre_0812b` (backup creato, MD5 non riportato nel rapporto) | Aggiunta `check_output_semantics` + `insufficient_output`. Gap procedurale: backup non fatto prima della modifica, ricostruito dopo. |
| `command_queue.py` | NUOVO | — | Coda comandi append-only con flock, ID univoci, dedup, ack. |
| `ea_sim.py` | NUOVO | — | Simulatore EA per test (unico writer atomico). |
| `test_0812b_orders.py` | NUOVO | — | 12 test gestione ordini. |
| `test_0812b_supervisor.py` | NUOVO | — | 8 test supervisor semantico. |
| `diagnostica_0811/diag_race_0812b.py` | NUOVO | — | Confronto vecchio/nuovo pattern concorrenza. |
| `PIANO_GENERALE_RIPRISTINO_AI_TRADING.md` | MODIFICATO | `.pre_0812b`, `.pre_0812c`, `.pre_0812c2`, `.pre_0812d` | Versione 1.15. Sezioni 08.12-A attraverso 08.12-D aggiunte. |

File creati durante 08.12-C / 08.12-D (isolato, non operativi):

| File | Percorso | Note |
|------|----------|------|
| `QUEUE_TEST.mq4` | `collaudo_mql4_0812c/src/` | Compilato 0 errori, EX4 prodotto. Logica coda/dedup MQL4. |
| `AI_BRIDGE_EA_TEST.mq4` | `collaudo_mql4_0812c/src/` | 4 errori (Account* + FileRename), EX4 non prodotto. |
| `AI_BRIDGE_EA_SHIM.mq4` | `collaudo_mql4_0812c/src/` | EA completo + shim 4 built-in. Compilato 0 errori, EX4 28 KB. Shim NON applicato all'EA operativo. |
| `RENAME_TEST.mq4` | `collaudo_mql4_0812c/src/` | Test FileRename MQL4, NON eseguito (manca terminal.exe). |
| `rename_model.py` | `collaudo_mql4_0812c/` | Modello filesystem Python (NON MQL4), 7/7 OK. |
| `metaeditor.exe`, `metaeditor_new.exe` | `collaudo_mql4_0812c/` | Binari MetaEditor 5 (MQL5) isolati. |
| `prefix/` | `collaudo_mql4_0812c/` | Prefix Wine isolato. |

### 1.5 Anomalie rilevate durante l'audit

| # | Anomalia | Severità | Dettaglio |
|---|----------|----------|-----------|
| A1 | Rapporto 08.13 in percorso corrotto | ALTA | `RAPPORTO_0813_VALIDAZIONE_INTEGRATA.md` esiste solo sotto `</rfl:parameter>home/carlo/Progetti/AI_Trading_candidate/` (directory `<` + `rfl:parameter>home/...`), non a livello radice. Probabile scrittura errata durante interruzione sessione. |
| A2 | Sessioni tmux su progetto originale | MEDIA | 13 sessioni tmux attive da 2026-11-30 puntano a `/home/carlo/Progetti/AI_Trading/` (originale), non al candidato. Processi orchestrator e supervisor attivi sull'originale. |
| A3 | `supervisor_agent.py` senza backup prima modifica | MEDIA | Rapporto 08.12-B §7: backup non eseguito prima della modifica; ricostruito dopo invertendo le aggiunte. Nessun ripristino di produzione eseguito. |
| A4 | Piano tabella stati incoerente | BASSA | Tabella stati (righe 152-166) riporta 08.11 e 08.12 come "IN ATTESA", ma esistono rapporti e sezioni per 08.12-A through 08.12-D. |
| A5 | Directory `</` nel working tree | BASSA | Directory di sistema con percorso `</rfl:parameter>home/...` presente nel working tree di git, artefatto di interruzione. |

---

## 2. RISULTATI DELLE VERIFICHE

### 2.1 Controllo specifico FileRename / FileMove

Tutte le occorrenze trovate nel codice:

| File | Linea | Contesto | Tipo |
|------|-------|----------|------|
| `AI_BRIDGE_EA.mq4` | 159 | `FileRename(tmp_file, orders_file);` | Operativo, richiede built-in MQL4 |
| `AI_BRIDGE_EA.mq4` | — | Nessuna definizione funzione `FileRename` | Relia su built-in MQL4 assente in MetaEditor 5 |
| `AI_BRIDGE_EA.mq4.pre_0812b` | — | `FileRename` assente | Backup originale (pre-08.12-B) |
| `collaudo_mql4_0812c/src/AI_BRIDGE_EA_SHIM.mq4` | 9 | `bool FileRename(string old, string neu) { ... }` | Shim di emulazione (solo test isolato) |
| `collaudo_mql4_0812c/src/AI_BRIDGE_EA_SHIM.mq4` | 166 | `FileRename(tmp_file, orders_file);` | Usa lo shim |
| `collaudo_mql4_0812c/src/AI_BRIDGE_EA_TEST.mq4` | 159 | `FileRename(tmp_file, orders_file);` | Test, non compila (errore 168) |
| `collaudo_mql4_0812c/src/probe.mq4` | 9 | `FileRename("x.txt", "z.txt");` | Probe isolato |
| `collaudo_mql4_0812c/src/RENAME_TEST.mq4` | 46, 51, 56, 61 | 4 chiamate `FileRename` | Test MQL4, non eseguito |
| `collaudo_mql4_0812c/rename_model.py` | 6 | Riferimento testuale a FileRename | Modello Python (NON MQL4) |

Non sono state trovate occorrenze di `FileMove` in nessun file.

**Funzione realmente utilizzata dall'EA**: `FileRename(tmp_file, orders_file)` alla linea 159 di `AI_BRIDGE_EA.mq4`, preceduta da `FileDelete(orders_file)` alla linea 158.

**Compatibilità con MQL4**: `FileRename` è un built-in MQL4 standard, ma:
- MetaEditor 5 (disponibile in `collaudo_mql4_0812c/`) NON lo definisce → errore 168 "function not defined" (4 occorrenze in `RENAME_TEST.mq4`).
- Lo shim in `AI_BRIDGE_EA_SHIM.mq4` lo emula con `FileDelete(neu) + FileOpen(old, READ) + FileOpen(neu, WRITE) + copia + FileClose + FileDelete(old)`, ma NON è applicato all'EA operativo.
- L'atomicità reale su MT4/Wine è **NOT TESTED**.

**Conclusione errata nei rapporti precedenti**: Nessuna conclusione errata trovata. I rapporti 08.12-C, 08.12-C2 e 08.12-D dichiarano correttamente che `FileRename` è NOT TESTED su MQL4 reale e che lo shim è solo prova isolata.

**Stato scrittura temporanea e sostituzione**:
- `AI_BRIDGE_EA.mq4` linee 157-159: scrive `orders.json.tmp`, chiude handle, poi `FileDelete(orders_file)` + `FileRename(tmp_file, orders_file)`.
- Finestra di vulnerabilità: tra `FileDelete` e `FileRename`, `orders.json` non esiste (finestra di file assente).
- Modello Python `rename_model.py` scenario s7 verifica che con `os.replace` (rename atomico POSIX) non ci siano osservazioni di file mancante, ma MQL4 `FileDelete` + `FileRename` sono due operazioni separate con finestra intermedia.

### 2.2 Verifiche test Python

| Test | Risultato | Fonte |
|------|-----------|-------|
| `py_compile` 49 file Python | 49/49 OK | RAPPORTO_0813 |
| `test_0808_unit.py` | 63/63 PASS | RAPPORTO_0813 |
| `test_0812b_orders.py` | 12/12 PASS | RAPPORTO_0813, RAPPORTO_0812B |
| `test_0812b_supervisor.py` | 8/8 PASS | RAPPORTO_0813, RAPPORTO_0812B |
| `test_0807_integration.py` | 8/8 PASS | RAPPORTO_0813 |
| `test_0810_collaudo.py` | 12/12 PASS | RAPPORTO_0813 |
| Regressione 08.07–08.10 | 83/83 PASS | RAPPORTO_0812B |
| Totale 08.12-B | 103/103 PASS | RAPPORTO_0812B |
| Concorrenza (vecchio pattern) | 3438 empty / 218 ok | RAPPORTO_0812B §4.3 |
| Concorrenza (nuovo pattern) | 0 empty / 1227 ok | RAPPORTO_0812B §4.3 |

### 2.3 Verifiche MQL4/Wine

| Test | Risultato | Fonte |
|------|-----------|-------|
| Compilazione `QUEUE_TEST.mq4` | 0 errori, 0 warning, EX4 prodotto | RAPPORTO_0812C §2.2 |
| Compilazione `AI_BRIDGE_EA_TEST.mq4` | 4 errori (Account* x3 + FileRename), EX4 NON prodotto | RAPPORTO_0812C §2.1 |
| Compilazione `AI_BRIDGE_EA_SHIM.mq4` | 0 errori, 0 warning, EX4 28422 byte | RAPPORTO_0812C §8.3 |
| Compilazione `RENAME_TEST.mq4` | 4 errori `FileRename` function not defined | `logs/rename_test_compile.log` |
| Built-in mancanti in MetaEditor 5 | `AccountMarginLevel`, `AccountInteger`, `AccountString`, `FileRename` | RAPPORTO_0812C §8.2 |
| Esecuzione `.ex4` senza terminal.exe | BLOCKED (non è PE, exit 0 nessun effetto) | RAPPORTO_0812D §3 |
| Modello filesystem `rename_model.py` | 7/7 OK, riproducibile (run1/run2) | RAPPORTO_0812D §4 |

---

## 3. PROBLEMI E CONTRADDIZIONI INDIVIDUATE

| # | Problema | Classificazione | Evidenza |
|---|----------|-----------------|----------|
| P1 | Atomicità `FileRename` MQL4 non verificata | NOT TESTED | `terminal.exe` assente; MetaEditor 5 non compila `FileRename`; modello Python NON è prova MQL4 |
| P2 | Finestra file assente tra `FileDelete` e `FileRename` | RISCOPERTO | `AI_BRIDGE_EA.mq4:158-159` — delete poi rename, finestra in cui `orders.json` manca |
| P3 | Shim `FileRename` non applicato all'EA operativo | NOT APPLIED | `AI_BRIDGE_EA_SHIM.mq4` esiste in `collaudo_mql4_0812c/` ma non è copiato su `AI_BRIDGE_EA.mq4` |
| P4 | Rapporto 08.13 in percorso corrotto | ANOMALIA | File esiste solo sotto `</rfl:parameter>home/...`, non a livello radice |
| P5 | Tabella stati piano incoerente | INCONSISTENZA | Righe 152-166: 08.11 e 08.12 = "IN ATTESA", ma sezioni 08.12-A through 08.12-D esistono nel piano |
| P6 | `supervisor_agent.py` modificato senza backup iniziale | GAP PROCEDURALE | Rapporto 08.12-B §7 ammette il gap; backup ricostruito dopo |
| P7 | Sessioni tmux su progetto originale | ATTIVO SU ORIGINALE | Processi orchestrator (PID 3102) e supervisor (PID 3107) su `/home/carlo/Progetti/AI_Trading/` |
| P8 | Pesi doc vs codice non allineati | FAIL (doc) | Codice: 0.10/0.15/0.15/0.30/0.30; Doc: 0.20/0.20/0.15/0.25/0.20 (AUDIT_0811, RAPPORTO_0812A) |
| P9 | Race condition MQL4 live | NOT TESTED | Richiede MT4/Wine operativo (non autorizzato) |

---

## 4. RISCHI ANCORA APERTI

| # | Rischio | Classificazione | Descrizione |
|---|---------|-----------------|-------------|
| R1 | Scrittura atomica `orders.json` su MQL4 reale non verificata | NOT TESTED | `FileDelete` + `FileRename` ha finestra di file assente; comportamento su MT4/Wine sconosciuto |
| R2 | Race condition EA↔Python su MT4 reale | NOT TESTED | Coda comandi implementata e testata in Python, ma MQL4 non compilato/testato live |
| R3 | `FileRename` built-in assente nel compilatore disponibile | BLOCKED | MetaEditor 5 non definisce `FileRename`; shim non applicato all'EA operativo |
| R4 | Pesi decisione non allineati doc/codice | FAIL (documentazione) | Proprietario deve decidere quale set usare |
| R5 | experience_agent no-op | INCONCLUSIVE | Peso 0.30 inutilizzato; funzione ambigua |
| R6 | Supervisor gap semantico parzialmente risolto | FAIL (residuo) | Validazione semantica aggiunta in 08.12-B, ma copertura formale limitata |
| R7 | Sessioni tmux attive su progetto originale | MEDIA | Processi in esecuzione sull'originale, non sul candidato; rischio di confusione operativa |
| R8 | Rapporto 08.13 non salvato in percorso corretto | ALTA | Evidenza dell'incarico 08.13 in percorso corrotto, non recuperabile normalmente |

---

## 5. PUNTO DI RIPRESA

Il punto esatto dal quale sarà possibile riprendere:

**Incarico 08.13 — Validazione integrata e miglioramento AI Trading Candidate**

Stato attuale:
- Tutti i test Python (103/103) passano.
- Tutti i backup `.pre_0812b` presenti e verificabili.
- Il rapporto 08.13 esiste in percorso corrotto; deve essere ricreato o spostato a livello radice.
- Il piano versione 1.15 include sezioni 08.12-A through 08.12-D.

Prossimi passi tecnici consigliati (in ordine di priorità):

1. **Recupero rapporto 08.13**: Spostare `RAPPORTO_0813_VALIDAZIONE_INTEGRATA.md` dal percorso corrotto `</rfl:parameter>home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0813_VALIDAZIONE_INTEGRATA.md` al percorso corretto `/home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0813_VALIDAZIONE_INTEGRATA.md`. Verificare integrità (md5).

2. **Verifica backup**: Eseguire md5sum su tutti i file `.pre_0812b` e confrontare con i MD5 riportati in `RAPPORTO_0812B_CORREZIONE_GESTIONE_ORDINI.md` §3.

3. **Decisione pesi**: Proprietario deve decidere quale set pesi usare (codice 0.10/0.15/0.15/0.30/0.30 vs doc 0.20/0.20/0.15/0.25/0.20) e aggiornare documentazione o codice di conseguenza.

4. **Test MQL4 live**: Richiede autorizzazione per installare `terminal.exe` (MT4) in ambiente Wine isolato, poi eseguire `RENAME_TEST.mq4` e verificare atomicità `FileRename` reale.

5. **Shim su EA operativo**: Se si decide di procedere con lo shim, applicare `AI_BRIDGE_EA_SHIM.mq4` all'EA operativo (solo dopo autorizzazione e test MQL4).

6. **Aggiornamento piano**: Correggere tabella stati (08.11 e 08.12 non sono "IN ATTESA", sono completati o in corso).

7. **Pulizia artefatti**: Rimuovere directory `</` (percorso corrotto) dal working tree.

**Candidata NON promossa. Sistema NON pronto per MT4 reale.**

---

## 6. CLASSIFICAZIONE SINTETICA

| Verifica | Classificazione |
|----------|-----------------|
| Test Python (103/103) | PASS |
| Compilazione `QUEUE_TEST.mq4` | PASS |
| Compilazione `AI_BRIDGE_EA_SHIM.mq4` | PASS (isolato, non operativo) |
| Compilazione EA completo senza shim | BLOCKED (4 built-in mancanti) |
| `FileRename` MQL4 reale | NOT TESTED |
| Atomicità rename MQL4 | NOT TESTED |
| Modello filesystem `rename_model.py` | PASS (modello, non MQL4) |
| Esecuzione `.ex4` senza terminal.exe | BLOCKED |
| Rapporto 08.13 integrità | INCONCLUSIVE (percorso corrotto) |
| Coerenza piano/codice | FAIL (tabella stati incoerente) |
| Backup integrità | PASS (presenti, da verificare md5) |

---

**Firma**: Kilo (esecutore tecnico)
**Data**: 2026-12-01 19:11 UTC
**Prossimo aggiornamento**: Al completamento dell'incarico 08.13 o su decisione del proprietario
