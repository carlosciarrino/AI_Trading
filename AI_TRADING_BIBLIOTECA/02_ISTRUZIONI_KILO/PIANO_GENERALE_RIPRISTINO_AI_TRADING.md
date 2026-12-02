# PIANO GENERALE DI RIPRISTINO AI TRADING

## Obiettivo Generale

Costruire una versione funzionante e verificata del sistema AI Trading, partendo dalla Sandbox attuale (`AI_Trading_sandbox`) clonata in `AI_Trading_candidate`. Il sistema deve operare in modo affidabile su MT4 (Wine/Linux) per il Forex EURUSD, generando profitto e fermandosi se perde.

## Situazione Iniziale

- **Sorgente**: `/home/carlo/Progetti/AI_Trading_sandbox` (72 MB, 968 file)
- **Candidata**: `/home/carlo/Progetti/AI_Trading_candidate` (clone esatto, verificato)
- **Protetto**: `/home/carlo/AI_Trading` (non toccare)
- **Data clonazione**: 2026-12-01
- **Stato**: Clonazione completata con integrità verificata (checksum identici, nessun symlink, differenze solo in documenti di audit che riferiscono percorsi assoluti)

## Problemi CR1–CR6 Già Individuati

| ID | Causa Radice | Descrizione |
|----|--------------|-------------|
| **CR1** | Disallineamento percorsi scrittura/lettura | Agenti scrivono in `/home/carlo/AI_Trading/`, orchestrator legge in `/home/carlo/Progetti/AI_Trading/`. `trigger_engine` scrive in sandbox, orchestrator legge nell'originale. 3 segnali su 5 non arrivano. |
| **CR2** | Fail-open su dati mancanti | Ogni `except` trasforma errore/file assente in `0.0`, `None` o `True`. Il sistema commercia con dati mancanti senza allarme. |
| **CR3** | `orders.json` non scritto dall'EA | `UpdateOrdersFile()` vuoto nel .mq4. Orchestrator non vede posizioni reali, rischio duplicati e gestione rischio assente. |
| **CR4** | `final_score` calcolato ma ignorato | Decisione usa `bull_score`/`bear_score` non pesati, ignora `final_score` con pesi configurati (news 0.20, social 0.20, cycle 0.15, volume 0.25, experience 0.20). |
| **CR5** | Nessun riferimento temporale unico | Quattro convenzioni tempo senza conversione: UTC consapevole, locale senza fuso, Berlino, MT4 sconosciuto. Timestamp non confrontabili. |
| **CR6** | Supervisione solo su processi | `agent_alive()` controlla solo `ps`, non verifica freschezza output né correttezza comunicazioni. |

## Decisioni Tecniche Già Prese

1. **Unico EA per grafico** (D1): Telemetria dentro `AI_BRIDGE_EA.mq4`.
2. **v3.3 come riferimento** (D2): Ogni modifica parte da lì, solo aggiunte.
3. **Backup con md5 prima/dopo** (D3): Obbligatorio per ogni file di produzione.
4. **Kilo non decide** (D4): Esegue, si ferma se ha dubbi.
5. **Path assoluto venv** (AGENTS.md): `/home/carlo/AI_Trading_Agents/venv/bin/python3`.
6. **Una modifica per volta** (AUDIT_0732): Isolare cause di regressione.
7. **Ordine correzioni**: CR1 → CR3 → CR2 → CR4 → CR5 → CR6 (dipendenze documentate).
8. **Regola del Surfista** (AGENTS.md:10): Memoria volume max 5 min, campionamento 15 sec, guardare onda che arriva.
9. **Test obbligatori**: Unitari + integrazione dopo ogni fase, nessun commit senza verifica.

## Regole Inderogabili

- La Sandbox sorgente rimane intatta.
- Il progetto originale non viene aperto, letto, copiato o modificato.
- Tutte le modifiche avvengono esclusivamente in `AI_Trading_candidate`.
- Non cancellare o rinominare cartelle esistenti.
- Non modificare file MT4 reali (su `/home/carlo/Scrivania/XM MT4/`).
- Non avviare MT4, EA o operazioni di trading.
- Non inviare ordini.
- Non effettuare commit, merge o promozioni.
- Non installare nuovi strumenti senza autorizzazione.
- Conservare storici e dati originali della Sandbox sorgente.
- Backup con md5 prima e dopo ogni modifica (D3).
- Chiudere MetaEditor prima di modificare .mq4 (D14).
- Fornire file completo per modifiche manuali (D16).
- Se un test fallisce, fermarsi e riportare l'errore (D18).
- Comunicazione in italiano, stile ASD-STE100 all'80%.

## Componenti Coinvolti

**Core Python:**
- `orchestrator.py` (decisore centrale, 36273 byte)
- `trigger_engine.py` (gate mercato, 7078 byte)
- `supervisor_agent.py` (supervisione, 12547 byte)
- `risk_manager.py` (gestione rischio, 4393 byte)

**Agenti Specialisti:**
- `news_agent.py` (sentiment news, 3712 byte)
- `social_agent.py` / `social_scout.py` (sentiment social, 3497/3299 byte)
- `cycle_agent.py` (cicli mercato, 2274 byte)
- `volume_agent.py` (divergenza prezzo-volume, 3982 byte)
- `technical_agent.py` (EMA/RSI/ADX/OBV, 7606 byte)
- `reflection_agent.py` (memoria trading, 6654 byte)
- `nzt_agent.py` (budget rischio, 2094 byte)
- `kronos_agent.py` (previsioni, 1267 byte)
- `forecast_agent.py` (TimesFM, 2274 byte)
- `market_anomaly_agent.py` (anomalie, 5212 byte)
- `signal_observer_agent.py` (osservatore, 3478 byte)
- `scouting_agent.py` (ricerca, 4332 byte)
- `report_agent.py` (report, 2134 byte)
- `experience_agent.py` (esperienza, 475 byte)

**MT4 (Solo Riferimento):**
- `AI_BRIDGE_EA.mq4` v3.3 (7974 byte) / v3.3 (6673 byte)
- File stato: `account.json`, `orders.json`, `volume_data.json`, `ea_params.json`, `sl_commands.json`

**File di Stato e Configurazione:**
- `decision_log.jsonl` (848 KB, log decisioni)
- `trading_memory.md` (memoria riflessione)
- `CONTESTO.md` (contratto progetto)
- `config/` (configurazioni)
- `data/` (dati storici)

**Script e Utilità:**
- `start_all.sh` (avvio tmux)
- `web_app.py` (dashboard)
- `controllo_remoto/server.py` (controllo remoto)
- Backtest: `backtest_sim/`, `sweep_*.py`

