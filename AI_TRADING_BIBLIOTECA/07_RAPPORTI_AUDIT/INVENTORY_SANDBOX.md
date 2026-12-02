# INVENTARIO COMPLETO - VECCHIA SANDBOX (/home/carlo/Progetti/AI_Trading_sandbox/)

**Data**: 2026-12-02  
**Modalità**: SOLETTURA - nessun file modificato

---

## 1. ELENCO FILE ROOT (escluse cartelle: __pycache__, .git, backup, .pre_*, Kronos/, backtest_sim/, sweep_*.py, data/, docs/, replay/, config/, controllo_remoto/)

### File .py (root)
| File | Percorso Assoluto |
|------|-------------------|
| news_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/news_agent.py |
| kronos_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/kronos_agent.py |
| strategy_validator.py | /home/carlo/Progetti/AI_Trading_sandbox/strategy_validator.py |
| signal_observer_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/signal_observer_agent.py |
| supervisor_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/supervisor_agent.py |
| sweep_timesfm_h1.py | /home/carlo/Progetti/AI_Trading_sandbox/sweep_timesfm_h1.py |
| test_manuale.py | /home/carlo/Progetti/AI_Trading_sandbox/test_manuale.py |
| forecast_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/forecast_agent.py |
| web_app.py | /home/carlo/Progetti/AI_Trading_sandbox/web_app.py |
| volume_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/volume_agent.py |
| sweep_full_h1.py | /home/carlo/Progetti/AI_Trading_sandbox/sweep_full_h1.py |
| social_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/social_agent.py |
| orchestrator.py | /home/carlo/Progetti/AI_Trading_sandbox/orchestrator.py |
| sweep_confluence_h1.py | /home/carlo/Progetti/AI_Trading_sandbox/sweep_confluence_h1.py |
| sweep_momentum_h1.py | /home/carlo/Progetti/AI_Trading_sandbox/sweep_momentum_h1.py |
| nzt_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/nzt_agent.py |
| sweep_event_h1.py | /home/carlo/Progetti/AI_Trading_sandbox/sweep_event_h1.py |
| technical_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/technical_agent.py |
| sweep_3candele_h1.py | /home/carlo/Progetti/AI_Trading_sandbox/sweep_3candele_h1.py |
| sweep_original.py | /home/carlo/Progetti/AI_Trading_sandbox/sweep_original.py |
| scout_github.py | /home/carlo/Progetti/AI_Trading_sandbox/scout_github.py |
| social_scout.py | /home/carlo/Progetti/AI_Trading_sandbox/social_scout.py |
| sweep_obv.py | /home/carlo/Progetti/AI_Trading_sandbox/sweep_obv.py |
| sweep_breakout_m1.py | /home/carlo/Progetti/AI_Trading_sandbox/sweep_breakout_m1.py |
| reflection_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/reflection_agent.py |
| market_anomaly_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/market_anomaly_agent.py |
| sweep_full.py | /home/carlo/Progetti/AI_Trading_sandbox/sweep_full.py |
| scout_hf.py | /home/carlo/Progetti/AI_Trading_sandbox/scout_hf.py |
| experience_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/experience_agent.py |
| report_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/report_agent.py |
| sweep_breakout_h1.py | /home/carlo/Progetti/AI_Trading_sandbox/sweep_breakout_h1.py |
| scouting_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/scouting_agent.py |
| risk_manager.py | /home/carlo/Progetti/AI_Trading_sandbox/risk_manager.py |
| trigger_engine.py | /home/carlo/Progetti/AI_Trading_sandbox/trigger_engine.py |
| news_sentiment.py | /home/carlo/Progetti/AI_Trading_sandbox/news_sentiment.py |
| scout_arxiv.py | /home/carlo/Progetti/AI_Trading_sandbox/scout_arxiv.py |
| cycle_agent.py | /home/carlo/Progetti/AI_Trading_sandbox/cycle_agent.py |
| sweep_simple_v2.py | /home/carlo/Progetti/AI_Trading_sandbox/sweep_simple_v2.py |
| sweep_3candele.py | /home/carlo/Progetti/AI_Trading_sandbox/sweep_3candele.py |
| backtest_finale.py | /home/carlo/Progetti/AI_Trading_sandbox/backtest_finale.py |

### File .sh (root)
| File | Percorso Assoluto |
|------|-------------------|
| start_all.sh | /home/carlo/Progetti/AI_Trading_sandbox/start_all.sh |

### File .mq4 (root)
| File | Percorso Assoluto |
|------|-------------------|
| AI_BRIDGE_EA.v3.3.mq4 | /home/carlo/Progetti/AI_Trading_sandbox/AI_BRIDGE_EA.v3.3.mq4 |
| AI_BRIDGE_EA.mq4 | /home/carlo/Progetti/AI_Trading_sandbox/AI_BRIDGE_EA.mq4 |

