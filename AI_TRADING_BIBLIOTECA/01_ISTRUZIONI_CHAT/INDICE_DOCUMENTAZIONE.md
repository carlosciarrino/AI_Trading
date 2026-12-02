# INDICE_DOCUMENTAZIONE AI_Trading

**Versione:** 1.0
**Data:** 2026-12-02
**Percorso:** `/home/carlo/Progetti/AI_Trading_DOCUMENTAZIONE/`

## Scopo

Questa directory è l'archivio documentale centrale del progetto AI_Trading. È esterna ai tre repository (`AI_Trading`, `AI_Trading_sandbox`, `AI_Trading_candidate`) per non modificare il progetto originale. Contiene la memoria organizzata del progetto: direttive, manuale, registro agenti, memoria per chat.

## Documenti centrali

| Documento | Destinatario | Contenuto |
|-----------|--------------|-----------|
| `MEMORIA_CHAT.md` | ChatGPT / future conversazioni | Obiettivo, struttura ambienti, architettura, decisioni, stato lavori, problemi aperti, percorsi fondamentali. Sintetico, facile da allegare. |
| `DIRETTIVE_KILO.md` | Kilo e subagenti | Comportamento, autonomia, protocollo di lavoro, standard qualità, backup, errori, soluzioni da riutilizzare, limiti sicurezza, compartimentazione ambienti. |
| `MANUALE_AGENZIA.md` | Proprietario | Spiegazione semplice dell'agenzia, ogni agente con funzione/responsabilità/dati, catena operativa completa, funzioni dimostrate vs previste. |
| `REGISTRO_AGENTI.md` | Kilo / proprietario | Tutti gli agenti e componenti dei tre ambienti con nome tecnico, nome italiano, percorso, funzione, stato, modalità avvio, dipendenze, prova. |

## Come usare questa documentazione

- Per avviare una nuova conversazione: allegare `MEMORIA_CHAT.md`.
- Prima di modificare codice o regole: leggere `DIRETTIVE_KILO.md`.
- Per comprendere cosa fa ogni agente: leggere `MANUALE_AGENZIA.md` e `REGISTRO_AGENTI.md`.
- Per sapere dove trovare un'informazione: consultare questo indice.

## Fonti originali (sola lettura, non modificate)

| Ambiente | Percorso | Ruolo |
|----------|----------|-------|
| Originale | `/home/carlo/Progetti/AI_Trading/` | Livello 1 — cuore storico e progetto protetto |
| Sandbox | `/home/carlo/Progetti/AI_Trading_sandbox/` | Livello 2 — raccolta innovazioni consolidate |
| Candidata | `/home/carlo/Progetti/AI_Trading_candidate/` | Livello 3 — ambiente di sviluppo attivo |

Documenti fondamentali da consultare nei repository:
- `PIANO_GENERALE_RIPRISTINO_AI_TRADING.md` (candidata) — fonte principale decisioni e procedure.
- `CONTESTO.md` — contesto progetto e regole D1-D21.
- `AGENTS.md` — contratto operativo, stile ASD-STE100, vincoli ripristino.
- `REGOLE_DEL_PROGETTO.md` — priorità assoluta.
- `RAPPORTO_0832...md`, `RAPPORTO_0833...md`, `RAPPORTO_0834...md`, `RAPPORTO_0835...md` — ricostruzione, confronto architetturale, piano esecutivo DEMO.

## Relazioni tra documenti

`INDICE_DOCUMENTAZIONE.md` → punta a tutti i documenti centrali.
`MEMORIA_CHAT.md` → rimanda a `DIRETTIVE_KILO.md`, `MANUALE_AGENZIA.md`, `REGISTRO_AGENTI.md` per approfondimenti.
`DIRETTIVE_KILO.md` → integra `CONTESTO.md`, `AGENTS.md`, `REGOLE_DEL_PROGETTO.md` senza contraddizioni.
`MANUALE_AGENZIA.md` → descrive gli agenti elencati in `REGISTRO_AGENTI.md`.
`REGISTRO_AGENTI.md` → censisce tutti i componenti dei tre ambienti.

**Fine indice.**