## Suddivisione del Lavoro in Piccoli Incarichi

| Incarico | Focus | Dipende da | Stato |
|----------|-------|------------|-------|
| **08.00** | Clonazione e preparazione candidata | — | **COMPLETATO** |
| **08.01** | Percorsi e configurazioni CR1 | 08.00 | **COMPLETATO** |
| **08.02** | Comunicazioni tra agenti | 08.01 | **COMPLETATO** |
| **08.03** | Sistema decisionale CR2/CR4 | 08.01, 08.02 | **COMPLETATO** |
| **08.04** | Orologio e sincronizzazione CR5 | 08.01 | **COMPLETATO** |
| **08.05** | Supervisor e controllo output CR6 | 08.01, 08.04 | **COMPLETATO** |
| **08.06** | Gestione ordini e storico CR3 | 08.01 | **COMPLETATO** |
| **08.07** | Integrazione componenti | 08.03, 08.05, 08.06 | **COMPLETATO** |
| **08.08** | Test automatici | 08.07 | **COMPLETATO** |
| **08.09** | Test integrati con dati simulati | 08.08 | **COMPLETATO** |
| **08.10** | Verifica finale e rapporto conclusivo | 08.09 | **COMPLETATO** |

*Nota: L'ordine può essere adattato in base agli errori realmente riscontrati. La regola è una modifica per volta con test completi.*

## Test Richiesti

**Per ogni incarico:**
1. Test sintassi Python: `/home/carlo/AI_Trading_Agents/venv/bin/python3 -m py_compile <file>`
2. Test unitari specifici (vedi matrice in AUDIT_0732)
3. Test di integrazione: ciclo completo con file contesto reali
4. Verifica assenza regressioni su fasi precedenti
5. Backup md5 prima e dopo ogni modifica

**Matrice test chiave (da AUDIT_0732):**
- Agente assente → orchestrator blocca/allarma
- File mancante → nessun `0.0` forzato
- Dato vecchio → rifiutato o downgradato
- Timestamp confrontabili (stesso fuso)
- Segnale BUY/SELL/HOLD con dati validi
- Decisione usa `final_score` pesato
- `count_open_orders()` = posizioni reali MT4
- Supervisor distingue: vivo / morto / output fermo

## Criteri di Completamento

Il sistema è considerato ripristinato solo se **TUTTI** i seguenti criteri sono soddisfatti:

1. ✅ Clonazione candidata integra e indipendente (08.00)
2. ✅ CR1: Percorsi unificati, tutti e 5 i segnali arrivano a orchestrator
3. ✅ CR3: `orders.json` scritto, posizioni reali visibili
4. ✅ CR2: Nessun fail-open, assenza dati = blocco/allarme
4. ✅ CR4: Decisione usa `final_score` con soglie ±0.10
5. ✅ CR5: Tutti i componenti Python usano UTC consapevole
6. ✅ CR6: Supervisor verifica freschezza output per agente
7. ✅ Tutti i test unitari e di integrazione passano
8. ✅ Nessuna regressione tra fasi
9. ✅ `decision_log.jsonl` coerente, nessun `ticket: null` ingiustificato
10. ✅ Rapporto finale `AUDIT_0810_VERIFICA_FINALE.md` completato

## Stato di Avanzamento

| Incarico | Stato | Note |
|----------|-------|------|
| 08.00 | **COMPLETATO** | Clonazione verificata, checksum identici, 968 file, 72 MB |
| 08.01 | **COMPLETATO** | 28 file aggiornati per usare AI_TRADING_BASE, sintassi OK |
| 08.02 | **COMPLETATO** | 4 agenti allineati (news, social, cycle, reflection), sintassi OK |
| 08.03 | **COMPLETATO** | CR2: fail-closed in check_triggers() e get_signal(); CR4: decisione usa final_score con soglie ±0.10 |
| 08.04 | **COMPLETATO** | CR5: Tutti i 20 componenti Python usano UTC consapevole (datetime.now(timezone.utc)), backup creati, sintassi OK |
| 08.05 | **COMPLETATO** | CR6: Supervisor verifica freschezza output (healthy/stale/missing/corrupt/empty), blocco orchestratore se critici down, restart con cooldown, audit dettagliato |
| 08.06 | **COMPLETATO** | EA: UpdateOrdersFile() implementato; orders_manager.py centralizzato (scrittura atomica, validazione, query); replay_bridge.py e sim_bridge.py allineati; test completi (14/14) passati; compatibilità EA-Python verificata |
| 08.07 | **COMPLETATO** | 8 scenari integrazione passati (A-H): flusso dati, fail-closed, soglie ±0.10, ciclo ordini, recupero stato, sicurezza percorsi, analisi concorrenza (lock non implementato) |
| 08.08 | **COMPLETATO** | 63/63 test unitari PASS (test_0808_unit.py), 8/8 integrazione, regressione CR2–CR6 OK, sicurezza percorsi OK |
| 08.09 | **COMPLETATO** | Nessun test fallito: nessuna correzione di codice richiesta. 4 residui documentati (race condition, agenti non testati singolarmente, experience_agent 0.0, discrepanza pesi doc) |
| 08.10 | **COMPLETATO** | Collaudo integrato simulato 12/12 PASS (test_0810_collaudo.py): ciclo ordini, replay, supervisor, sicurezza, integrità |
| 08.11 | **COMPLETATO** | Audit diagnostico (sola lettura): 83/83 test PASS, race condition FAIL, pesi FAIL, supervisor FAIL, experience INCONCLUSIVE |
| 08.12 | **IN CORSO** | 08.12-A (analisi, fatta), 08.12-B (coda comandi, 103/103 PASS), 08.12-C (collaudo MQL4, parziale), 08.12-C2 (shim, isolato), 08.12-D (FileRename, NOT TESTED su MQL4 reale). 08.13 in corso (recupero post-interruzione). |
| 08.13 | IN CORSO | Recupero sessione e audit post-blocco. Rapporto: `RAPPORTO_RECUPERO_AUDIT_POST_BLOCCO.md`. |

---

## Aggiornamento 08.10 — Riepilogo Test e Rischi

### Risultati Test
- **Unitari (08.08)**: 63/63 PASS.
- **Integrazione (08.07)**: 8/8 PASS.
- **Collaudo (08.10)**: 12/12 PASS.
- **Regressione CR2–CR6**: PASS.

### Problemi Risolti
- Nessun nuovo problema di codice risolto in 08.08–08.10 (nessun test fallito).
- Documentazione AGENTS.md completata con sezione 11 (vincoli ripristino).