### File .json (root) - **NESSUNO trovato in root**

---

## 2. ANALISI DETTAGLIATA FILE .py PRINCIPALI (prime 60 linee)

### 2.1 web_app.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/web_app.py  
**Totale linee**: 559

#### Import e librerie (linee 7-12):
```python
from flask import Flask, render_template_string, jsonify, request
import json
import os
import subprocess
from datetime import datetime, timedelta
```

#### Costanti/Path definiti (linee 18-21, 26-38):
```python
MT4_FILES = "/home/carlo/Scrivania/XM MT4/MQL4/Files"
ACCOUNT_JSON = os.path.join(MT4_FILES, "account.json")
ORDERS_JSON  = os.path.join(MT4_FILES, "orders.json")
AUDIT_JSON   = os.path.join(os.path.dirname(os.path.abspath(__file__)), "audit_status.json")

AGENTS = {
    "cycle_agent", "experience_agent", "kronos_agent", "market_anomaly",
    "news_agent", "nzt_agent", "signal_observer", "social_agent",
    "strategy_validator", "supervisor", "volume_agent"
}
```

#### Funzioni principali (con linea):
| Funzione | Linea | Descrizione |
|----------|-------|-------------|
| read_json(path) | 43 | Legge file JSON con gestione errori |
| read_audit() | 50 | Legge audit_status.json |
| render_page(title, content) | 137 | Render template HTML base |
| tmux_sessions() | 147 | Lista sessioni tmux attive |
| agent_status() | 164 | Stato agenti (active/stopped) |
| calculate_pnl(period) | 174 | Calcola PNL giorno/settimana |
| index() | 206 | Route `/` - Home |
| trading() | 239 | Route `/trading` - Stato conto/ordini |
| agents() | 361 | Route `/agents` - Controllo agenti |
| api_agent(name, action) | 409 | API `/api/agent/<name>/<action>` POST |
| verifier() | 450 | Route `/verifier` |
| media() | 487 | Route `/media` |
| ecommerce() | 506 | Route `/ecommerce` |
| api_account() | 518 | API `/api/account` |
| api_orders() | 528 | API `/api/orders` |
| api_pnl() | 548 | API `/api/pnl?period=` |

#### Route @app.route complete:
| Metodo | Percorso | Funzione |
|--------|----------|----------|
| GET | `/` | index() |
| GET | `/trading` | trading() |
| GET | `/agents` | agents() |
| POST | `/api/agent/<name>/<action>` | api_agent() |
| GET | `/verifier` | verifier() |
| GET | `/media` | media() |
| GET | `/ecommerce` | ecommerce() |
| GET | `/api/account` | api_account() |
| GET | `/api/orders` | api_orders() |
| GET | `/api/pnl` | api_pnl() |

#### Porta usata (linea 558):
```python
port = int(os.environ.get('PORT', 5000))
```

#### Path file MT4 usati:
- `/home/carlo/Scrivania/XM MT4/MQL4/Files/account.json`
- `/home/carlo/Scrivania/XM MT4/MQL4/Files/orders.json`
- `/home/carlo/Progetti/AI_Trading/audit_status.json`

---

### 2.2 orchestrator.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/orchestrator.py  
**Totale linee**: 932

#### Import e librerie (linee 1-5):
```python
import yfinance as yf
import json, time, os, requests
from datetime import datetime, timezone, timedelta
import risk_manager
```

#### Costanti/Path definiti (linee 6-19, 20-27):
```python
CONFIG_PATH = os.path.expanduser("~/Progetti/AI_Trading/config.json")
OLLAMA_URL = "http://localhost:11434/api/generate"
MODEL = "qwen2.5:0.5b"
MAX_OPEN_ORDERS = 1
MT4_FILES = os.path.expanduser("~/Scrivania/XM MT4/MQL4/Files")
MAX_ORDERS_FILE = os.path.join(MT4_FILES, "max_orders.txt")
EA_PARAMS_FILE = os.path.join(MT4_FILES, "ea_params.json")
ORDERS_JSON = "/home/carlo/Scrivania/XM MT4/MQL4/Files/orders.json"
OPEN_TIME_FILE = "/home/carlo/Scrivania/XM MT4/MQL4/Files/open_time.json"
ACCOUNT_JSON = "/home/carlo/Scrivania/XM MT4/MQL4/Files/account.json"
SL_COMMANDS_FILE = "/home/carlo/Scrivania/XM MT4/MQL4/Files/sl_commands.json"
LOCK_FILE = "/tmp/orchestrator.lock"
DECISION_LOG = "/home/carlo/Progetti/AI_Trading/decision_log.jsonl"

# O8 parametri
BREAK_EVEN_PIP = 20
BREAK_EVEN_OFFSET_PIP = 2
FRIDAY_PROFIT_HOUR_UTC = 15
FRIDAY_CLOSE_HOUR_UTC = 20
MAIN_LOOP_SLEEP = 300
COOLDOWN_MINUTES = 240
_EMA_VOL_LAST_TIME = None
```

