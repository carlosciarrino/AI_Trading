# RAPPORTO 08.12-D — Verifica FileRename in Ambiente MT4/Wine Isolato

**Data**: 2026-12-01
**Incarico**: 08.12-D — Verifica comportamento reale `FileRename` MQL4 e affidabilità scrittura atomica 08.12-B
**Tipo**: Verifica isolata. Nessun MT4 operativo/ordine reale/conto toccato.
**Cartella**: `/home/carlo/Progetti/AI_Trading_candidate`
**Ambiente isolato**: `collaudo_mql4_0812c/`

---

## 1. Sintesi Esecutiva

- **La prova reale di `FileRename` MQL4 è BLOCKED**: manca `terminal.exe` (MT4 runtime).
- MetaEditor 5 (MQL5) **non compila nemmeno** `FileRename` (function not defined).
- Nessuno shim è stato usato come prova del comportamento reale (regola incarico rispettata).
- A supporto del rischio è stato eseguito un **MODELLO filesystem** (Python, NON MQL4): 7/7 scenari OK, riproducibile.
- **Conclusione**: la scrittura atomica 08.12-B **resta un rischio aperto** (NOT TESTED su MQL4 reale).

---

## 2. Ambiente e Strumenti

| Elemento | Stato |
|----------|-------|
| Wine | 6.0.3 (Ubuntu repack) |
| MetaEditor | 5 (MQL5), `metaeditor.exe` / `metaeditor_new.exe` |
| MT4 `terminal.exe` (runtime MQL4) | **ASSENTE** |
| Interprete MQL4 standalone | **ASSENTE** (`.ex4` = container `EX-`, non PE) |
| Prefix Wine isolato | `collaudo_mql4_0812c/prefix` |

**Verifica assenza runtime**:
- `find` non trova alcun `terminal.exe` nella candidata.
- `file QUEUE_TEST.ex4` → `data` (magic `45 58 2d` = `EX-`), non eseguibile da Wine.
- `wine QUEUE_TEST.ex4` → exit 0 ma nessun effetto (non è un PE).

---

## 3. Verifica Eseguibilità MQL4 Reale

| Test | Esito |
|------|-------|
| Compilare `FileRename` con MetaEditor 5 | **FAIL** (error 168: function not defined, 4 occorrenze) |
| Eseguire `.ex4` senza terminal.exe | **BLOCKED** (runtime assente) |
| Installare MT4 terminal | **NOT AUTHORIZED** (limite incarico) |

**Prova riproducibile**: `logs/rename_test_compile.log` (4 errori `FileRename`).
Il file `src/RENAME_TEST.mq4` è pronto per l'esecuzione futura su MT4 reale.

---

## 4. Modello Filesystem (supporto, NON prova MQL4)

Script: `collaudo_mql4_0812c/rename_model.py`. Eseguito 2 volte (riproducibilità).
Modella la strategia 08.12-B (scrivi tmp + `os.replace` atomico) sul filesystem sottostante.

| # | Scenario | Esito | Prova |
|---|----------|-------|-------|
| 1 | Sostituzione file esistente | OK | run1/run2 |
| 2 | Rinomina file inesistente (tmp→dst assente) | OK | run1/run2 |
| 3 | Destinazione già esistente | OK | run1/run2 |
| 4 | Interruzione (SIGKILL durante tmp) → dst intatto | OK | child_rc=-9, dst md5 invariato |
| 5 | Integrità dopo rename (md5 src==dst) | OK | run1/run2 |
| 6 | Letture concorrenti (20k–64k) → 0 empty, 0 partial | OK | run1/run2 |
| 7 | Finestra temporanea file assente → 0 osservazioni | OK | run1/run2 |

**Log**: `logs/rename_model_run1.log`, `logs/rename_model_run2.log`.
**Limite**: questo modello NON prova il comportamento di `FileRename` MQL4; prova solo la semantica del filesystem.

---

## 5. Valutazione Scrittura Atomica 08.12-B

- La strategia (tmp + rename) è **corretta a livello filesystem** (modello 7/7 OK).
- **Manca la prova MQL4**: `FileRename` reale non testabile qui.
- `FileRename` MQL4 in MT4 reale usa delete+rename o rename atomico dipendente dalla build: **da verificare**.
- Rischio residuo: finestra di file assente/incompleto su MT4 reale non esclusa.

---

## 6. Classificazione Verifiche

| Verifica | Classificazione |
|----------|-----------------|
| Eseguibilità MQL4 reale (terminal.exe) | **BLOCKED** (runtime assente) |
| Compilazione `FileRename` (MetaEditor 5) | **FAIL** (function not defined) |
| Sostituzione file esistente (modello) | PASS (modello, non MQL4) |
| Rinomina inesistente (modello) | PASS (modello) |
| Destinazione esistente (modello) | PASS (modello) |
| Interruzione (modello) | PASS (modello) |
| Integrità post-rename (modello) | PASS (modello) |
| Letture concorrenti (modello) | PASS (modello) |
| Finestra temporanea (modello) | PASS (modello) |
| Comportamento reale `FileRename` MQL4 | **NOT TESTED** |
| Atomicità reale 08.12-B | **NOT TESTED** |

---

## 7. Conclusione

**La scrittura atomica NON può essere considerata verificata.** Resta un **rischio aperto**.
La prova reale richiede `terminal.exe` (MT4) in ambiente isolato autorizzato, risorsa **assente** e non installabile senza autorizzazione.
Il modello filesystem dà supporto (7/7 OK) ma **non sostituisce** la prova MQL4.

**Risorsa mancante**: MT4 `terminal.exe` (runtime MQL4) in ambiente Wine isolato autorizzato.

**Candidata NON promossa.**

---
**Firma**: Kilo (esecutore tecnico)
**Data**: 2026-12-01