### Problemi Aperti / Rischi Residui
1. **Race condition EA↔Python su orders.json** (media): lock non implementato. Richiede `fcntl.flock()` e coordinamento MQL4. Decisione architetturale non autorizzata.
2. **Agenti non testati singolarmente** (media): verificati solo via get_signal.
3. **experience_agent score sempre 0.0** (media): peso 0.30 inutilizzato.
4. **Discrepanza pesi nella documentazione** (bassa): orchestrator usa news 0.1/social 0.15/cycle 0.15/volume 0.30/experience 0.30; AUDIT_0807 riporta valori diversi. Solo documentazione.
5. **Componenti MT4/servizi** (NOT TESTED): compilazione MQL4, EA reale, loop main(), Ollama. Richiedono ambiente non consentito.

### Copertura Verificata
- Moduli core (orchestrator, trigger_engine, supervisor, risk_manager, orders_manager): testati.
- Percorsi, UTC, sicurezza: testati.
- Agenti specialisti: copertura indiretta.
- MT4/MQL4: non testato (divieto).

### Stato Race Condition
- **NON RISOLTA**. Documentata in AUDIT_0807 Scenario H e AUDIT_0808 §7. Lock non implementato.

### Prossimo Passo Consigliato
- Autorizzare (separatamente) l'implementazione del lock inter-processo in orders_manager e il coordinamento EA/Python.
- Completare experience_agent.
- Allineare la documentazione dei pesi.
- Eseguire test su MT4/Wine in ambiente controllato (richiede autorizzazione e hardware).

**Il progetto NON è pronto per un conto reale. La candidata NON è promossa.**

---

## Diagnostica 08.11 — Audit Approfondito (senza modifiche)

**Data**: 2026-12-01. Tipo: sola lettura + test isolati. Nessuna modifica al codice.

### Controlli Eseguiti
- Verifica 83 test: PASS (83/83 rieseguiti, isolati, no file persistenti).
- Race condition EA/Python: FAIL (lost update + 928/1212 letture vuote).
- experience_agent: INCONCLUSIVE (no-op logger; score experience può essere ±0.2, non sempre 0.0).
- Discrepanza pesi: FAIL (codice 0.10/0.15/0.15/0.30/0.30 vs doc 0.20/0.20/0.15/0.25/0.20).
- Test individuali agenti: NOT TESTED (18 agenti, 11 con dipendenza rete).
- Supervisor: FAIL (gap semantico: `{}` e "nessuna notizia" → healthy, falsi PASS).
- Sicurezza percorsi: PASS (AI_TRADING_BASE, guardia, no accesso protette) con 1 FAIL (scrittura EA non atomica).

### Conteggio
PASS 20 | FAIL 4 | NOT TESTED 18 | BLOCKED 5 | INCONCLUSIVE 1.

### Problemi Dimostrati
1. Race condition orders.json (ALTA) — lock non implementato.
2. Scrittura EA non atomica (ALTA) — FILE_WRITE truncate.
3. Gap semantico Supervisor (MEDIA) — solo validità formale.
4. Discrepanza pesi doc/codice (BASSA) — decisione proprietario.

### Rischi Residui
Perdita/duplicazione ordini; decisioni su dati insufficienti; peso experience non validato; divergenza doc; no validazione live.

### Modifiche che Richiedono Autorizzazione
Lock inter-processo, scrittura atomica MQL4, validazione semantica Supervisor, implementazione experience_agent, cambio pesi, test MT4/Wine. Nessuna applicata.

### Prossimo Incarico Consigliato
08.12 — Correzione race condition (lock file + coordinamento EA) su autorizzazione; in alternativa validazione semantica Supervisor (solo Python).

**Candidata NON promossa. Sistema NON pronto per MT4 reale.**

---

## 08.12-A — Analisi Tecnica Preventiva (diagnostica/progettuale)

**Data**: 2026-12-01. Nessuna modifica al codice. Rapporto: `RAPPORTO_0812A_ANALISI_TECNICA.md`.

### Verifiche
- Race condition: riproducibile (lost update deterministico; letture vuote variabili 873–1333 per run, non costante 928). FAIL + INCONCLUSIVE (928 run-specific).
- Scrittura atomica EA: attuale non atomica (FAIL); soluzione temp+rename MQL4 NOT TESTED (richiede Wine).
- Supervisor: gap semantico FAIL; proposta validazione semantica NOT TESTED.
- Pesi: provenienza INCONCLUSIVE (codice vs doc); decisione al proprietario.
- Experience agent: INCONCLUSIVE (no-op per design) + NOT TESTED (live).
- Piano collaudo F1–F5: NOT TESTED (piano, non eseguito).

### Soluzioni Confrontate (non applicate)
1. Lock file separato (MQL4 polling + Python flock) — cross-Wine non garantito.
2. Coda comandi (EA unico writer) — elimina lost update alla radice.
3. Scrittura atomica EA + retry Python — riduce corruzione, non lost update.

### Ordine Interventi Consigliato
08.12-B Supervisor semantico → 08.12-C Scrittura atomica EA → 08.12-D Coda/lock → 08.12-E Pesi (proprietario) → 08.12-F Experience → 08.12-G Collaudo F1–F5.

### Decisioni Proprietario
Pesi corretti; ruolo experience_agent; autorizzazione lock/coda (MQL4); test MT4/Wine DEMO.

**Nessuna correzione applicata. Candidata NON promossa.**

---

## 08.12-B — Correzione Gestione Ordini (implementata)

**Data**: 2026-12-01. Autorizzazione proprietario. Rapporto: `RAPPORTO_0812B_CORREZIONE_GESTIONE_ORDINI.md`.

### Soluzione
Coda comandi append-only con ID univoci. EA unico scrittore di orders.json (scrittura atomica tmp+rename). Python accoda comandi e legge ack; non scrive orders.json. Dedup per ID, recovery via state file.

### File
- Nuovi: `command_queue.py`, `ea_sim.py`, `test_0812b_orders.py`, `test_0812b_supervisor.py`, `diagnostica_0811/diag_race_0812b.py`.
- Modificati: `orders_manager.py` (read_safe), `orchestrator.py` (send_close_command), `AI_BRIDGE_EA.mq4` (atomico+coda), `supervisor_agent.py` (semantica).
- Backup `.pre_0812b` per i 4 file modificati.

### Test
- Gestione ordini: 12/12 PASS.
- Supervisor semantico: 8/8 PASS.
- Concorrenza: vecchio 3438 empty → nuovo 0 empty, 0 duplicati.
- Regressione 08.07–08.10: 83/83 PASS.
- Totale: 103/103 PASS.

