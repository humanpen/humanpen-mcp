# humanpen-mcp

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/humanpen/humanpen-mcp/blob/master/LICENSE)
[![MCP](https://img.shields.io/badge/Model_Context_Protocol-stdio-000000.svg)](https://modelcontextprotocol.io)
[![Node](https://img.shields.io/badge/node-%3E%3D18-339933.svg)](https://nodejs.org)

[English](https://github.com/humanpen/humanpen-mcp/blob/master/README.md) · [简体中文](https://github.com/humanpen/humanpen-mcp/blob/master/README.zh-CN.md) · [日本語](https://github.com/humanpen/humanpen-mcp/blob/master/README.ja.md) · [한국어](https://github.com/humanpen/humanpen-mcp/blob/master/README.ko.md) · [Español](https://github.com/humanpen/humanpen-mcp/blob/master/README.es.md) · [Français](https://github.com/humanpen/humanpen-mcp/blob/master/README.fr.md) · [Deutsch](https://github.com/humanpen/humanpen-mcp/blob/master/README.de.md) · [Português](https://github.com/humanpen/humanpen-mcp/blob/master/README.pt.md) · Italiano · [العربية](https://github.com/humanpen/humanpen-mcp/blob/master/README.ar.md)

[Sito web](https://humanpen.net) · [Prezzi](https://humanpen.net/pricing) · [Documentazione per sviluppatori](https://humanpen.net/developers)

> **Parole chiave:** ai humanizer, mcp server, model context protocol, rilevamento ia turnitin, ridurre punteggio ia, umanizzare testo ia, aggirare rilevamento ia, umanizzatore ia docx, riscrittura contenuti ia, strumento scrittura ia, claude mcp, cursor mcp, report ia ithenticate, turnitin ai detection, humanize ai text

**Umanizza ciò che è segnalato. Preserva tutto il resto.** Un server MCP per [HumanPen](https://humanpen.net) — un umanizzatore IA a livello di documento in grado di umanizzare un intero file, riscrivere solo i passaggi selezionati dall'utente o intervenire automaticamente sul testo evidenziato da un report di rilevamento IA Turnitin / iThenticate, modificando file `.docx` / `.pptx` direttamente sul posto mantenendo intatti formattazione, tabelle, immagini, citazioni e formule. Inoltre converte le citazioni tra 12 stili, sintetizza i testi rispettando un budget di parole e traduce tra 12 lingue.

```bash
claude mcp add humanpen -s user -e HUMANPEN_API_KEY=hp_your_key -- npx -y humanpen-mcp
```

## Funzionalità

- **Riscrittura selettiva da report di rilevamento** — importa un AI Writing Report di Turnitin / iThenticate per individuare con precisione i passaggi segnalati; il contenuto non segnalato non viene mai toccato
- **Stesso formato in ingresso e in uscita** — un DOCX ritorna come DOCX, un PPTX come PPTX; formattazione, tabelle, immagini e formule restano intatte e il risultato rimane completamente modificabile
- **Struttura accademica preservata** — citazioni nel testo, bibliografie, note a piè di pagina, campi sommario (TOC), riferimenti incrociati, numerazione delle figure, equazioni e formattazioni speciali sono trattati come oggetti protetti
- **Nessuna introduzione di errori** — ristruttura significato e sintassi per variare l'espressione; non introduce mai errori grammaticali, refusi ortografici o frasi artificiali per eludere i rilevatori
- **Documenti completi** — nessun limite di parole per singolo input; un file può raggiungere i 100 MB, senza dover spezzare il testo in riquadri
- **Seconda passata gratuita** — il testo risulta ancora segnalato? Riumanizza gratis caricando un nuovo report finché la percentuale IA non scende a `*` o 0%
- **Controllo del numero di parole (sperimentale)** — imposta un intervallo min/max di parole per mantenere l'output entro la lunghezza desiderata
- **Paghi solo ciò che riscrivi** — la tariffazione si basa sulle parole effettivamente modificate, non sull'intero documento; i job falliti o annullati non costano nulla e i crediti non scadono mai

## Ottenere una chiave

Registrati su <https://humanpen.net> e genera una chiave su
<https://humanpen.net/settings/api-keys>. I nuovi account includono crediti
gratuiti, sufficienti per elaborare un documento e verificare il risultato.

La chiave va inserita in una variabile d'ambiente, mai in un URL: gli URL
finiscono nei log dei server, nei log dei proxy, nella cronologia della shell
e negli screenshot.

## Installazione

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add humanpen -s user -e HUMANPEN_API_KEY=hp_your_key -- npx -y humanpen-mcp
```

`-s user` rende il server disponibile in tutti i progetti. L'ambito predefinito è
`local`, che carica il server soltanto nella directory in cui hai eseguito il
comando — e può sembrare un'installazione non riuscita la prima volta che apri
Claude Code altrove.

Se la tua versione rifiuta `-e` ([segnalato
upstream](https://github.com/anthropics/claude-code/issues/62332)), usa la
sintassi JSON:

```bash
claude mcp add-json humanpen -s user '{"command":"npx","args":["-y","humanpen-mcp"],"env":{"HUMANPEN_API_KEY":"hp_your_key"}}'
```
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

In `~/.codex/config.toml`:

```toml
[mcp_servers.humanpen]
command = "npx"
args = ["-y", "humanpen-mcp"]
env = { HUMANPEN_API_KEY = "hp_your_key" }
```
</details>

<details>
<summary><b>CodeBuddy / WorkBuddy</b></summary>

```bash
codebuddy mcp add --scope user humanpen -- npx -y humanpen-mcp
```

Legge anche `${VAR}` nella configurazione, quindi puoi lasciare la chiave nel
tuo ambiente anziché scriverla nel file:

```json
{ "mcpServers": { "humanpen": {
  "command": "npx", "args": ["-y", "humanpen-mcp"],
  "env": { "HUMANPEN_API_KEY": "${HUMANPEN_API_KEY}" }
} } }
```

`~/.codebuddy/.mcp.json` per tutti i progetti, `<project>/.mcp.json` per un singolo progetto.
</details>

<details>
<summary><b>Gemini CLI</b></summary>

Dispone di `gemini mcp add`, ma l'ordine degli argomenti varia tra le versioni:
esegui `gemini mcp add --help` e segui la riga di utilizzo stampata. Passa la
chiave con `-e HUMANPEN_API_KEY=...` e l'ambito con `-s user`; l'ambito
predefinito è `project`, valido solo per la directory corrente.
</details>

<details>
<summary><b>Claude Desktop</b></summary>

In `claude_desktop_config.json`. **Usa il percorso assoluto di `npx`** — esegui
`which npx` e incolla il risultato: un'app desktop viene avviata dal sistema
operativo con un `PATH` minimo, quindi il semplice nome del comando che funziona
nel terminale spesso non viene trovato qui e l'unico sintomo è che gli strumenti
non compaiono.

```json
{
  "mcpServers": {
    "humanpen": {
      "command": "npx",
      "args": ["-y", "humanpen-mcp"],
      "env": { "HUMANPEN_API_KEY": "hp_your_key" }
    }
  }
}
```
</details>

<details>
<summary><b>Cursor / Windsurf / Cline</b></summary>

Tutti e tre usano lo stesso formato — Cursor in `.cursor/mcp.json`, Windsurf in
`~/.codeium/windsurf/mcp_config.json`, Cline nel proprio pannello delle
impostazioni MCP:

```json
{
  "mcpServers": {
    "humanpen": {
      "command": "npx",
      "args": ["-y", "humanpen-mcp"],
      "env": { "HUMANPEN_API_KEY": "hp_your_key" }
    }
  }
}
```
</details>

<details>
<summary><b>OpenCode</b></summary>

In `opencode.json` — i nomi delle chiavi differiscono leggermente dagli altri client:

```json
{
  "mcp": {
    "humanpen": {
      "type": "local",
      "command": ["npx", "-y", "humanpen-mcp"],
      "environment": { "HUMANPEN_API_KEY": "hp_your_key" }
    }
  }
}
```
</details>

<details>
<summary><b>VS Code</b> — mantiene la chiave fuori dal file di configurazione</summary>

```json
{
  "mcp": {
    "inputs": [
      { "type": "promptString", "id": "humanpenKey", "description": "HumanPen API key", "password": true }
    ],
    "servers": {
      "humanpen": {
        "command": "npx",
        "args": ["-y", "humanpen-mcp"],
        "env": { "HUMANPEN_API_KEY": "${input:humanpenKey}" }
      }
    }
  }
}
```

VS Code chiede la chiave una sola volta e la salva nel proprio archivio segreto,
così non finisce mai in un file che potresti committare.
</details>

<details>
<summary><b>Dai sorgenti</b>, o prima del rilascio su npm</summary>

```bash
git clone https://github.com/humanpen/humanpen-mcp
cd humanpen-mcp && npm install && npm run build
```

Quindi configura il tuo client puntando a `node /path/to/humanpen-mcp/dist/index.js`
anziché a `npx -y humanpen-mcp`.
</details>

Funziona con qualsiasi client MCP: si tratta di un normale server stdio avviato
con `npx -y humanpen-mcp` e `HUMANPEN_API_KEY` nell'ambiente.

## Strumenti

| Strumento | Funzione | Crediti |
| --- | --- | --- |
| `humanize_document` | Riscrive un `.docx`/`.pptx` affinché risulti scritto da un umano e ottenga un punteggio più basso nei rilevatori IA. Accetta facoltativamente un report di rilevamento o passaggi scelti da te per riscrivere solo quelli. La lunghezza può essere vincolata a un intervallo di parole sull'intero documento o per singolo passaggio (sperimentale: limitare le parole riduce l'efficacia dell'abbattimento del tasso IA). | sì |
| `free_rehumanize` | Continua **gratuitamente** un job `humanize_document` completato: carica un nuovo report di rilevamento relativo al risultato ottenuto e vengono riscritti solo i passaggi ancora segnalati. Una volta per job, con limite giornaliero; il report deve corrispondere a quel risultato. | gratuito |
| `fix_citations` | Converte citazioni nel testo e bibliografia in APA 7, MLA 9, Harvard, Chicago, IEEE, Vancouver, GB/T 7714, AMA, ACS o OSCOLA. Il testo principale resta invariato. | sì |
| `condense_document` | Accorcia un `.docx` fino a un numero target di parole, oppure solo i passaggi scelti, ciascuno con il proprio budget, preservando struttura e citazioni. Sintetizza riscrivendo le frasi oppure eliminando intere frasi a basso valore informativo e mantenendo invariato tutto il resto. | sì |
| `translate_document` | Traduce file `.docx`/`.pdf`/`.pptx`/`.xlsx`/`.epub`/`.html`/`.txt` tra 12 lingue mantenendo il layout. | sì |
| `read_detection_report` | Legge un report AI Writing di Turnitin o iThenticate: percentuale IA complessiva, conteggio delle parole segnalate e ogni passaggio segnalato con il relativo numero di parole. | gratuito |
| `check_job` | Verifica lo stato di un job e ne scarica il risultato. | gratuito |
| `list_jobs` | Elenca i tuoi job sui documenti dal più recente, con stato e crediti. | gratuito |
| `cancel_job` | Annulla un job in coda o in esecuzione; i crediti riservati vengono restituiti. | gratuito |
| `retry_job` | Riesegue un job fallito o annullato con le stesse impostazioni. | sì |
| `get_credit_balance` | Crediti residui. | gratuito |
| `start_project` | Affida un'attività di ricerca, analisi dati o scrittura agli agenti cloud di HumanPen, utilizzando file locali come input: definiscono l'ambito insieme a te, propongono un piano, svolgono il lavoro, lo fanno revisionare e consegnano i file. Richiede una chiave creata con l'opzione **Research projects** selezionata. | alla conferma del piano |
| `get_project` | Stato del progetto: cosa richiede da te, le domande di scoping o il piano, l'ultimo messaggio degli agenti e le consegne. | gratuito |
| `wait_for_project` | Attende finché il progetto non richiede il tuo intervento o non è terminato. | gratuito |
| `act_on_project` | Conferma il piano, risponde alle domande, ricarica il budget, accetta il lavoro così com'è, mette in pausa, riprende, annulla o invia feedback. | alla conferma o ricarica |
| `message_project` | Scrive agli agenti allegando file: ulteriore contesto oppure modifiche dopo una consegna (un nuovo ciclo). Mentre lavorano leggono il messaggio al termine del passo corrente; `deliver_now` lo consegna immediatamente. | sì |
| `download_delivery` | Salva una versione consegnata in formato zip. | gratuito |
| `rename_project` | Assegna un nuovo nome al progetto. Anche `start_project` accetta `title`; se omesso, viene generato un nome dalla richiesta. | gratuito |
| `list_projects` | Elenca i tuoi progetti dal più recente, con il loro stato e ciò che ciascuno richiede da te: utile per ritrovare un progetto avviato in un'altra conversazione. | gratuito |
| `delete_project` | Elimina un progetto insieme a file e consegne, interrompendo qualsiasi lavoro in corso. Operazione irreversibile. | gratuito; i crediti impegnati vengono contabilizzati in base all'uso |

## Tre cose utili da sapere

**I job richiedono minuti; le chiamate agli strumenti no.** Ogni operazione attende
circa 55 secondi — sufficienti per la maggior parte dei documenti — poi restituisce
un `job_id` con l'indicazione di chiamare `check_job`. L'elaborazione prosegue
comunque sul server; nulla va perso quando lo strumento ritorna in anticipo.

**`ai_percent` può essere `null`, e di solito è una buona notizia.** Turnitin
stampa `*` invece di un numero ogni volta che il contenuto IA scende **sotto il
20%**: non quantifica quella fascia perché il tasso di falsi positivi è troppo
elevato. Pertanto `null` significa "sotto il 20% e Turnitin non fornisce altri
dettagli", mai "0%" e mai "nessun risultato".

**Un progetto di ricerca chiede conferma prima di spendere.** Il piano torna da
te per la conferma tramite `act_on_project` (la spesa viene poi calcolata a
consumo, senza un prezzo fisso anticipato), a meno che tu non lo avvii con
`autonomy` e un `max_credits` che sei disposto a spendere: in tal caso conferma
automaticamente i piani compatibili, utilizza le risposte consigliate e prosegue
in autonomia senza mai superare quel tetto per l'intero progetto. Un progetto dura
da alcuni minuti a diverse ore; `wait_for_project` attende circa 55 secondi alla
volta, quindi richiamalo finché il progetto non richiede il tuo intervento o è
completato.

## Domande frequenti

**Riuscirà ad abbassare il punteggio IA su Turnitin?**
Di norma scende sotto il 20% in un solo passaggio con `balanced`, la soglia sotto
la quale Turnitin mostra `*` invece di un numero. Se non basta, invia nuovamente
il risultato ottenuto insieme al nuovo report: verranno riscritti soltanto i
passaggi ancora segnalati.

**Funziona anche con iThenticate?**
Sì: puoi passare qualsiasi dei due report. Il formato viene rilevato automaticamente
dal file.

**Il mio documento viene inviato al modello?**
No. Il file viene caricato sul server e lo strumento risponde con un percorso.
Un articolo di 40 pagine non consuma token nel contesto del modello.

## Informativa sulla privacy

I documenti passati a uno strumento vengono caricati tramite HTTPS sulle API di
HumanPen (`api.humanpen.net`) per l'elaborazione; i risultati vengono scritti
sul tuo disco e i file elaborati vengono conservati lato server per circa 7 giorni
affinché `check_job`, `retry_job` e la seconda passata gratuita possano recuperarli.
Il contenuto dei documenti non entra mai nel contesto del modello. L'informativa
completa — dati raccolti, conservazione e contatti — è disponibile su
<https://humanpen.net/legal/privacy>.

## Sviluppo

```bash
npm install
npm run build
HUMANPEN_API_KEY=hp_... node selftest.mjs sample.docx report.pdf
```

`selftest.mjs` avvia il server compilato e dialoga via JSON-RPC su stdio proprio
come fa un client reale, verificando protocollo, registrazione degli strumenti,
pulizia di stdout e un job end-to-end, non solo il valore di ritorno delle funzioni.
Richiede una chiave attiva e consuma crediti, quindi è pensato come verifica
pre-rilascio più che come step CI.

## Link utili

- [Documentazione API](https://api.humanpen.net/v1/docs.md) ·
  [Schema OpenAPI](https://api.humanpen.net/v1/openapi.json)
- [humanpen-skill](https://github.com/humanpen/humanpen-skill) — le stesse
  funzionalità sotto forma di Agent Skill, se preferisci non eseguire un server
- [humanpen.net](https://humanpen.net)

Apache-2.0
