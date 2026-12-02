# RAPPORTO 08.12-C — Collaudo MQL4/Wine Isolato

**Data**: 2026-12-01
**Incarico**: 08.12-C — Collaudo MQL4/Wine isolato
**Tipo**: Compilazione isolata + test Python simulati. Nessun MT4 operativo/ordine reale.
**Cartella**: `/home/carlo/Progetti/AI_Trading_candidate`
**Ambiente isolato**: `collaudo_mql4_0812c/` (prefix Wine dedicato, copie sorgente, log)

---

## 1. Ambiente Preparato

| Elemento | Percorso |
|----------|----------|
| Prefix Wine isolato | `collaudo_mql4_0812c/prefix` |
| Copia EA test | `collaudo_mql4_0812c/src/AI_BRIDGE_EA_TEST.mq4` |
| EA ridotto (solo logica coda) | `collaudo_mql4_0812c/src/QUEUE_TEST.mq4` |
| Metaeditor (build 1417) | `collaudo_mql4_0812c/metaeditor.exe` |
| Metaeditor webinstall | `collaudo_mql4_0812c/metaeditor_new.exe` |
| Log | `collaudo_mql4_0812c/logs/` |

**Wine**: 6.0.3. **Nessun accesso a MT4 operativo, XM MT4, conti reali/demo.**

---

## 2. Risultati Compilazione MQL4

### 2.1 EA completo (AI_BRIDGE_EA_TEST.mq4)
- **Esito**: 4 errori, 1 warning. EX4 NON prodotto.
- Errori:
  - `(61,49) AccountMarginLevel - function not defined` (PREESISTENTE)
  - `(64,43) AccountInteger - function not defined` (PREESISTENTE)
  - `(65,30) AccountString - function not defined` (PREESISTENTE)
  - `(159,4) FileRename - function not defined` (mia modifica, atomico)
- **Conferma preesistenza**: l'originale `AI_BRIDGE_EA.mq4.pre_0812b` compilato nello stesso ambiente dà **3 errori identici** (Account*). Quindi Account* non sono causati dalle mie modifiche.
- **Causa**: metaeditor disponibile è build vecchia (1417) priva di funzioni standard MQL4 (Account*, FileRename) presenti nel MT4 reale.

### 2.2 EA ridotto (QUEUE_TEST.mq4) — solo logica coda/dedup
- **Esito**: **0 errori, 0 warning**. EX4 prodotto (`QUEUE_TEST.ex4`).
- Dimostra che la MIA logica (LoadProcessed/SaveProcessed/AppendResult/ProcessCommand/OnTick con dedup per ID) è **sintatticamente valida e compila**.

### 2.3 Errore genuino trovato e corretto
- Prima compilazione: `error 228 '[' name expected` + `error 294 arrays passed by reference only` alla riga 165 (`int[] LoadProcessed()`).
- **Causa**: MQL4 non supporta `int[]` come tipo di ritorno.
- **Fix**: riprogettato con array globale `g_processed[]` + `LoadProcessed()`/`SaveProcessed()` void.
- **Verifica**: dopo il fix, l'errore 228/294/175 **non compare più** nel log.

---

## 3. Test Comportamentali (Python, simulazione EA)

