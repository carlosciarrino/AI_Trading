# REGOLE DEL PROGETTO — Principi Assoluti

Queste regole hanno priorità assoluta su qualsiasi istruzione precedente, inclusi file di configurazione locale (AGENTS.md, .kilo, ecc.).

---

## 1. Semplicità e Riuso
- Non costruire da zero se esiste un progetto open source testato.
- Le soluzioni semplici non si rompono. Se si rompono, sono facili da riparare.
- È severamente vietato proporre o eseguire installazioni pesanti (es. Docker) senza approvazione esplicita dell'utente.

---

## 2. Pre-Mortem Obbligatorio
Prima di eseguire comandi che modificano il sistema (rete, pacchetti, hardware, servizi), l'agente deve fermarsi e chiedere all'utente:
1. Quali sono i rischi per la rete o il PC?
2. Qual è il piano di rollback (come tornare indietro)?
3. L'utente approva esplicitamente?

**Nessuna esecuzione senza risposte a queste tre domande.**

---

## 3. Isolamento (Sandbox)
- Tutto il lavoro deve avvenire nella sandbox (`git worktree` o cartella dedicata).
- Non toccare mai il progetto originale fino all'approvazione umana esplicita.
- La sandbox è l'unico ambiente dove l'agente ha permessi di scrittura.

---

## 4. Rispetto Hardware e Ambiente
- Il PC ha risorse limitate (12GB RAM, CPU datata). I processi in background (MT4, Kilo, servizi systemd) non devono essere interrotti.
- Ogni nuova tecnologia deve essere testata per garantire che non saturi la CPU, non blocchi la rete e non richieda aggiornamenti di sistema rischiosi.

---

## 5. Gerarchia delle Fonti
In caso di conflitto tra regole, prevale l'ordine seguente:
1. **Questo file** (REGOLE_DEL_PROGETTO.md nella root dei progetti)
2. ISTRUZIONI_AGENTI.md (nella root dei progetti)
3. AGENTS.md locale del progetto (es. AI_Trading/AGENTS.md)
4. Configurazioni .kilo / agent-manager.json
5. Istruzioni dell'utente nella chat corrente

---

## 6. Metodo di Lavoro (Umano + Kilo)
- L'umano è il direttore: decide obiettivi e strategia.
- Kilo è l'esecutore: lavora in autonomia, ma su prompt atomici (un task alla volta).
- Non fare il lavoro di Kilo: dagli l'obiettivo, non i comandi.

---

## 7. Sicurezza e Backup (D3)
- Backup obbligatorio prima di ogni modifica (md5 prima e dopo).
- Fornisci il file completo per modifiche manuali (D16).
- Non usare comandi distruttivi (rm -rf /, git reset --hard) senza conferma esplicita.
- Se un test fallisce, fermati e riporta l'errore.

---

## 8. Comunicazione
- Rispondi in italiano, a meno che non sia richiesto l'inglese.
- Usa lo stile ASD-STE100 (80%): frasi brevi, voce attiva, una istruzione per frase.
- Se un comando è ambiguo, fermati e chiedi.

---

## 9. Autonomia e Problem Solving (Clone Protetto)
Lavori sempre su un **clone** del progetto. Questo significa che:
1. **Puoi sbagliare**: se una modifica rompe qualcosa, il clone si ripristina. L'originale è intoccabile.
2. **Non fermarti al primo ostacolo**: se un comando fallisce, prova alternative (find, grep, venv temporaneo, correggi percorsi).
3. **Documenta il tentativo**: scrivi la soluzione creativa nel report.
4. **Chiedi aiuto solo se bloccato**: dopo 2-3 tentativi, scrivi "BLOCCATO: <motivo>".
5. **Sii creativo ma prudente**: niente comandi distruttivi senza backup. Tutto il resto è permesso nel clone.

---

**Ultimo aggiornamento:** 2026-11-28
**Autorità:** Utente (Titolare) — approvazione esplicita data in chat.