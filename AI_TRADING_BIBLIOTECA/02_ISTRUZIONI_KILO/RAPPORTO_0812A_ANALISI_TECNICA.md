# RAPPORTO 08.12-A — Analisi Tecnica Preventiva

**Data**: 2026-12-01
**Incarico**: 08.12-A — Analisi tecnica preventiva (diagnostica/progettuale)
**Tipo**: SOLA LETTURA + verifiche isolate. Nessuna modifica a codice/config/dati.
**Cartella**: `/home/carlo/Progetti/AI_Trading_candidate`

---

## 0. Prove Esaminate

| Prova | File |
|-------|------|
| Race condition | `diagnostica_0811/diag_race_0811.py`, `AUDIT_0811_RACE_CONDITION_ORDERS.md` |
| Gestione ordini | `orders_manager.py`, `AI_BRIDGE_EA.mq4` |
| Supervisor | `AUDIT_0811_SUPERVISOR.md`, `supervisor_agent.py` |
| Pesi | `orchestrator.py`, `CONTESTO.md`, `AUDIT_0802`, `AUDIT_0807` |
| Experience | `experience_agent.py`, `AUDIT_0811_EXPERIENCE_AGENT.md` |

---

## FASE A — Race Condition

### A.1 Come è stato dimostrato il lost update
`diag_race_0811.py` Scenario 1:
1. EA scrive 2 ordini (ticket 1,2) con scrittura truncate.
2. Python legge (2), aggiunge ticket 3, riscrive (3) con temp+rename.
3. EA riscrive (timer 5s) i suoi 2 ordini.
4. Finale: 2 ordini, ticket 3 PERSO.

**Modello valido**: riproduce il caso reale in cui `OnTimer` (ogni 5s) riscrive orders.json dalla lista interna EA, sovrascrivendo le aggiunte Python.

### A.2 Come sono stati calcolati 928/1212
Scenario 2: writer EA-like e reader Python in 2 thread per 1s. Il reader conta `read_orders()==[]` (empty) vs lista non vuota (ok). 928+284=1212 in quella run.

**Verifica di riproducibilità (3 run)**:
| Run | empty | ok | totale |
|-----|-------|----|--------|
| 1 | 1333 | 345 | 1678 |
| 2 | 873 | 350 | 1223 |
| 3 | 1006 | 241 | 1247 |

**Incongruenza**: i numeri esatti (928/1212) sono di UNA run specifica; variano per run. Il fenomeno (maggioranza letture vuote) è costante. Il valore 928 va letto come esempio, non come costante.