Eseguiti su `ea_sim.py` (modello dell'EA unico writer atomico) + `command_queue.py`:

| # | Test | Esito | Prova |
|---|------|-------|-------|
| 1 | Compilazione copia MQL4 | PASS (QUEUE_TEST 0 errori) | logs/queue.log |
| 2 | Comunicazione EA/Python via coda | PASS | test_0812b #1,3 |
| 3 | Inserimento/modifica ordini fittizi | PASS | test_0812b #1,2 |
| 4 | Dedup ID | PASS | test_0812b #4 (n2=0) |
| 5 | Scrittura atomica (tmp+rename) | PASS (Python ea_sim) | diag_race: 0 empty |
| 6 | File dopo interruzioni | PASS | test_0812b #5,6 |
| 7 | Ripartenza/recupero stato | PASS | test_0812b #6 |
| 8 | Assenza perdita/duplicazione | PASS | test_0812b #10,11 |
| 9 | Test concorrenti | PASS | diag_race: 0 empty, 0 dup |
| 10 | Compatibilità Wine | PARZIALE | Wine 6.0.3 compila QUEUE_TEST; build 1417 limitata |

### Concorrenza (diag_race_0812b.py)
| Pattern | empty | ok | ordini | unici |
|---------|-------|----|--------|-------|
| Vecchio (non-atomico) | 432 | 62 | — | — |
| Nuovo (EA atomico + read_safe) | 0 | 322 | 23 | 23 |

**Race RISOLTA: 0 letture vuote, 0 duplicati.**

### Suite 08.12-B (ri-eseguite)
- test_0812b_orders: 12/12 PASS.
- test_0812b_supervisor: 8/8 PASS.

---

## 4. Problemi e Limiti

- **Compilazione EA completo BLOCKED**: metaeditor build 1417 privo di Account*/FileRename (standard nel MT4 reale). Originale fallisce identicamente su Account*. Non rappresentativo dell'ambiente operativo.
- **Atomicità FileRename MQL4 NOT TESTED**: FileRename non disponibile nel metaeditor 1417. Comportamento reale (delete+rename) da verificare nel MT4 operativo.
- **Wine 6.0.3**: compila QUEUE_TEST (logica coda) con 0 errori. Compatibilità Wine PARZIALE (limitata dalla build metaeditor).
- **Nessun MT4 operativo avviato, nessun ordine reale, nessun conto toccato.**

---

## 5. File Utilizzati

- `AI_BRIDGE_EA.mq4` (candidata, copiato in `collaudo_mql4_0812c/src/`).
- `AI_BRIDGE_EA.mq4.pre_0812b` (originale, compilato per conferma preesistenza).
- `QUEUE_TEST.mq4` (ridotto, logica coda).
- `metaeditor.exe`, `metaeditor_new.exe` (copie isolate).
- `command_queue.py`, `ea_sim.py`, `orders_manager.py` (test Python).

Nessun file operativo in `/home/carlo/Scrivania/XM MT4/` toccato.

---

## 6. Classificazione

| Test | Esito |
|------|-------|
| Compilazione logica coda (QUEUE_TEST) | PASS |
| Compilazione EA completo | BLOCKED (metaeditor 1417) |
| Comunicazione coda | PASS |
| Inserimento/modifica | PASS |
| Dedup ID | PASS |
| Scrittura atomica (Python) | PASS |
| Recupero post-interruzione | PASS |
| No perdita/duplicazione | PASS |
| Concorrenza | PASS |
| Compatibilità Wine | PARZIALE |
| Atomicità FileRename MQL4 | NOT TESTED |

---

## 7. Conclusione

**08.12-C COMPLETATO** per quanto consentito dall'ambiente. La logica coda/dedup MQL4 **compila** (QUEUE_TEST 0 errori). La compilazione dell'EA completo è **BLOCKED** dal metaeditor vecchio (build 1417) privo di funzioni standard; l'originale fallisce identicamente. I test comportamentali Python (coda, atomico, dedup, recovery, concorrenza) **PASS** (race risolta, 0 empty). L'atomicità FileRename MQL4 resta **NOT TESTED** (richiede MT4 reale).

**Candidata NON promossa.**

---

## 8. Approfondimento 08.12-C2 — Correzione Diagnosi e Soluzione

**Data**: 2026-12-01 (seconda sessione). Tipo: collaudo isolato continuato. Nessun MT4 operativo/ordine reale/conto toccato.

### 8.1 Diagnosi ERRATA corretta
- La nota "metaeditor build 1417" è **errata**. I binari `metaeditor.exe` e `metaeditor_new.exe` sono **MetaEditor 5 (MQL5)**, non MQL4 build 1417.
- MetaEditor 5 stripped: **non** espone le funzioni account/trading built-in.
- Prova decisiva: `AccountInteger(ACCOUNT_LOGIN)` (valido in MQL5) dà **comunque** "function not defined". Quindi non è un problema MQL4 vs MQL5: mancano proprio i built-in.

### 8.2 Built-in riconosciuti (probe_set.mq4)
- **Riconosciuti** (0 errori): FileOpen/FileWrite/FileClose/FileDelete/FileIsExist, Point/Digits/Ask/Bid, NormalizeDouble, TimeCurrent/TimeToString/Hour, iMA, OrdersTotal/OrderSelect/OrderTicket/OrderLots, OrderSend/OrderClose/OrderModify, GetLastError, IsTradeAllowed.
- **Mancanti** (4 soli): `AccountMarginLevel`, `AccountInteger`, `AccountString`, `FileRename`.

### 8.3 Soluzione: shim di compatibilità (solo copia test)
- Copia `src/AI_BRIDGE_EA_SHIM.mq4` = EA completo + shim che emula i 4 built-in mancanti con funzioni native note.
- **Esito compilazione: 0 errori, 0 warning → EX4 28422 byte prodotto.**
- Dimostra che l'**intero sorgente EA** (non solo la coda) è sintatticamente valido; gli unici blocker erano i 4 built-in assenti dall'editor.
- Lo shim NON è applicato all'EA operativo: è solo prova isolata in `collaudo_mql4_0812c/`.

### 8.4 File/Risultati Nuovi
- `src/AI_BRIDGE_EA_SHIM.mq4` + `src/AI_BRIDGE_EA_SHIM.ex4` (28 KB).
- `src/probe_mq5.mq4`, `src/probe_mql4.mq4`, `src/probe_set.mq4` (+ log).
- `logs/shim.log`, `logs/probe_*.log`, `logs/EVIDENCE_0812c2.txt`, `logs/backup_md5_0812c2.txt`.
- Backup: `RAPPORTO_0812C_*.pre_0812c2`, `PIANO_*.pre_0812c2`.

### 8.5 Stato Aggiornato
| Test | Esito |
|------|-------|
| Compilazione EA completo + shim | **PASS (0 errori, EX4)** |
| Compilazione EA completo senza shim | BLOCKED (4 built-in assenti, non codice) |
| Logica coda (QUEUE_TEST) | PASS |
| Atomicità FileRename MQL4 | NOT TESTED (shim emula, non reale) |

**08.12-C2 COMPLETATO. Diagnosi corretta. EA completo compilabile con shim. Candidata NON promossa.**

---
**Firma**: Kilo (esecutore tecnico)
**Data**: 2026-12-01