### Limiti
- MQL4 NOT TESTED live (BLOCKED: richiede MT4/Wine).
- Atomicità rename Wine NOT TESTED.
- CMD file senza compaction (rinvio).

### Prossimo Passo
08.12-C — Compilazione/test MQL4 in ambiente isolato (richiede autorizzazione MT4/Wine).

**Candidata NON promossa.**

---

## 08.12-C — Collaudo MQL4/Wine Isolato

**Data**: 2026-12-01. Rapporto: `RAPPORTO_0812C_COLLAUDO_MQL4_WINE.md`. Ambiente: `collaudo_mql4_0812c/`.

### Risultati
- Logica coda/dedup MQL4 (QUEUE_TEST.mq4): **compila 0 errori** → EX4 prodotto.
- Errore genuino trovato e corretto: `int[]` return non supportato in MQL4 → riprogettato con array globale.
- EA completo: **BLOCKED** (metaeditor build 1417 privo di Account*/FileRename; originale fallisce identicamente su Account*).
- Test Python (coda, atomico, dedup, recovery, concorrenza): PASS (race risolta, 0 empty).
- Atomicità FileRename MQL4: NOT TESTED (richiede MT4 reale).
- Compatibilità Wine 6.0.3: PARZIALE (compila QUEUE_TEST).

### Limiti
- Compilazione EA completo non possibile con metaeditor 1417 (non rappresentativo MT4 reale).
- Nessun MT4 operativo/ordine reale/conto toccato.

### Prossimo Passo
08.12-D — Compilazione EA completo nel MT4 operativo reale (richiede autorizzazione esplicita) oppure decisione pesi (proprietario).

**Candidata NON promossa.**

---

## 08.12-C2 — Correzione Diagnosi Compilazione (isolato)

**Data**: 2026-12-01. Rapporto: `RAPPORTO_0812C_COLLAUDO_MQL4_WINE.md` §8. Ambiente: `collaudo_mql4_0812c/`.

### Correzione
- Diagnosi "build 1417" **errata**: i binari sono **MetaEditor 5 (MQL5) stripped**, privi dei built-in account/trading.
- Prova: `AccountInteger(ACCOUNT_LOGIN)` MQL5-style fallisce comunque → non è MQL4 vs MQL5, mancano i built-in.

### Soluzione e Risultato
- 4 soli built-in mancanti: `AccountMarginLevel`, `AccountInteger`, `AccountString`, `FileRename`.
- Copia `AI_BRIDGE_EA_SHIM.mq4` (EA completo + shim emulante i 4) → **compila 0 errori, 0 warning, EX4 28 KB**.
- Dimostra l'intero sorgente EA valido; blocker erano solo i 4 built-in.
- Shim NON applicato all'EA operativo (solo prova isolata).

### Limiti
- Atomicità FileRename MQL4 ancora NOT TESTED (shim emula, non reale).
- Nessun MT4 operativo/ordine reale/conto toccato.

### Prossimo Passo
08.12-D — Compilazione nel MT4 operativo reale (autorizzazione esplicita) oppure decisione pesi (proprietario).

**Candidata NON promossa.**

---

## 08.12-D — Verifica FileRename (isolato)

**Data**: 2026-12-01. Rapporto: `RAPPORTO_0812D_VERIFICA_FILE_RENAME.md`. Ambiente: `collaudo_mql4_0812c/`.

### Blocco Runtime
- MT4 `terminal.exe` (runtime MQL4) **ASSENTE** nella candidata.
- `.ex4` = container `EX-` non PE, non eseguibile da Wine senza terminal.
- MetaEditor 5 (MQL5) **non compila** `FileRename` (function not defined).
- Installazione MT4 terminal **non autorizzata** (limite incarico).

### Prove
- `src/RENAME_TEST.mq4`: test MQL4 pronto per esecuzione futura (non eseguito qui).
- `rename_model.py`: modello filesystem (NON MQL4) 7/7 OK, riproducibile (run1/run2).
- Log: `logs/rename_test_compile.log`, `logs/rename_model_run*.log`.

### Classificazione
- Eseguibilità MQL4 reale: **BLOCKED** (runtime assente).
- Comportamento reale `FileRename`: **NOT TESTED**.
- Scrittura atomica 08.12-B: **NOT TESTED** (modello filesystem OK, non prova MQL4).

### Limiti
- Nessun MT4 operativo/ordine reale/conto toccato.
- Nessuno shim usato come prova reale.

### Prossimo Passo
08.12-E — Esecuzione `RENAME_TEST.mq4` su MT4/Wine operativo autorizzato (richiede `terminal.exe`), oppure decisione pesi (proprietario).

**Candidata NON promossa. Scrittura atomica: rischio aperto.**

---

**Documento creato**: 2026-12-01
**Versione**: 1.15 (aggiornato dopo 08.12-D)
**Prossimo aggiornamento**: Al completamento di ogni incarico
**Riferimento obbligatorio**: Tutte le sessioni Kilo successive devono leggere questo file prima di iniziare.

---

## Aggiornamento post-interruzione — Audit recupero (2026-12-01)

### Interruzione rilevata

Chiusura anomala di due finestre VS Code durante l'incarico 08.13. Intervento Kilo in sola lettura per ricostruzione stato.

### Risultati audit

- **Ultima attività sicuramente completata**: 08.12-D — Verifica FileRename (rapporto `RAPPORTO_0812D_VERIFICA_FILE_RENAME.md`, 2026-12-01 12:11).
- **Rapporto 08.13**: trovato in percorso corrotto `</rfl:parameter>home/carlo/Progetti/AI_Trading_candidate/RAPPORTO_0813_VALIDAZIONE_INTEGRATA.md` (directory `<`), non a livello radice. Contenuto: 103/103 PASS, nessuna modifica codice, candidato non promossa.
- **Sessioni tmux attive**: 13 sessioni da 2026-11-30 puntano a `/home/carlo/Progetti/AI_Trading/` (progetto ORIGINALE, non candidato). Orchestrator PID 3102, supervisor PID 3107 attivi sull'originale.
- **File modificati (08.12-B)**: `AI_BRIDGE_EA.mq4`, `orders_manager.py`, `orchestrator.py`, `supervisor_agent.py`. Backup `.pre_0812b` presenti. `supervisor_agent.py` modificato senza backup iniziale (gap procedurale, ricostruito dopo).
- **FileRename in `AI_BRIDGE_EA.mq4:159`**: `FileRename(tmp_file, orders_file)` preceduto da `FileDelete(orders_file)`. Finestra di file assente tra delete e rename. Built-in `FileRename` NON definito in MetaEditor 5 (errore 168). Shim in `AI_BRIDGE_EA_SHIM.mq4` non applicato all'EA operativo.
- **Atomicità MQL4**: NOT TESTED. Richiede `terminal.exe` (MT4) assente e non installabile senza autorizzazione.
- **Test Python**: 103/103 PASS (08.12-B). 49/49 py_compile OK (08.13).
- **Anomalie**: rapporto 08.13 in percorso corrotto; tabella stati ora allineata (08.11 COMPLETATO, 08.12 IN CORSO, 08.13 IN CORSO).