### A.3 Il test riproduce correttamente la concorrenza?
**PARZIALE (PASS con limite)**: il modello simula due writer senza lock e un reader concorrente. Non simula il vero MQL4 (che scrive in un'unica `FileWrite` dopo truncate), ma il comportamento truncate→write è equivalente ai fini del lost update e delle letture parziali. **PASS** per la dimostrazione del rischio; **NOT TESTED** sul comportamento reale MQL4/Wine (richiede MT4).

### A.4 Altri rischi
- **Duplicazione**: Python legge prima della scrittura EA e reinserisce ordini già presenti → duplicati.
- **Sovrascrittura**: EA (timer) cancella ordini Python; Python (add_order) può cancellare ordini EA se legge stale.
- **Perdita storico**: ordini chiusi persi in race.
- **Lettura vuota → count 0**: `count_open_orders()=0` → rischio aperture duplicate.
- **File corrotto da crash EA**: truncate + crash → file incompleto.

### A.5 Applicabilità lock file a entrambi i processi
- **Python**: `fcntl.flock` disponibile (verificato). Applicabile.
- **MQL4**: NON esiste `flock`. MQL4 non supporta lock advisory nativi. Un lock file separato (sentinel) è l'unica via: EA crea/legge `orders.lock` prima di scrivere; Python acquisisce lo stesso lock. **Limitazione**: MQL4 non ha attesa bloccante; serve polling con timeout. Rischio lock stale se EA crasha (serve recovery).

### A.6 Limiti MQL4/Wine/filesystem
- MQL4 `FileOpen(FILE_WRITE)` tronca; nessuna atomicità nativa.
- `FileRename`/`FileCopy` esistono in MQL4 ma il comportamento di replace atomico su Wine/NTFS va **verificato in MetaEditor** (NOT TESTED).
- Wine filesystem: `fcntl.flock` su path Wine può non propagarsi tra EA (Win32) e Python (Linux) sullo stesso file → **lock non garantito cross-ambiente**. Da verificare.

### A.7 Soluzioni Tecniche Confrontate

**Soluzione 1 — Lock file separato (sentinel)**
- Vantaggi: implementabile in MQL4 (polling) e Python (flock/open); nessun cambio protocollo.
- Limiti: lock stale da crash; polling overhead; cross-Wine non garantito.
- Rischi: stallo se recovery non gestita.
- Modifiche: `orders_manager` (acquisisci/rilascia lock), EA (crea/controlla lock prima di scrivere).

**Soluzione 2 — Coda comandi (Python scrive comandi, EA esegue)**
- Vantaggi: elimina scrittura Python su orders.json; EA unico writer → no lost update; disaccoppiamento.
- Limiti: richiede che EA processi coda comandi (già parziale con AI_BRIDGE_CMD.txt); latenza; refactor.
- Rischi: comandi persi se EA non processa; ordering.
- Modifiche: estendere protocollo comandi EA; Python non scrive orders.json.

**Soluzione 3 — Scrittura atomica EA + retry Python (senza lock)**
- Vantaggi: EA scrive temp+rename (atomico); Python rilegge se file vuoto/parziale.
- Limiti: non elimina lost update logico (solo corruzione); race residua.
- Rischi: lost update persiste.
- Modifiche: EA temp+rename; Python retry su lettura vuota.

**Raccomandazione (non applicata)**: Soluzione 2 (coda comandi) se si vuole eliminare il lost update alla radice; Soluzione 1 se si vuole mantenere scrittura Python. Entrambe richiedono autorizzazione e test Wine. **Non scelto in 08.12-A.**

---

## FASE B — Scrittura Atomica EA

### B.1 Comportamento MQL4 attuale
`UpdateOrdersFile()`: `FileOpen(FILE_WRITE|FILE_TXT|FILE_ANSI)` → truncate immediato → `FileWrite(json)` → `FileClose`. Finestra di file vuoto/incompleto tra truncate e write.

### B.2 Progettazione scrittura atomica (da verificare)
1. Scrivere in `orders.json.tmp` con `FileOpen(FILE_WRITE)`.
2. `FileWrite` + `FileClose` (flush implicito).
3. `FileDelete(orders.json)` + `FileRename(orders.json.tmp, orders.json)`.
   - **Limite**: finestra tra delete e rename in cui orders.json manca.
   - **Alternativa**: `FileCopy(tmp, orders.json)` sovrascrive? Da verificare in MQL4/Wine.

### B.3 Compatibilità e limiti
- `FileRename`/`FileCopy`/`FileDelete` disponibili in MQL4 (da confermare in MetaEditor).
- Atomicità del rename su Wine/NTFS: **NOT TESTED** (richiede MT4/Wine).
- Nessuna garanzia di atomicità cross-filesystem senza verifica.

### B.4 Classificazione
- **FAIL** (scrittura attuale non atomica).
- **NOT TESTED** (soluzione atomica MQL4 da verificare in ambiente isolato).

---

## FASE C — Supervisor

### C.1 Prove esaminate
`AUDIT_0811_SUPERVISOR.md`: `{}` e "nessuna notizia" → `healthy` (falso PASS). `check_output_freshness` controlla solo presenza/dimensione/età/parsing JSON.

### C.2 Proposta validazione semantica (non applicata)
Per ogni output, distinguere:
| Stato | Definizione |
|-------|-------------|
| corretto_e_completo | campi attesi presenti, valori validi |
| vuoto | file vuoto o contenuto senza dati |
| mancante | file assente |
| non_valido | JSON corrotto o campi mancanti |
| formalmente_valido_ma_insufficiente | JSON valido ma campi/valori insufficienti (es. `{}`) |
| errore_agente | mtime fresco ma contenuto incoerente/stale |

Implementazione proposta: schema atteso per tipo (es. triggers.json richiede `trade_allowed` bool; news_context.txt richiede "sentiment:"). **Non modificato.**

### C.3 Classificazione
- **FAIL** (gap semantico dimostrato).
- **NOT TESTED** (proposta da validare).

---

## FASE D — Pesi

### D.1 Provenienza dei due insiemi
| Set | Valori | Origine |
|-----|--------|---------|
| Codice | 0.10/0.15/0.15/0.30/0.30 | `orchestrator.py:392-398` (hardcoded) |
| Documentazione | 0.20/0.20/0.15/0.25/0.20 | `CONTESTO.md` sez 3b, `AUDIT_0802:120`, `AUDIT_0807:70` |

### D.2 Ricostruzione
- Il codice è hardcoded e non legge config per i pesi.
- La documentazione riporta valori diversi, coerenti tra CONTESTO.md/0802/0807.
- Non è possibile determinare quale set sia la "decisione originale": i documenti non indicano una data di cambio né un commit di allineamento.
- **INCONCLUSIVE** sulla provenienza della decisione originale.

### D.3 Classificazione
- **FAIL** (discrepanza dimostrata).
- **INCONCLUSIVE** (decisione originale non ricostruibile).
- **Decisione spetta al proprietario.**

---

## FASE E — Experience Agent

### E.1 Funzione prevista
`experience_agent.py` è un logger no-op (P031-bis). La memoria è in `trading_memory.md` (reflection_agent). Lo score "experience" in `get_signal` deriva da trading_memory.md, non da experience_agent.

### E.2 Dati che dovrebbe raccogliere
- Per design attuale: nessuno (logger).
- Per score experience: parole sentimento in trading_memory.md + pattern ordini buy in perdita.

### E.3 Modalità di utilizzo
- experience_agent.main(): sleep 3600s, nessun output.
- score experience: letto da get_signal con peso 0.30.

### E.4 Relazione con peso 0.30
Il peso 0.30 è sul segnale experience (trading_memory.md), non su experience_agent. experience_agent no-op non contribuisce.

### E.5 Verifiche necessarie prima di affidabilità
1. Definire se experience_agent deve produrre output (decisione).
2. Se sì, implementare lettura trading_memory.md → context file.
3. Test con dati fittizi (già: ±0.2).
4. Validare in live che reflection_agent aggiorni trading_memory.md.

### E.6 Classificazione
- **INCONCLUSIVE** (funzione prevista ambigua; no-op per design).
- **NOT TESTED** (affidabilità live).

---

## FASE F — Piano di Collaudo Progressivo

### Fase 1 — Test isolati Python
- Prerequisiti: venv, dati simulati.
- Prove: unitari esistenti (83) + nuovi per lock.
- PASS: tutti i test passano, no file persistenti.
- FAIL: qualsiasi test fallisce.
- Arresto: errore di sintassi o test fallito.

### Fase 2 — Concorrenza simulata
- Prerequisiti: Fase 1 PASS.
- Prove: diag_race con lock (dopo implementazione autorizzata).
- PASS: nessun lost update, 0 letture vuote.
- FAIL: lost update o letture vuote residue.
- Arresto: race persistente.

### Fase 3 — EA/MQL4 isolato
- Prerequisiti: MetaEditor, Wine.
- Prove: compilazione + scrittura atomica temp+rename.
- PASS: compilazione OK, nessun file incompleto.
- FAIL: compilazione fallita o rename non atomico.
- Arresto: limiti MQL4/Wine non superabili.

### Fase 4 — Integrato MT4/Wine DEMO
- Prerequisiti: F3 PASS, conto DEMO.
- Prove: ciclo EA↔Python su DEMO.
- PASS: ordini coerenti, no duplicati/persistenze.
- FAIL: incoerenze.
- Arresto: qualsiasi ordine reale (divieto).

### Fase 5 — Verifica finale pre-reale
- Prerequisiti: F4 PASS.
- Prove: audit completo.
- PASS: tutti criteri.
- FAIL: residui.
- Arresto: no autorizzazione uso reale senza review proprietario.

---

## FASE G — Confronto Soluzioni e Ordine Interventi

### Confronto
| Soluzione | Lost update | Complessità | Rischio Wine | Autorizzazione |
|-----------|-------------|-------------|--------------|----------------|
| Lock file | Elimina (se cross-proc) | Media | Alto (non garantito) | SÌ |
| Coda comandi | Elimina | Media | Basso | SÌ |
| Scrittura atomica+retry | Riduce | Bassa | Medio | SÌ |

### Ordine Interventi Consigliato
1. **08.12-B** — Validazione semantica Supervisor (solo Python, basso rischio).
2. **08.12-C** — Scrittura atomica EA (MQL4, richiede Wine).
3. **08.12-D** — Coda comandi o lock (dopo test Wine).
4. **08.12-E** — Decisione pesi (proprietario).
5. **08.12-F** — Experience agent (dopo decisione).
6. **08.12-G** — Collaudo progressivo F1–F5.

### Rischi Residui
- Lock cross-Wine non garantito.
- Atomicità rename MQL4 da verificare.
- Pesi non decisi.
- Experience agent no-op.

### Decisioni che Spettano al Proprietario
1. Quale set pesi è corretto.
2. Se experience_agent deve produrre output.
3. Se autorizzare lock/coda comandi (modifica MQL4).
4. Se procedere con test MT4/Wine DEMO.

---

## Classificazione Finale

| Fase | Esito |
|------|-------|
| A (race) | FAIL (dimostrata) + INCONCLUSIVE (928 run-specific) |
| B (scrittura EA) | FAIL + NOT TESTED (soluzione MQL4) |
| C (supervisor) | FAIL + NOT TESTED (proposta) |
| D (pesi) | FAIL + INCONCLUSIVE (decisione originale) |
| E (experience) | INCONCLUSIVE + NOT TESTED |
| F (collaudo) | NOT TESTED (piano, non eseguito) |

**Nessuna correzione applicata. Candidata NON promossa. Decisione al proprietario.**

---
**Firma**: Kilo (esecutore tecnico)
**Data**: 2026-12-01