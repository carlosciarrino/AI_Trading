# Replay Storico AI Trading (Sandbox)

Ambiente isolato di replay storico. Nessun accesso all'originale, a MT4 o alla rete.
Nessun ordine reale. Orologio virtuale condiviso. Bridge simulato. Ripetibile.

## File
- `replay_clock.py` — orologio virtuale (FakeDatetime + VirtualClock).
- `replay_jail.py` — path jail: reindirizza accessi originali/MT4 verso dir temp.
- `replay_feed.py` — caricamento candele da CSV sandbox + indicatori incrementali.
- `replay_driver.py` — loop replay: trigger_engine reale + gate orchestrator + bridge simulato.

## Esecuzione
```
/home/carlo/AI_Trading_Agents/venv/bin/python3 replay/replay_driver.py data/clean_eurusd_m15.csv 200
```
Output in `/tmp/kilo/replay_run/`:
- `replay_decisions.jsonl` — decisioni per candela.
- `replay_summary.json` — riepilogo (ordini, win rate, pnl, balance).
- `triggers.json`, `technical_context.txt`, `volume_history.json`, `mt4/*` — stato simulato.

## Garanzie
- Tempo virtuale: ogni candela imposta l'orologio; nessun `datetime.now()` reale nella logica.
- Isolamento: path jail attivo sulle chiamate trigger_engine; output solo in dir temp.
- Nessuna rete: yfinance sostituito da stub offline.
- Nessun ordine: bridge simulato (sim_bridge) in dir temp, nessun collegamento MT4.
- Ripetibile: stessa candela + stessi dati → stesso risultato (deterministico).

## Limiti
- Il replay copre la catena trigger_engine → gate orchestrator → bridge.
- Il main-loop live completo (agenti specialisti, yfinance, ollama) NON è nel replay:
  richiede dependency injection di clock/path/fonti dati (follow-up autorizzato).