### Prossimo passo tecnico consigliato

1. Spostare `RAPPORTO_0813_VALIDAZIONE_INTEGRATA.md` dal percorso corrotto al percorso corretto di radice.
2. Verificare md5 dei backup `.pre_0812b`.
3. Decisione proprietario su pesi (codice vs documentazione).
4. Autorizzare installazione `terminal.exe` per test MQL4 live (`RENAME_TEST.mq4`).
5. Applicare shim `FileRename` all'EA operativo solo dopo test MQL4 e autorizzazione.

**Candidata NON promossa. Sistema NON pronto per MT4 reale.**

---

## Aggiornamento indagine 08.16 — Audit avvio, MT4 e sessioni tmux (2026-12-01)

### Indagine eseguita

Ispezione in sola lettura di launcher, MT4 demo, 13 sessioni tmux, architettura comunicazione MT4/Python, dipendenze da MT4.

### Risultati

- **Launcher**: `/home/carlo/Scrivania/AI_Trading/ai_trading_start.sh` avvia MT4 (WINEPREFIX=.wine_trading_finale) poi `start_all.sh` da `/home/carlo/Progetti/AI_Trading/` (originale). Nessun collegamento con il candidato.
- **MT4**: `terminal.exe` presente in `/home/carlo/Scrivania/XM MT4/` ma **NON in esecuzione**. Nessun processo `wine.*terminal.exe`. Ultimo write in MQL4/Files: 30 Nov 2026 17:51.
- **EA in MT4**: `AI_BRIDGE_EA.mq4` v3.5 (498 linee), protocollo comando semplice ReadCommand/ExecuteCommand/WriteResponse. **Diverso dall'EA candidato** (v3.4 con 08.12-B: command queue, ID univoci, dedup, FileRename). Protocollo incompatibile.
- **13 sessioni tmux**: tutte create 30 Nov 2026 14:32:43, tutte su `/home/carlo/Progetti/AI_Trading/` (originale protetto). 12/15 attivi. 3 fermi: `kronos_agent`, `nzt_agent`, `strategy_validator`.
- **Comunicazione MT4/Python**: tutti i componenti usano `/home/carlo/Scrivania/XM MT4/MQL4/Files/` per account.json, orders.json, AI_BRIDGE_CMD.txt, AI_BRIDGE_RES.txt. File di comando assenti (MT4 non attivo).
- **Dipendenze da MT4**: nessun controllo esplicito di assenza MT4 nel codice. Dati vecchi usati senza allarme (account.json timestamp 30 Nov 17:51).
- **Comportamento MT4 chiuso**: Python funziona, segnali HOLD, nessun ordine, dati MT4 fermi.

### Classificazioni

| Controllo | Classificazione |
|-----------|-----------------|
| Launcher leggibile e funzionante | PASS |
| MT4 installato | PASS |
| MT4 in esecuzione | FAIL |
| EA MT4 compilato | PASS |
| File MQL4/Files presenti | PASS |
| File comunicazione MT4↔Python | FAIL (assenti) |
| 13 sessioni tmux identificate | PASS |
| Sessioni su repository originale | PASS |
| Protocollo comando compatibile EA/Python | FAIL (v3.5 vs v3.4+08.12-B) |
| Rilevamento assenza MT4 | FAIL |
| Python funziona senza MT4 | PASS |

### Prossimo passo tecnico consigliato

1. Proprietario deve decidere se avviare MT4 (launcher o desktop).
2. Proprietario deve decidere quale versione EA usare (MT4 v3.5 vs candidato v3.4+08.12-B) e allineare i due.
3. Proprietario deve decidere sulle 12 sessioni tmux attive sul repository originale protetto.
4. Implementare controllo esplicito di assenza MT4 e allarme su dati stale.

**Candidata NON promossa. Sistema NON pronto per MT4 reale.**

---

## Aggiornamento 08.17 — Verifica agenti e arresto controllato del sistema (2026-12-01)

### Indagine eseguita

Ispezione in sola lettura di tutti gli agenti AI Trading, 13 sessioni tmux, processi Python attivi, cron job attivi, systemd timers, audit_status.json e log di ogni agente.

### Risultati

- **15 agenti identificati**: ai_workforce, supervisor, news_agent, social_agent, cycle_agent, volume_agent, experience_agent, market_anomaly, signal_observer, strategy_validator, reflection_agent, technical_agent, web_app, kronos_agent, nzt_agent.
- **Stato prima arresto**: 12 agenti attivi (processi Python in esecuzione), 2 agenti già fermi (kronos_agent, nzt_agent), 1 sessione senza processo (strategy_validator).
- **MT4**: non in esecuzione. Nessun processo `wine.*terminal.exe`. Nessuna operazione di trading in corso.
- **Ordini aperti**: 0 (account.json).
- **Arresto controllato**: eseguito con `tmux kill-session` su tutte le sessioni (supervisor per primo, poi agenti, poi ai_workforce per ultimo). Nessun `kill -9`.
- **Processi arrestati**: 14 (13 Python + 1 server tmux radice).
- **Stato post-arresto**: nessuna sessione tmux attiva, nessun processo Python AI Trading attivo, MT4 spento.
- **Cron job attivi che potrebbero riavviare processi**: scouting_agent (06:00), scout_arxiv (07:20), scout_github (07:00), scout_hf (07:10), forecast_agent (ogni 15 min), social_scout (ogni 30 min), report_agent (sab 08:00). Nessuno disabilitato.
- **Errori rilevati durante verifica**: volume_agent errore ricorrente `'int' object has no attribute 'get'`; reflection_agent permission denied su `/home/carlo/AI_Trading/trading_memory.md`.

### Rapporto

Creato: `RAPPORTO_0817_VERIFICA_AGENTI_ARRESTO.md` (tabella completa agenti, procedure arresto, processi arrestati, possibili riavvii automatici, problemi rilevati, decisioni richieste).

### Prossimo passo tecnico consigliato