#### Funzioni principali (con linea):
| Funzione | Linea | Descrizione |
|----------|-------|-------------|
| load_config() | 30 | Carica config.json |
| get_max_orders() | 35 | Legge max ordini da EA params |
| is_trading_hours(session) | 49 | Verifica orari trading per sessione |
| count_open_orders() | 64 | Conta ordini aperti da account.json |
| get_open_order() | 76 | Ottiene ordine aperto da orders.json |
| get_technical_trend() | 89 | Legge trend da technical_context.txt |
| get_rsi() | 104 | Legge RSI da technical_context.txt |
| send_close_command(ticket, reason) | 116 | Invia comando chiusura a MT4 |
| check_triggers(check_fresh) | 145 | Controlla triggers.json |
| get_asymmetric_thresholds() | 173 | Soglie asimmetriche per perdite consecutive |
| get_bull_score(scores) | 191 | Somma segnali positivi |
| get_bear_score(scores) | 199 | Somma segnali negativi |
| get_ema_volume_signal() | 207 | Segnale EMA+Volume allineato a trigger_engine |
| get_signal() | 307 | Punteggio composito multi-agente |
| check_time_stop() | 433 | Chiude ordini >24h |
| get_current_price() | 463 | Prezzo attuale da yfinance |
| get_atr() | 479 | ATR da yfinance M15 |
| check_break_even() | 497 | Break-even dinamico |
| write_sl_command(ticket, new_sl) | 534 | Scrive comando SL |
| check_trailing_stop() | 554 | Trailing stop dinamico |
| check_friday_profit() | 600 | Chiusura profit venerdì 15:00 UTC |
| check_friday_close() | 620 | Chiusura tutto venerdì 20:00 UTC |
| read_bridge_result(timeout) | 643 | Legge risposta EA |
| write_decision(detail, action, ticket, reason, error) | 670 | Log decisioni in decision_log.jsonl |
| main() | 691 | Loop principale orchestratore |

#### Dipendenze moduli (import):
- `risk_manager` (locale)
- `yfinance` (esterno)
- `requests` (esterno)

---

### 2.3 supervisor_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/supervisor_agent.py  
**Totale linee**: 298

#### Import (linee 8-12):
```python
import os, json, subprocess, time
from datetime import datetime, timezone
```

#### Costanti/Path (linee 14-19, 33-37, 54-57):
```python
BASE = os.path.expanduser("~/Progetti/AI_Trading")
AUDIT_JSON = os.path.join(BASE, "audit_status.json")
RESTART_LOG = os.path.join(BASE, "restart_log.json")
ALERT_MD = os.path.join(BASE, "docs", "ALERT.md")
ACCOUNT_JSON = "/home/carlo/Scrivania/XM MT4/MQL4/Files/account.json"
RISK_CONFIG = "/home/carlo/Progetti/AI_Trading/config/risk_budget.json"
ORDERS_JSON = "/home/carlo/Scrivania/XM MT4/MQL4/Files/orders.json"
INTERVAL = 300
PY = "/home/carlo/AI_Trading_Agents/venv/bin/python3"

MAX_DAILY_LOSS_PCT = 3.0
MAX_DRAWDOWN_PCT = 8.0
INITIAL_BALANCE = 100000.0
```

#### Funzioni principali:
| Funzione | Linea |
|----------|-------|
| get_initial_balance() | 21 |
| log(msg) | 78 |
| agent_alive(name) | 83 |
| agent_status() | 102 |
| read_account() | 106 |
| check_financial_limits() | 114 |
| check_consecutive_losses() | 143 |
| kill_orchestrator() | 160 |
| generate_diagnosis() | 170 |
| write_alert(reason) | 207 |
| write_audit(status, fin_ok, fin_reason) | 223 |
| restart_agent(agent, reason) | 244 |
| main() | 261 |

#### SCRIPTS dict (linee 38-54): mapping agente -> script Python
#### START_COMMANDS (linee 59-75): comandi tmux completi per ogni agente

---

### 2.4 risk_manager.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/risk_manager.py  
**Totale linee**: 140

#### Import (linee 3-4):
```python
import json, os
from datetime import datetime, timezone
```

