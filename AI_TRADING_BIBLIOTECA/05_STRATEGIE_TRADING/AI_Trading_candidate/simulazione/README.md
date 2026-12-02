# Infrastruttura di simulazione storica progressiva

## Struttura

- `dati_storici/` — serie storiche per simbolo (CSV con timestamp, open, high, low, close, volume)
- `scenari/` — scenari di test definiti (senza opportunità, opportunità, movimento contrario, più posizioni)

## Principio

I dati devono essere consegnati progressivamente secondo la loro data e ora di pubblicazione. Ogni decisione deve utilizzare esclusivamente dati già disponibili in quel momento. Non è permessa conoscenza del futuro.

## Stato

L'infrastruttura è predisposta (directory e file di esempio). L'integrazione con l'orchestrator per leggere dai dati storici invece che da yfinance è da implementare come prossimo passo, dopo il completamento della DEMO operativa live.

## Scenari da eseguire

1. Nessuna opportunità → NON OPERARE
2. Opportunità valida → apertura posizione simulata
3. Movimento contrario → gestione del rischio
4. Più posizioni → controllo esposizione complessiva
5. Riavvio → recupero stato e posizioni