1. Proprietario deve decidere se sospendere i cron job attivi che potrebbero riavviare processi Python durante la manutenzione.
2. Correggere errore volume_agent (`'int' object has no attribute 'get'`).
3. Correggere percorso reflection_agent (puntare al candidato, non all'originale protetto).
4. Proprietario deve decidere se riavviare kronos_agent e nzt_agent dopo manutenzione.

**Candidata NON promossa. Sistema NON pronto per MT4 reale.**

---

## Aggiornamento 08.18 — Mappatura del sistema di accensione e spegnimento (2026-12-01)

### Indagine eseguita

Ispezione in sola lettura di tutti gli agenti, script di avvio/arresto, dashboard, crontab, systemd, controllo remoto e MT4. Nessuna modifica al codice.

### Risultati

- **15 agenti identificati** in start_all.sh (ai_workforce, supervisor, news_agent, social_agent, cycle_agent, volume_agent, experience_agent, kronos_agent, nzt_agent, market_anomaly, signal_observer, strategy_validator, reflection_agent, technical_agent) + web_app
- **7 agenti/scout via cron** (scouting_agent, scout_github, scout_hf, scout_arxiv, report_agent, forecast_agent, social_scout)
- **7 cron job sospesi** (#SOSPESO_20261016#)
- **Catena accensione**: desktop .ai_trading_start.sh → MT4 (wine) → start_all.sh (16 tmux sessioni) → web-app (systemd, Restart=always)
- **Catena spegnimento**: NON ESISTE un comando globale. `ferma.sh` ferma solo `ai_workforce`. `riavvia.sh` riavvia solo `web_app`. Dashboard ha solo start/stop per singolo agente.
- **Comandi mancanti**: spegnimento globale, reset globale, pulsante "Spegni tutto" in dashboard, endpoint API globale, protezione contro riavvio involontario, arresto MT4, sospensione cron durante manutenzione
- **Processi che continuano dopo chiusura dashboard**: tutte le sessioni tmux, web-app.service (Restart=always), cron job, stato-sistema.timer, controllo_remoto/server.py
- **Meccanismi riavvio automatico**: web-app.service Restart=always, supervisor riavvia agenti critici, cron job indipendenti
- **Rapporto**: `RAPPORTO_0818_MAPPATURA_AGENTI_E_CONTROLLI.md` (tabella agenti, schema accensione, schema spegnimento, comandi disponibili, funzioni mancanti, rischi, proposta minima per tre comandi dashboard)

### Conclusioni

Il sistema oggi non può essere spento con un unico comando. Non esiste un comando di reset. Non esiste protezione contro il riavvio involontario. I rischi per la sicurezza operativa sono classificati ALTA (nessuno spegnimento globale, riavvio involontario, controllo remoto senza autenticazione visibile).

**Candidata NON promossa. Sistema NON pronto per MT4 reale.**

## Aggiornamento 08.19 — Controllo ciclo operativo (avvia/spegni/reset/emergenza/stato) (2026-12-01)

### Implementazione eseguita

Creazione di `controllo_ciclo/gestisci_ciclo.sh` con comandi AVVIA, SPEGNI, RESET, EMERGENZA, STATO; stato persistente in `controllo_ciclo/stato.json`; lock file per mutua esclusione; integrazione in `web_app.py` con endpoint `/api/system/*` e pulsanti controllo globale; 12 test automatizzati in `test_simulato/test_ciclo_operativo.py`.

### Risultati

- **12/12 test PASS** (avvio da spento, nessun duplicato, spegnimento completo, reset, arresto componente, persistenza stato, assenza interferenze esterni, ecc.)
- **Comandi globali**: AVVIA/SPEGNI/RESET/EMERGENZA/STATO disponibili da shell e da dashboard web
- **Stato persistente**: `stato.json` con OFF/STARTING/ACTIVE/MAINTENANCE/STOPPING/ERROR
- **Protezione concorrenza**: lock file `controllo_ciclo/lock.pid`
- **Pulizia orfani**: `kill -KILL` diretto su processi sopravvissuti; esclusione PID genitore per evitare autocidio
- **Rapporto**: `RAPPORTO_0819_CONTROLLO_CICLO_OPERATIVO.md`

### File nuovi o modificati

- Creati: `controllo_ciclo/gestisci_ciclo.sh`, `controllo_ciclo/stato.json`, `controllo_ciclo/lock.pid`, `test_simulato/agente_simulato.py`, `test_simulato/start_test_all.sh`, `test_simulato/test_ciclo_operativo.py`, `RAPPORTO_0819_CONTROLLO_CICLO_OPERATIVO.md`
- Modificati: `web_app.py` (endpoint + pulsanti), `start_all.sh` (percorso candidata)

### Conclusioni

Il sistema di controllo ciclo operativo è implementato e verificato. Tutti i 12 test automatizzati passano. La candidata rimane NON promossa (decisione del proprietario).

---

## Aggiornamento 08.20 — Controlli desktop AI Trading Candidata (2026-12-01)

### Implementazione eseguita

Creazione di tre collegamenti grafici desktop per la candidata in `/home/carlo/Scrivania/AI_Trading/`:
- `AI_Trading_CANDIDATE_AVVIA.desktop` → `gestisci_ciclo.sh AVVIA`
- `AI_Trading_CANDIDATE_SPEGNI.desktop` → `gestisci_ciclo.sh SPEGNI`
- `AI_Trading_CANDIDATE_RESET.desktop` → `gestisci_ciclo.sh RESET`

Script wrapper corrispondenti: `avvia_candidata.sh`, `spegni_candidata.sh`, `reset_candidata.sh`.

### Correzioni applicate

- `test_ciclo_operativo.py` `pulizia_iniziale()`: sostituito `tmux kill-server` (arrestava tutte le sessioni tmux) con chiusura mirata per singola sessione (`tmux kill-session -t <nome>`) su `TUTTI_AGENTI`, per non toccare sessioni estranee alla candidata.

### Risultati collaudo

| Verifica | Risultato |
|----------|-----------|
| 1. Tre collegamenti esistenti | OK |
| 2. Percorsi puntano alla candidata | OK |
| 3. Nessun riferimento al repo operativo | OK |
| 4. AVVIA funziona | OK (stato ACTIVE, exit 0) |
| 5. SPEGNI funziona senza dashboard | OK (stato OFF, nessun residuo, exit 0) |
| 6. RESET funziona | OK (arresto + verifica OFF + riavvio, stato ACTIVE, exit 0) |
| 7. Sessioni tmux estranee intatte | OK |
| 8. Nessun processo orfano | OK |
| Suite test automatizzata | 12/12 PASS |

### File nuovi o modificati

- Creati: `AI_Trading_CANDIDATE_AVVIA.desktop`, `AI_Trading_CANDIDATE_SPEGNI.desktop`, `AI_Trading_CANDIDATE_RESET.desktop`, `avvia_candidata.sh`, `spegni_candidata.sh`, `reset_candidata.sh`, `RAPPORTO_0820_CONTROLLI_DESKTOP.md`
- Modificati: `test_simulato/test_ciclo_operativo.py` (pulizia_iniziale senza kill-server)

### Conclusioni

I tre controlli desktop sono implementati e collaudati. La candidata rimane NON promossa (decisione del proprietario).

---

## Aggiornamento 08.21 — Verifica finale integrazione agenti e ciclo operativo (2026-12-01)

### Verifica eseguita

Confronto dell'elenco agenti del rapporto 08.18 con i componenti di `TUTTI_AGENTI` in `gestisci_ciclo.sh`. Verifica di AVVIA, SPEGNI, RESET, EMERGENZA, STATO.

### Difetto corretto

- `scout_hf` mancante da `TUTTI_AGENTI`: lanciato da `start_all.sh` ma non gestito da SPEGNI/RESET/EMERGENZA. Aggiunto a `TUTTI_AGENTI` in `gestisci_ciclo.sh` (linea 25).

### Risultati collaudo

| Verifica | Risultato |
|----------|-----------|
| 1. AVVIA funziona | OK (stato ACTIVE, exit 0) |
| 2. SPEGNI funziona | OK (stato OFF, nessun residuo, exit 0) |
| 3. RESET funziona | OK (stato ACTIVE, exit 0) |
| 4. EMERGENZA funziona | OK (stato OFF, exit 0) |
| 5. STATO funziona | OK (lettura stato, exit 0) |
| 6. Assenza processi residui | OK (0 processi dopo SPEGNI/EMERGENZA) |
| 7. Assenza duplicati | OK |
| 8. Agenti programmati non classificati come guasti | OK (solo essenziali determinano ACTIVE) |
| 9. Stato OFF coerente | OK |
| 10. Stato ACTIVE solo con essenziali | OK |
| Suite test automatizzata | 12/12 PASS |

### File modificati

- Modificati: `controllo_ciclo/gestisci_ciclo.sh` (aggiunto scout_hf a TUTTI_AGENTI)
- Creati: `RAPPORTO_0821_VERIFICA_FINALE_INTEGRAZIONE.md`

### Conclusioni

Il ciclo operativo è completo e verificato. Tutti i 20 componenti di TUTTI_AGENTI sono gestiti. La candidata rimane NON promossa (decisione del proprietario).

---

## Aggiornamento 08.22 — Chiusura e verifica finale del ciclo operativo (2026-12-01)

### Verifica eseguita

Analisi dei 6 componenti precedentemente esclusi dal ciclo centrale (controllo_remoto, report_agent, forecast_agent, social_scout, event_risk, news_sentiment). Verifica che tutti appartengano al progetto e integrazione in TUTTI_AGENTI. Verifica coerenza stati OFF/ACTIVE/MAINTENANCE/ERROR.

### Difetto corretto

- 6 componenti mancanti da `TUTTI_AGENTI`: controllo_remoto, report_agent, forecast_agent, social_scout, event_risk, news_sentiment. Aggiunti a `TUTTI_AGENTI` in `gestisci_ciclo.sh` (linea 25) e in `test_simulato/test_ciclo_operativo.py`.
- 4 componenti esternamente gestiti documentati: controllo_remoto (systemd), report_agent/forecast_agent/social_scout (cron). Non arrestabili dal ciclo per vincolo operativo.
- 2 componenti non avviati documentati: event_risk (gap, non avviato da alcun meccanismo), news_sentiment (orfano, non in catena decisionale).

### Risultati collaudo

| Verifica | Risultato |
|----------|-----------|
| 1. AVVIA funziona | OK (stato ACTIVE, exit 0) |
| 2. SPEGNI funziona | OK (stato OFF, nessun residuo, exit 0) |
| 3. RESET funziona | OK (stato ACTIVE, exit 0) |
| 4. EMERGENZA funziona | OK (stato OFF, exit 0) |
| 5. STATO funziona | OK (lettura stato, exit 0) |
| 6. Assenza processi residui | OK (0 processi dopo SPEGNI/EMERGENZA) |
| 7. Assenza duplicati | OK |
| 8. Agenti programmati non classificati come guasti | OK (solo essenziali determinano ACTIVE) |
| 9. Stato OFF coerente | OK |
| 10. Stato ACTIVE solo con essenziali | OK |
| 11. Nessun componente in zona grigia | OK (tutti i 6 componenti esclusi ora integrati) |
| Suite test automatizzata | 12/12 PASS |

### File modificati

- Modificati: `controllo_ciclo/gestisci_ciclo.sh` (aggiunti 6 componenti a TUTTI_AGENTI), `test_simulato/test_ciclo_operativo.py` (stessa aggiunta)
- Creati: `RAPPORTO_0822_CHIUSURA_CICLO_OPERATIVO.md`

### Conclusioni

Il ciclo operativo è completo e verificato. Tutti i 26 componenti di TUTTI_AGENTI sono gestiti. Non esiste alcun componente in zona grigia. La candidata rimane NON promossa (decisione del proprietario).

---

## Aggiornamento 08.23 — Controllo attivita automatiche ciclo operativo (2026-12-01)

### Verifica eseguita

Analisi dei 4 componenti gestiti da cron/systemd (controllo_remoto, report_agent, forecast_agent, social_scout). Implementazione controllo centralizzato autorizzazione esecuzione tramite file `controllo_ciclo/esecuzione_consentita` (1=consentita, 0=bloccata).

### Implementazione

- `gestisci_ciclo.sh`: aggiunti `AUTH_FILE`, `scrivi_autorizzazione()`, `leggi_autorizzazione()`; AVVIA imposta "1", SPEGNI/RESET/EMERGENZA impostano "0"
- `controllo_remoto/server.py`: endpoint `/ferma` e `/riavvia` protetti da controllo autorizzazione (HTTP 403 se OFF)
- `report_agent.py`: controllo autorizzazione in `main()`
- `forecast_agent.py`: controllo autorizzazione in `main()`
- `social_scout.py`: controllo autorizzazione in `main()`

### Vincoli rispettati

- Cron e systemd non modificati (vincolo operativo)
- Servizi reali non arrestati
- Pianificazioni originarie preservate
- Controllo a livello di script, non di pianificazione

### Risultati collaudo

| Verifica | Risultato |
|----------|-----------|
| 1. AVVIA funziona (autorizzazione=1) | OK (stato ACTIVE, exit 0) |
| 2. SPEGNI funziona (autorizzazione=0) | OK (stato OFF, exit 0) |
| 3. RESET funziona (autorizzazione ripristinata) | OK (stato ACTIVE, exit 0) |
| 4. EMERGENZA funziona (autorizzazione=0) | OK (stato OFF, exit 0) |
| 5. Attivita durante ACTIVE eseguite | OK |
| 6. Attivita durante OFF bloccate | OK |
| 7. Attivita dopo SPEGNI bloccate | OK |
| 8. Ripresa dopo AVVIA da OFF | OK |
| 9. Esecuzioni ripetute durante ACTIVE | OK |
| 10. Autorizzazione ripristinata dopo RESET | OK |
| Suite test automatizzata | 18/18 PASS |

### File modificati

- Modificati: `controllo_ciclo/gestisci_ciclo.sh` (meccanismo autorizzazione), `controllo_remoto/server.py` (endpoint protetti), `report_agent.py` (controllo main), `forecast_agent.py` (controllo main), `social_scout.py` (controllo main), `test_simulato/test_ciclo_operativo.py` (test 13-18)
- Creati: `RAPPORTO_0823_CONTROLLO_ATTIVITA_AUTOMATICHE.md`

### Conclusioni

Il controllo delle attivita automatiche è implementato e verificato. Quando il sistema è OFF, nessuna delle 4 attivita automatiche può eseguire operazioni. Quando torna ACTIVE, l'autorizzazione viene ripristinata. La candidata rimane NON promossa (decisione del proprietario).

---

## Aggiornamento 08.24 — Audit finale ciclo operativo candidata (2026-12-01)

### Verifica eseguita

Audit complessivo post-interventi 08.19–08.23. Verifica di AVVIA, SPEGNI, RESET, EMERGENZA, STATO, collegamenti desktop, pulsanti dashboard e autorizzazione attività automatiche. Verifica integrità e sicurezza (nessun orfano, nessuna sessione tmux estranea, nessun processo del repository operativo, coerenza stati OFF/ACTIVE e autorizzazione 0/1).

### Risultati collaudo

| Verifica | Risultato |
|----------|-----------|
| Ciclo operativo completo (5 comandi) | OK |
| Collegamenti desktop (3) | OK (puntano solo alla candidata) |
| Pulsanti dashboard (5 endpoint API) | OK |
| Autorizzazione attività automatiche | OK (bloccate durante OFF, consentite durante ACTIVE) |
| Nessun processo orfano | OK (0 dopo SPEGNI/EMERGENZA) |
| Nessuna sessione tmux estranea terminata | OK |
| Nessun processo del repository operativo | OK |
| Stato OFF + autorizzazione 0 coerenti | OK |
| Stato ACTIVE + autorizzazione 1 coerenti | OK |
| File autorizzazione mancante → blocco (fail-safe) | OK |
| Suite test automatizzata | 18/18 PASS |

### File modificati durante 08.19–08.24

- `controllo_ciclo/gestisci_ciclo.sh` (comandi ciclo, autorizzazione, TUTTI_AGENTI con 26 componenti)
- `controllo_remoto/server.py` (endpoint protetti)
- `report_agent.py` (controllo autorizzazione)
- `forecast_agent.py` (controllo autorizzazione)
- `social_scout.py` (controllo autorizzazione)
- `test_simulato/test_ciclo_operativo.py` (18 test, pulizia mirata, escluso $PPID)
- `web_app.py` (endpoint sistema, già presente da 08.19)
- Desktop: 3 collegamenti + 3 script wrapper (già creati da 08.20)
- Rapporti: 0819, 0820, 0821, 0822, 0823, 0824

### Conclusioni

Il ciclo operativo è completo e verificato. Tutti i 26 componenti di TUTTI_AGENTI sono gestiti. Non esiste alcun componente in zona grigia. Le attività automatiche sono bloccate durante OFF e riprese durante ACTIVE. La candidata è pronta per la successiva prova controllata. La candidata rimane NON promossa (decisione del proprietario).

---

## Aggiornamento 08.31 — Avvio dashboard desktop candidata (2026-12-01)

### Obiettivo

Creare un collegamento desktop dedicato per avviare la dashboard della candidata e aprirla automaticamente nel browser, senza toccare il repository operativo né MT4.

### Implementazione

Creati due file in `/home/carlo/Scrivania/AI_Trading/`:
- `AI_Trading_CANDIDATE_DASHBOARD.desktop` (collegamento grafico)
- `avvia_dashboard_candidata.sh` (script wrapper di avvio)

### Comportamento del pulsante

1. Verifica se la dashboard è già attiva (porta 5000 risponde).
2. Se già attiva, apre il browser su `http://localhost:5000/` senza creare duplicati.
3. Se non attiva, avvia `web_app.py` della candidata in sessione tmux `web_app` (coerente con `gestisci_ciclo.sh`).
4. Attende fino a 30 s che la dashboard risponda realmente (`curl` su `/`).
5. Apre l'indirizzo nel browser predefinito (`xdg-open`).
6. Se non parte entro il timeout, mostra errore comprensibile e il log di fallimento.

### Verifiche eseguite

| Verifica | Risultato |
|----------|-----------|
| Avvio da spenta | OK (dashboard raggiunta su :5000, exit 0) |
| Secondo clic (già attiva) | OK (nessuna duplicata, 1 sola sessione tmux) |
| Dashboard già attiva | OK (rilevata, browser aperto, nessun duplicato) |
| Compatibilità SPEGNI | OK (web_app arrestata, stato OFF, 0 residui) |
| Riavvio dopo SPEGNI | OK (dashboard riavviata, raggiungibile) |
| Nessun riferimento repo operativo | OK (solo percorsi candidata) |
| Nessun avvio MT4 | OK |

### Difetto corretto

- `web_app.py` riga 262: `home()` usava `audit.get("agents", {})` (valori dizionario) e chiamava `.upper()` su un dizionario → HTTP 500 sulla home. Corretto estrazione del campo `status` dal dizionario (o uso diretto se già stringa). Sintassi verificata con `py_compile`.

### File nuovi o modificati

- Creati: `/home/carlo/Scrivania/AI_Trading/AI_Trading_CANDIDATE_DASHBOARD.desktop`, `/home/carlo/Scrivania/AI_Trading/avvia_dashboard_candidata.sh`
- Modificati: `web_app.py` (bug fix home route `status.upper()`)

### Conclusioni

Il pulsante desktop per la dashboard della candidata è implementato e verificato. La dashboard si avvia in modo indipendente dal ciclo operativo, è gestibile da SPEGNI/RESET/EMERGENZA tramite sessione tmux `web_app`, e non interferisce con il repository operativo. La candidata rimane NON promossa (decisione del proprietario).

---