#### Costanti/Path (linee 6-7):
```python
CONFIG_PATH = "/home/carlo/Progetti/AI_Trading/config/risk_budget.json"
ACCOUNT_PATH = "/home/carlo/Scrivania/XM MT4/MQL4/Files/account.json"
```

#### Funzioni principali:
| Funzione | Linea |
|----------|-------|
| load_config() | 10 |
| load_account() | 22 |
| calculate_position_size(equity, balance, atr_value, config) | 30 |
| check_drawdown(account, config) | 53 |
| check_margin(account, config) | 68 |
| check_daily_loss(account, config) | 81 |
| check_side_limit(action) | 95 |
| get_risk_decision(atr_value, action) | 110 |

---

### 2.5 trigger_engine.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/trigger_engine.py  
**Totale linee**: 190

#### Import (linee 6-7):
```python
import json, os, time
from datetime import datetime, timezone
```

#### Costanti/Path (linee 9-30):
```python
SANDBOX_ROOT = "/home/carlo/Progetti/AI_Trading_sandbox"
ORIG_ROOT = "/home/carlo/Progetti/AI_Trading"
BASE = os.environ.get("TRIGGER_BASE", SANDBOX_ROOT)
TECH_CONTEXT = os.path.join(BASE, "technical_context.txt")
VOLUME_JSON = os.environ.get("TRIGGER_VOLUME_JSON", "/home/carlo/Scrivania/XM MT4/MQL4/Files/volume_data.json")
VOLUME_HISTORY_FILE = os.path.join(BASE, "volume_history.json")
OUTPUT_JSON = os.path.join(BASE, "triggers.json")

VOLUME_SPIKE_FACTOR = 1.5
HISTORY_LENGTH = 5
CANDLE_BODY_ATR_RATIO = 0.5
```

