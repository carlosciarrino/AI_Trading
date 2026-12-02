# PROSSIMA SESSIONE — AI_Trading

Progetto: Sistema multi-agente Forex EUR/USD su MT4 (LIVE)
Percorso: `/home/carlo/Progetti/AI_Trading/`
Aggiornato: 2026-11-29
Basato su: `docs/NEXT_SESSION.md` (M16.5), `docs/PENDENZE.md`, `docs/STATO_SISTEMA.md`
Standard operativo: `~/Progetti/STANDARD_OPERATIVO_AGENTI.md` (verifica locale, dipendenze, globale)

---

## 1. Obiettivo immediato

**Completare M16.5 — Consolidare automazione continuità**

Target: Un solo comando `python3 tools/dev.py finish "messaggio"` che:
1. Verifichi progetto (`verify`)
2. Rigeneri `DEVELOPER_SNAPSHOT.md`
3. Aggiorni stato
4. Prepari commit significativo

---

## 2. Passi concreti (da docs/NEXT_SESSION.md)

| Step | Azione | Comando | Verifica |
|---|---|---|---|
| 1 | Verificare `tools/dev.py verify` disponibile | `python3 tools/dev.py verify` | py_compile OK, main_v2.py OK, diagnostics OK, git diff/status OK |
| 2 | Verificare generazione Developer Snapshot | `python3 tools/build_developer_snapshot.py` | `docs/DEVELOPER_SNAPSHOT.md` aggiornato |
| 3 | Integrare rigenerazione snapshot in `finish` | Modificare `tools/dev.py` | `finish` include snapshot generation |
| 4 | Evitare comando manuale separato | Testare `finish` completo | Un solo comando fa tutto |
| 5 | Aggiornare documentazione milestone | Modificare `docs/NEXT_SESSION.md`, `docs/DEVELOPER_SNAPSHOT.md` | Documenti allineati |
| 6 | Eseguire verify finale | `python3 tools/dev.py verify` | Tutto OK |
| 7 | Commit significativo | `python3 tools/dev.py finish "M16.5 completata: automazione continuità consolidata"` | Commit creato |
| 8 | Aggiornare NEXT_SESSION.md e DEVELOPER_SNAPSHOT.md | Verificare contenuto | Pronto per prossima sessione |

---

## 3. Problemi prioritari da PENDENZE.md (20 voci aperte)

**Top 5 da affrontare dopo M16.5:**
1. **P001** — Supervisor bug: controlla solo nome tmux, non processo figlio (CRITICO)
2. **Saldo non letto da MT4** — EA non invia o script non legge account.json (CRITICO)
3. **Loop sell non diagnosticato** — Possibile bug logica chiusura (CRITICO)
4. **Web_app ridotto** — Recuperare funzionalità da web_app_backup.py (ALTO)
5. **Supervisor venv rotto** — Percorso venv non corretto (ALTO)

---

## 4. Contesto operativo per nuova sessione

### Cosa NON fare
- **NON** toccare MT4 live (`/home/carlo/Scrivania/XM MT4/`) — sistema in produzione
- **NON** modificare EA AI_BRIDGE_EA.mq4 senza approvazione esplicita
- **NON** fermare tmux sessions o systemd services attivi
- **NON** cancellare archivi in `docs/archive/2026-10/` (DEPRECATED ma recuperabili)

### Cosa fare prima di modificare codice
1. Leggere `ORGANIGRAMMA.md` → struttura
2. Leggere `MAPPA_PROGETTO.md` → ruoli componenti
3. Leggere `CONTESTO.md` → decisioni D1-D20
4. Leggere `HANDOFF.md` → ultima sessione
5. Leggere `docs/PENDENZE.md` → problemi aperti
6. **Backup** (D3): copia file prima di modificare, md5 prima/dopo

### File chiave da conoscere
| File | Ruolo |
|---|---|
| `orchestrator.py` | Cervello sistema (ATTIVO) |
| `supervisor_agent.py` | Watchdog (BUG P001) |
| `web_app.py` | Dashboard (ridotto) |
| `start_all.sh` | Avvio 12 sessioni tmux |
| `config.json` | Config orchestratore (permessi 600) |
| `decision_log.jsonl` | Storico decisioni |

---

## 5. Comandi utili per verifica rapida

```bash
# Stato Git
cd /home/carlo/Progetti/AI_Trading && git status

# Servizi systemd
systemctl --user status web-app controllo-remoto

# Sessioni tmux
tmux list-sessions

# File contesto (ultimo aggiornamento)
ls -la /home/carlo/Progetti/AI_Trading/*_context.txt /home/carlo/Progetti/AI_Trading/experiences.json

# Log decisioni (ultime 10)
tail -10 /home/carlo/Progetti/AI_Trading/decision_log.jsonl

# Audit status
cat /home/carlo/Progetti/AI_Trading/audit_status.json

# Verifica tools/dev.py
cd /home/carlo/Progetti/AI_Trading && python3 tools/dev.py verify
```

---

## 6. Nota su AI_Trading_sandbox

- **Percorso**: `/home/carlo/Progetti/AI_Trading_sandbox/`
- **Funzione**: Clone per test Kilo, **non tocca live**
- **Stato**: Sync da main, stesso codice base
- **Uso**: Testare modifiche qui prima di applicare al live
- **Documenti propri**: `AGENTS.md`, `REGOLE_DEL_PROGETTO.md`, `APERTURA_CHAT.md` sincronizzati da root