#### Funzioni principali:
| Funzione | Linea |
|----------|-------|
| _guard_base(base) | 14 (sicurezza: blocca se BASE punta all'originale) |
| is_market_open() | 32 |
| read_volume_mt4() | 43 |
| update_volume_history(current_vol) | 52 |
| read_atr(text) | 67 |
| check_conditions() | 94 |
| main() | 169 |

---

### 2.6 news_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/news_agent.py  
**Totale linee**: 107

#### Import (linee 6-7):
```python
import os, time, requests, re
from bs4 import BeautifulSoup
```

#### Costanti/Path (linee 9-34):
```python
CONTEXT_PATH = os.path.expanduser("~/AI_Trading/news_context.txt")
RSS_URL = "https://www.investing.com/rss/news_1.rss"
MAX_TITLES = 15
MACRO_KEYWORDS = [...]  # 21 keyword macro
POSITIVE_WORDS = [...]  # 28 parole positive
NEGATIVE_WORDS = [...]  # 34 parole negative
```

#### Funzioni principali:
| Funzione | Linea |
|----------|-------|
| fetch_titles() | 37 |
| is_macro(title) | 56 |
| sentiment_score(titles) | 62 |
| save_context() | 74 |

---

### 2.7 social_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/social_agent.py  
**Totale linee**: 117

#### Import (linee 1-3):
```python
import requests, time, os, json, re
from bs4 import BeautifulSoup
from datetime import datetime
```

#### Costanti/Path (linee 5-14):
```python
CONTEXT_PATH = os.path.expanduser("~/Progetti/AI_Trading/social_context.txt")
HISTORY_PATH = os.path.expanduser("~/Progetti/AI_Trading/social_history.json")
POSITIVE_WORDS = [...]
NEGATIVE_WORDS = [...]
```

#### Funzioni principali:
| Funzione | Linea |
|----------|-------|
| get_trending_social() | 17 |
| sentiment_score(titles) | 28 |
| intensity(pos, neg) | 39 |
| load_history() | 53 |
| save_history(history) | 61 |
| compute_change(current_volume, history) | 69 |
| save_context() | 82 |

---

### 2.8 cycle_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/cycle_agent.py  
**Totale linee**: 25

#### Import (linee 1-2):
```python
import yfinance as yf, time, os
from datetime import datetime
```

#### Costanti (linea 4):
```python
CYCLES_PATH = os.path.expanduser("~/AI_Trading/cycles_context.txt")
```

#### Funzioni:
| Funzione | Linea |
|----------|-------|
| analyze_cycles() | 6 |

---

### 2.9 volume_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/volume_agent.py  
**Totale linee**: 112

#### Import (linee 1-2):
```python
import json, time, os
from datetime import datetime
```

#### Costanti/Path (linee 5-7):
```python
VOLUME_JSON = "/home/carlo/Scrivania/XM MT4/MQL4/Files/volume_data.json"
CONTEXT_PATH = "/home/carlo/Progetti/AI_Trading/volume_context.txt"
HISTORY_PATH = "/home/carlo/Progetti/AI_Trading/volume_history.json"
```

#### Funzioni principali:
| Funzione | Linea |
|----------|-------|
| load_history() | 10 |
| save_history(history) | 18 |
| read_volume_data() | 25 |
| compute_divergence(data, avg_volume) | 33 |
| process() | 65 |

---

### 2.10 experience_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/experience_agent.py  
**Totale linee**: 15

#### Costanti (linea 7):
```python
EXPERIENCE_PATH = os.path.expanduser("~/AI_Trading/experiences.json")
```

#### Funzioni:
| Funzione | Linea |
|----------|-------|
| main() | 9 |

**Nota**: Agente solo logger, memoria vera in trading_memory.md gestita da reflection_agent.

---

### 2.11 kronos_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/kronos_agent.py  
**Totale linee**: 42

#### Import (linee 2-3):
```python
import json, os, time, sys
import requests
```

#### Costanti/Path (linee 5-7):
```python
SCORE_FILE = "/tmp/kronos_score.txt"
CONFIG_PATH = os.environ.get("KRONOS_CONFIG", os.path.expanduser("~/Progetti/AI_Trading_sandbox/config/risk_budget.json"))
ORDERS_PATH = os.environ.get("KRONOS_ORDERS", os.path.expanduser("~/Progetti/AI_Trading_sandbox/data/orders.json"))
```

#### Funzioni:
| Funzione | Linea |
|----------|-------|
| load_config() | 9 |
| get_latest_ohlcv() | 16 |
| main() | 27 |

---

### 2.12 nzt_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/nzt_agent.py  
**Totale linee**: 65

#### Import (linee 2-4):
```python
import json, os, time
from datetime import datetime, timedelta
import pytz
```

#### Costanti/Path (linee 6-8):
```python
CONFIG_PATH = os.environ.get("NZT_CONFIG", os.path.expanduser("~/Progetti/AI_Trading_sandbox/config/risk_budget.json"))
SCORE_FILE = "/tmp/nzt_score.txt"
ORDERS_PATH = os.environ.get("NZT_ORDERS", os.path.expanduser("~/Progetti/AI_Trading_sandbox/data/orders.json"))
```

#### Funzioni:
| Funzione | Linea |
|----------|-------|
| load_config() | 10 |
| get_frankfurt_range() | 17 |
| main() | 36 |

---

### 2.13 market_anomaly_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/market_anomaly_agent.py  
**Totale linee**: 132

#### Import (linee 2-5):
```python
import json, os, time, csv
from datetime import datetime, timedelta
import pytz
import requests
```

#### Costanti/Path (linee 7-8):
```python
REPORT_FILE = "/home/carlo/Progetti/AI_Trading/report_anomalie.txt"
DATA_FILE = "/home/carlo/Progetti/AI_Trading/dati_storici_eurusd.csv"
```

#### Funzioni principali:
| Funzione | Linea |
|----------|-------|
| get_historical_data() | 10 |
| analyze_volume_patterns(data) | 41 |
| analyze_monday_gap(data) | 62 |
| analyze_tuesday_thursday(data) | 86 |
| main() | 91 |

---

### 2.14 signal_observer_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/signal_observer_agent.py  
**Totale linee**: 91

#### Import (linee 2-4):
```python
import json, os, time, requests
from datetime import datetime, timedelta
import pytz
```

#### Costanti/Path (linee 6-8):
```python
SIGNALS_FILE = "/home/carlo/Progetti/AI_Trading/signals/signals.json"
REPORT_FILE = "/home/carlo/Progetti/AI_Trading/signals/report.json"
VERIFIED_FILE = "/home/carlo/Progetti/AI_Trading/signals/verified_signals.json"
```

#### Funzioni principali:
| Funzione | Linea |
|----------|-------|
| load_signals() | 10 |
| verify_signal(signal) | 17 |
| analyze_performance(signals) | 43 |
| main() | 63 |

---

### 2.15 strategy_validator.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/strategy_validator.py  
**Totale linee**: 63

#### Import (linee 2-3):
```python
import json, os, time, subprocess
from datetime import datetime
```

#### Costanti/Path (linee 5-6):
```python
REPORT_FILE = "/home/carlo/Progetti/AI_Trading/strategie_valide.json"
STRATEGY_LIST = "/home/carlo/Progetti/AI_Trading/strategie_trovate.txt"
```

#### Funzioni:
| Funzione | Linea |
|----------|-------|
| load_strategies() | 8 |
| test_strategy(strategy) | 16 |
| main() | 39 |

---

### 2.16 reflection_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/reflection_agent.py  
**Totale linee**: 195

#### Import (linee 3-4):
```python
import json, os, time, requests
from datetime import datetime
```

#### Costanti/Path (linee 6-10):
```python
MEMORY_PATH = os.path.expanduser("~/AI_Trading/trading_memory.md")
DECISION_LOG = os.path.expanduser("~/AI_Trading/decision_log.jsonl")
OLLAMA_URL = "http://localhost:11434/api/generate"
MODEL = "tinyllama:latest"
SEPARATOR = "\n\n<!-- ENTRY_END -->\n\n"
```

#### Funzioni principali:
| Funzione | Linea |
|----------|-------|
| check_ram(min_mb) | 24 |
| load_memory() | 40 |
| save_memory(entries) | 59 |
| load_decision_context(ticket) | 65 |
| ask_reflection(exp, ctx) | 80 |
| process_pending() | 109 |

---

### 2.17 technical_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/technical_agent.py  
**Totale linee**: 214

#### Import (linee 6-11):
```python
import yfinance as yf
import json
import pandas as pd
import numpy as np
import time, os
from datetime import datetime
```

#### Costanti/Path (linee 13-16):
```python
CONTEXT_PATH = "/home/carlo/Progetti/AI_Trading/technical_context.txt"
VOLUME_JSON = "/home/carlo/Scrivania/XM MT4/MQL4/Files/volume_data.json"
```

#### Funzioni principali:
| Funzione | Linea |
|----------|-------|
| load_real_volume() | 18 |
| compute_rsi(close, period) | 27 |
| compute_adx(high, low, close, period) | 37 |
| compute_bollinger(close, window, num_std) | 64 |
| compute_atr(high, low, close, period) | 75 |
| compute_obv(close, volume) | 87 |
| compute_signal(df) | 92 |
| process() | 174 |

---

### 2.18 scouting_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/scouting_agent.py  
**Totale linee**: 115

#### Import (linee 4-5):
```python
import requests, time
from datetime import datetime
```

#### Costanti/Path (linee 7-8):
```python
OUTPUT = "/home/carlo/Progetti/AI_Trading/docs/NOVITA_ESTERNE.md"
HEADERS = {"User-Agent": "AI_Trading-Scouting/2.0"}
```

#### Funzioni principali:
| Funzione | Linea |
|----------|-------|
| get_github_trending() | 11 |
| get_hf_trending() | 31 |
| get_arxiv() | 50 |
| write_report(gh, hf, arxiv) | 76 |
| main() | 104 |

---

### 2.19 report_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/report_agent.py  
**Totale linee**: 57

#### Import (linee 1-2):
```python
import os
from datetime import datetime
```

#### Costanti/Path (linee 4-5):
```python
BASE = "/home/carlo/Progetti/AI_Trading/docs"
OUTPUT = os.path.join(BASE, "RICERCA_SETTIMANALE.md")
```

#### Funzioni:
| Funzione | Linea |
|----------|-------|
| read_file(path) | 7 |
| filter_github(text) | 13 |
| main() | 35 |

---

### 2.20 forecast_agent.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/forecast_agent.py  
**Totale linee**: 69

#### Import (linee 3-6):
```python
import os, json, time
import numpy as np
import yfinance as yf
from datetime import datetime
```

#### Costanti (linea 8):
```python
OUTPUT_JSON = "/home/carlo/Progetti/AI_Trading/forecast.json"
```

#### Funzioni:
| Funzione | Linea |
|----------|-------|
| main() | 10 |

---

### 2.21 event_risk.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/event_risk.py  
**Totale linee**: 89

#### Import (linee 3-6):
```python
import json, os, time
from datetime import datetime, timezone, timedelta
import requests
from bs4 import BeautifulSoup
```

#### Costanti/Path (linee 8-11):
```python
OUTPUT_JSON = "/home/carlo/Progetti/AI_Trading/event_risk.json"
FF_URL = "https://nfs.faireconomy.media/ff_calendar_thisweek.xml"
```

#### Funzioni:
| Funzione | Linea |
|----------|-------|
| fetch_events() | 13 |
| main() | 57 |

---

### 2.22 news_sentiment.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/news_sentiment.py  
**Totale linee**: 99

#### Import (linee 3-4):
```python
import os, json, re
from datetime import datetime
```

#### Costanti/Path (linee 6-7):
```python
NEWS_CONTEXT = "/home/carlo/Progetti/AI_Trading/news_context.txt"
OUTPUT_JSON = "/home/carlo/Progetti/AI_Trading/news_sentiment.json"
```

#### Funzioni:
| Funzione | Linea |
|----------|-------|
| extract_titles(text) | 9 |
| main() | 21 |

---

### 2.23 social_scout.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/social_scout.py  
**Totale linee**: 88

#### Import (linee 5-6):
```python
import json, os, subprocess, sys
from datetime import datetime
```

#### Costanti/Path (linee 8-14):
```python
BASE = "/home/carlo/Progetti/AI_Trading"
OUTPUT_FILE = os.path.join(BASE, "social_context.txt")
AGENT_REACH_VENV = "/home/carlo/AI_Trading_sandbox/agent_reach_test/venv_reach/bin/python"
AGENT_REACH_CMD = "/home/carlo/AI_Trading_sandbox/agent_reach_test/venv_reach/bin/agent-reach"
POSITIVE_KEYWORDS = [...]
NEGATIVE_KEYWORDS = [...]
```

#### Funzioni:
| Funzione | Linea |
|----------|-------|
| calculate_sentiment(text) | 16 |
| search_reddit() | 28 |
| main() | 45 |

---

### 2.24 scout_github.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/scout_github.py  
**Totale linee**: 61

#### Import (linee 1-2):
```python
import os, time, requests
from datetime import datetime, timedelta
```

#### Costanti/Path (linee 4-22):
```python
SECRETS = os.path.expanduser("~/.config/ai_trading/secrets.env")
TOKEN = os.environ.get("GITHUB_TOKEN")
HEADERS = {"Accept": "application/vnd.github.v3+json"}
OUTPUT = "/home/carlo/Progetti/AI_Trading/docs/SCOUT_GITHUB.md"
QUERIES = [...]  # 5 query GitHub
```

#### Funzioni:
| Funzione | Linea |
|----------|-------|
| search_github(q) | 24 |
| main() | 44 |

---

### 2.25 scout_hf.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/scout_hf.py  
**Totale linee**: 37

#### Import (linee 1-2):
```python
import os, requests
from datetime import datetime
```

#### Costanti/Path (linee 4-15):
```python
SECRETS = os.path.expanduser("~/.config/ai_trading/secrets.env")
TOKEN = os.environ.get("HF_TOKEN")
HEADERS = {}
OUTPUT = "/home/carlo/Progetti/AI_Trading/docs/SCOUT_HF.md"
```

#### Funzioni:
| Funzione | Linea |
|----------|-------|
| main() | 17 |

---

### 2.26 scout_arxiv.py
**Percorso**: /home/carlo/Progetti/AI_Trading_sandbox/scout_arxiv.py  
**Totale linee**: 31

#### Import (linee 1-3):
```python
import requests, time
from datetime import datetime
import xml.etree.ElementTree as ET
```

#### Costanti/Path (linee 5-7):
```python
OUTPUT = "/home/carlo/Progetti/AI_Trading/docs/SCOUT_ARXIV.md"
QUERY = "http://export.arxiv.org/api/query?search_query=cat:q-fin.TR+OR+(cat:cs.LG+AND+abs:trading)&sortBy=submittedDate&sortOrder=descending&max_results=10"
```

#### Funzioni:
| Funzione | Linea |
|----------|-------|
| main() | 9 |

---

## 3. START_ALL.SH - SESSIONI TMUX AVVIATE

**File**: /home/carlo/Progetti/AI_Trading_sandbox/start_all.sh

| Sessione tmux | Script Python | Log File |
|---------------|---------------|----------|
| trigger_engine | trigger_engine.py | /home/carlo/trigger_engine.log |
| ai_workforce | orchestrator.py | /home/carlo/ai_workforce.log |
| supervisor | supervisor_agent.py | /home/carlo/supervisor.log |
| news_agent | news_agent.py | /home/carlo/news_agent.log |
| social_agent | social_agent.py | /home/carlo/social_agent.log |
| cycle_agent | cycle_agent.py | /home/carlo/cycle_agent.log |
| volume_agent | volume_agent.py | /home/carlo/volume_agent.log |
| experience_agent | experience_agent.py | /home/carlo/experience_agent.log |
| kronos_agent | kronos_agent.py | /home/carlo/kronos_agent.log |
| nzt_agent | nzt_agent.py | /home/carlo/nzt_agent.log |
| market_anomaly | market_anomaly_agent.py | /home/carlo/market_anomaly.log |
| signal_observer | signal_observer_agent.py | /home/carlo/signal_observer.log |
| strategy_validator | strategy_validator.py | /home/carlo/strategy_validator.log |
| reflection_agent | reflection_agent.py | /home/carlo/reflection_agent.log |
| technical_agent | technical_agent.py | /home/carlo/technical_agent.log |
| scouting_agent | scouting_agent.py | /home/carlo/scouting_agent.log |
| scout_github | scout_github.py | /home/carlo/scout_github.log |
| scout_hf | scout_hf.py | /home/carlo/scout_hf.log |
| scout_arxiv | scout_arxiv.py | /home/carlo/scout_arxiv.log |

**Totale**: 19 sessioni tmux

**Nota**: Tutti i comandi usano `cd /home/carlo/Progetti/AI_Trading` (repo originale, non sandbox)

---

## 4. RIEPILOGO PATH FILE CRITICI COMUNI

### File MT4 (lettura/scrittura):
| File | Percorso | Usato da |
|------|----------|----------|
| account.json | /home/carlo/Scrivania/XM MT4/MQL4/Files/account.json | orchestrator, web_app, supervisor, risk_manager |
| orders.json | /home/carlo/Scrivania/XM MT4/MQL4/Files/orders.json | orchestrator, web_app, supervisor, risk_manager, signal_observer |
| volume_data.json | /home/carlo/Scrivania/XM MT4/MQL4/Files/volume_data.json | trigger_engine, volume_agent, technical_agent |
| ea_params.json | /home/carlo/Scrivania/XM MT4/MQL4/Files/ea_params.json | orchestrator |
| max_orders.txt | /home/carlo/Scrivania/XM MT4/MQL4/Files/max_orders.txt | orchestrator |
| open_time.json | /home/carlo/Scrivania/XM MT4/MQL4/Files/open_time.json | orchestrator |
| sl_commands.json | /home/carlo/Scrivania/XM MT4/MQL4/Files/sl_commands.json | orchestrator |
| AI_BRIDGE_CMD.txt | /home/carlo/Scrivania/XM MT4/MQL4/Files/AI_BRIDGE_CMD.txt | orchestrator |
| AI_BRIDGE_RES.txt | /home/carlo/Scrivania/XM MT4/MQL4/Files/AI_BRIDGE_RES.txt | orchestrator |

### File Context (scrittura agenti, lettura orchestrator):
| File | Percorso | Scritto da | Letto da |
|------|----------|------------|----------|
| technical_context.txt | /home/carlo/Progetti/AI_Trading/technical_context.txt | technical_agent | orchestrator, trigger_engine |
| news_context.txt | /home/carlo/Progetti/AI_Trading/news_context.txt | news_agent | orchestrator, news_sentiment |
| social_context.txt | /home/carlo/Progetti/AI_Trading/social_context.txt | social_agent, social_scout | orchestrator |
| cycles_context.txt | /home/carlo/Progetti/AI_Trading/cycles_context.txt | cycle_agent | orchestrator |
| volume_context.txt | /home/carlo/Progetti/AI_Trading/volume_context.txt | volume_agent | orchestrator |
| trading_memory.md | /home/carlo/Progetti/AI_Trading/trading_memory.md | reflection_agent | orchestrator |

### File Config:
| File | Percorso |
|------|----------|
| config.json | /home/carlo/Progetti/AI_Trading/config.json |
| risk_budget.json | /home/carlo/Progetti/AI_Trading/config/risk_budget.json |

### File Log/Status:
| File | Percorso |
|------|----------|
| audit_status.json | /home/carlo/Progetti/AI_Trading/audit_status.json |
| decision_log.jsonl | /home/carlo/Progetti/AI_Trading/decision_log.jsonl |
| triggers.json | /home/carlo/Progetti/AI_Trading/triggers.json |
| event_risk.json | /home/carlo/Progetti/AI_Trading/event_risk.json |
| forecast.json | /home/carlo/Progetti/AI_Trading/forecast.json |
| news_sentiment.json | /home/carlo/Progetti/AI_Trading/news_sentiment.json |
| ALERT.md | /home/carlo/Progetti/AI_Trading/docs/ALERT.md |

---

## 5. OSSERVAZIONI CHIAVE

1. **Tutti gli script in start_all.sh puntano a `/home/carlo/Progetti/AI_Trading`** (repo originale protetto), non alla sandbox
2. **Nessun file .json in root della sandbox** - i JSON sono nelle sottocartelle o percorsi MT4
3. **I file sweep_*.py** (backtest) sono esclusi dall'inventario come richiesto
4. **Cartelle escluse**: backtest_sim/, replay/, docs/, config/, controllo_remoto/, Kronos/, data/
5. **Dipendenza critica**: orchestrator.py importa risk_manager (locale) e usa yfinance, requests
6. **Sicurezza**: trigger_engine.py ha `_guard_base()` che blocca esecuzione se BASE punta all'originale
7. **Porta web_app**: 5000 (default), configurabile via env PORT

---
*Report generato in modalità sola lettura - nessun file modificato*