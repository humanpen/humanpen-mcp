# humanpen-mcp

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/humanpen/humanpen-mcp/blob/master/LICENSE)
[![MCP](https://img.shields.io/badge/Model_Context_Protocol-stdio-000000.svg)](https://modelcontextprotocol.io)
[![Node](https://img.shields.io/badge/node-%3E%3D18-339933.svg)](https://nodejs.org)

[English](https://github.com/humanpen/humanpen-mcp/blob/master/README.md) · [简体中文](https://github.com/humanpen/humanpen-mcp/blob/master/README.zh-CN.md) · [日本語](https://github.com/humanpen/humanpen-mcp/blob/master/README.ja.md) · [한국어](https://github.com/humanpen/humanpen-mcp/blob/master/README.ko.md) · [Español](https://github.com/humanpen/humanpen-mcp/blob/master/README.es.md) · [Français](https://github.com/humanpen/humanpen-mcp/blob/master/README.fr.md) · Deutsch · [Português](https://github.com/humanpen/humanpen-mcp/blob/master/README.pt.md) · [Italiano](https://github.com/humanpen/humanpen-mcp/blob/master/README.it.md) · [العربية](https://github.com/humanpen/humanpen-mcp/blob/master/README.ar.md)

[Website](https://humanpen.net) · [Preise](https://humanpen.net/pricing) · [Entwickler-Dokumentation](https://humanpen.net/developers)

> **Keywords:** AI Humanizer, KI-Text humanisieren, MCP Server, Model Context Protocol, Turnitin KI-Erkennung, Turnitin AI Detection, KI-Score senken, KI-Texte umschreiben, KI-Erkennung umgehen, DOCX AI Humanizer, KI-Schreibwerkzeug, Claude MCP, Cursor MCP, iThenticate KI-Bericht

**Nur Markiertes humanisieren. Den Rest unangetastet lassen.** Ein MCP-Server für [HumanPen](https://humanpen.net) — ein dokumentbasierter AI Humanizer, der wahlweise ein gesamtes Dokument überarbeitet, gezielt ausgewählte Textpassagen umschreibt oder automatisch die in einem Turnitin- / iThenticate-KI-Prüfbericht markierten Stellen ansteuert. Dabei werden `.docx`- und `.pptx`-Dateien direkt bearbeitet, während Formatierungen, Tabellen, Bilder, Zitationen und Formeln erhalten bleiben. Konvertiert zudem Zitationen zwischen 12 Stilen, kürzt Texte auf ein Wortbudget und übersetzt zwischen 12 Sprachen.

```bash
claude mcp add humanpen -s user -e HUMANPEN_API_KEY=hp_your_key -- npx -y humanpen-mcp
```

## Funktionen

- **Selektives Umschreiben per Prüfbericht** — importiere einen Turnitin- / iThenticate-AI-Writing-Report, um markierte Passagen präzise anzusteuern; unmarkierte Inhalte werden nicht angerührt
- **Format rein, Format raus** — aus einer DOCX wird wieder eine DOCX, aus einer PPTX eine PPTX; Formatierungen, Tabellen, Bilder und Formeln bleiben intakt und das Ergebnis vollständig editierbar
- **Wissenschaftliche Struktur geschützt** — Fließtext-Zitationen, Literaturverzeichnisse, Fußnoten, Inhaltsverzeichnis-Felder (TOC), Querverweise, Abbildungsnummerierungen, Gleichungen und Sonderformatierungen werden als geschützte Objekte behandelt
- **Keine absichtlichen Fehler** — strukturiert Bedeutung und Syntax neu, um den Ausdruck zu verändern; baut niemals Grammatikfehler, Tippfehler oder holprige Sätze als Umgehungsstrategie ein
- **Dokumente in voller Länge** — kein Wortlimit pro Eingabe; einzelne Dateien bis zu 100 MB, kein Zerstückeln in einzelne Textfelder
- **Kostenlos nachbessern** — noch Stellen markiert? Mit einem frischen Prüfbericht kostenlos erneut humanisieren, bis die KI-Quote auf `*` oder 0 % sinkt
- **Wortzahl-Steuerung (experimentell)** — Min-/Max-Wortbereich festlegen, um die Ausgabe innerhalb einer Ziellänge zu halten
- **Bezahlung pro Umschreibung** — abgerechnet werden nur tatsächlich geänderte Wörter, nicht das gesamte Dokument; fehlgeschlagene und abgebrochene Aufträge kosten nichts; Credits verfallen nie

## API-Key besorgen

Registriere dich unter <https://humanpen.net> und erstelle einen Key unter
<https://humanpen.net/settings/api-keys>. Neue Konten erhalten ein kostenloses
Startguthaben — genug, um ein Dokument durchlaufen zu lassen und das Ergebnis zu prüfen.

Der Key gehört in eine Umgebungsvariable, niemals in eine URL. URLs landen in
Server-Logs, Proxy-Logs, der Shell-History und auf Screenshots.

## Installation

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add humanpen -s user -e HUMANPEN_API_KEY=hp_your_key -- npx -y humanpen-mcp
```

`-s user` macht den Server in jedem Projekt verfügbar. Der Standard-Scope ist
`local`, wodurch der Server nur in dem Verzeichnis geladen wird, aus dem du den
Befehl ausgeführt hast — was beim Öffnen von Claude Code in einem anderen Ordner
wie eine fehlerhafte Installation wirkt.

Falls deine Version `-e` ablehnt ([Upstream-Issue](https://github.com/anthropics/claude-code/issues/62332)),
verwende die JSON-Form:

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

Liest auch `${VAR}` in der Konfiguration, sodass der Key in deiner
Umgebung bleiben kann statt in der Datei:

```json
{ "mcpServers": { "humanpen": {
  "command": "npx", "args": ["-y", "humanpen-mcp"],
  "env": { "HUMANPEN_API_KEY": "${HUMANPEN_API_KEY}" }
} } }
```

`~/.codebuddy/.mcp.json` für alle Projekte, `<project>/.mcp.json` für ein einzelnes.
</details>

<details>
<summary><b>Gemini CLI</b></summary>

Unterstützt `gemini mcp add`, allerdings variiert die Reihenfolge der Argumente
je nach Version — führe `gemini mcp add --help` aus und folge der ausgegebenen
Syntax. Übergib den Key mit `-e HUMANPEN_API_KEY=...` und den Scope mit `-s user`;
Standard ist `project`, was nur für das aktuelle Verzeichnis gilt.
</details>

<details>
<summary><b>Claude Desktop</b></summary>

In `claude_desktop_config.json`. **Verwende den absoluten Pfad zu `npx`** — führe
`which npx` aus und füge das Ergebnis ein: Desktop-Apps werden vom Betriebssystem
mit einem minimalen `PATH` gestartet, sodass der bloße Befehlsname aus deinem
Terminal hier oft nicht gefunden wird. Einziges Symptom: Die Tools erscheinen
einfach nicht.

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

Alle drei nutzen dasselbe Format — Cursor in `.cursor/mcp.json`, Windsurf in
`~/.codeium/windsurf/mcp_config.json`, Cline im MCP-Einstellungsbereich:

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

In `opencode.json` — die Schlüsselnamen weichen leicht von den anderen Clients ab:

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
<summary><b>VS Code</b> — hält den Key aus der Konfigurationsdatei heraus</summary>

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

VS Code fragt einmalig nach und speichert den Key in seinem Secret Store, sodass er
niemals in einer Datei landet, die du versehentlich committest.
</details>

<details>
<summary><b>Aus dem Quellcode</b> oder vor dem npm-Release</summary>

```bash
git clone https://github.com/humanpen/humanpen-mcp
cd humanpen-mcp && npm install && npm run build
```

Verweise in deinem Client dann auf `node /path/to/humanpen-mcp/dist/index.js` statt auf
`npx -y humanpen-mcp`.
</details>

Jeder MCP-Client funktioniert: Dies ist ein reiner stdio-Server, der über
`npx -y humanpen-mcp` mit `HUMANPEN_API_KEY` in der Umgebung gestartet wird.

## Tools

| Tool | Funktion | Credits |
| --- | --- | --- |
| `humanize_document` | Schreibt eine `.docx`- oder `.pptx`-Datei um, sodass sie natürlich menschlich klingt und bei KI-Detektoren besser abschneidet. Optional mit Prüfbericht oder selbst gewählten Passagen, um nur diese zu überarbeiten. Die Länge lässt sich für das gesamte Dokument oder pro Passage eingrenzen (experimentell — Wortlimits schwächen die Senkung der KI-Quote ab). | ja |
| `free_rehumanize` | Setzt einen abgeschlossenen `humanize_document`-Auftrag **kostenlos** fort: Lade einen neuen Prüfbericht für dessen Ergebnis hoch, und nur die noch markierten Passagen werden erneut umgeschrieben. Einmal pro Auftrag, mit Tageslimit; der Bericht muss zu genau diesem Ergebnis passen. | kostenlos |
| `fix_citations` | Konvertiert Fließtext-Zitationen und Literaturverzeichnis in APA 7, MLA 9, Harvard, Chicago, IEEE, Vancouver, GB/T 7714, AMA, ACS oder OSCOLA. Der Fließtext bleibt unangetastet. | ja |
| `condense_document` | Kürzt eine `.docx`-Datei auf eine Zielwortzahl oder nur ausgewählte Passagen auf ein eigenes Budget, unter Beibehaltung von Struktur und Zitationen. Kürzung entweder durch Umschreiben von Sätzen oder durch gezieltes Streichen unwichtiger Sätze bei wörtlichem Erhalt des Rests. | ja |
| `translate_document` | Übersetzt `.docx`/`.pdf`/`.pptx`/`.xlsx`/`.epub`/`.html`/`.txt` zwischen 12 Sprachen unter Beibehaltung des Layouts. | ja |
| `read_detection_report` | Liest einen Turnitin- oder iThenticate-AI-Writing-Report aus: gesamte KI-Quote, Anzahl markierter Wörter und jede markierte Passage samt Wortzahl. | kostenlos |
| `check_job` | Status eines Auftrags abrufen und Ergebnis herunterladen. | kostenlos |
| `list_jobs` | Listet deine Dokumentaufträge auf, neueste zuerst, mit Status und Credits. | kostenlos |
| `cancel_job` | Bricht einen wartenden oder laufenden Auftrag ab; reservierte Credits werden erstattet. | kostenlos |
| `retry_job` | Startet einen fehlgeschlagenen oder abgebrochenen Auftrag mit denselben Einstellungen neu. | ja |
| `get_credit_balance` | Verbleibendes Credit-Guthaben abrufen. | kostenlos |
| `start_project` | Übergibt eine Recherche-, Datenanalyse- oder Schreibaufgabe samt lokalen Eingabedateien an die Cloud-Agenten von HumanPen: Sie klären den Umfang mit dir, schlagen einen Plan vor, führen die Arbeit aus, lassen sie prüfen und liefern Dateien aus. Erfordert einen Key mit aktivierter Option **Research projects**. | nach Planbestätigung |
| `get_project` | Aktueller Stand eines Projekts: was von dir benötigt wird, Klärungsfragen oder Plan, letzte Nachricht der Agenten, Lieferungen. | kostenlos |
| `wait_for_project` | Wartet, bis ein Projekt eine Eingabe von dir braucht oder abgeschlossen ist. | kostenlos |
| `act_on_project` | Plan bestätigen, Fragen beantworten, Credits nachladen, aktuellen Stand übernehmen, pausieren, fortsetzen, abbrechen oder Feedback geben. | beim Bestätigen und Nachladen |
| `message_project` | Nachricht mit Dateien an die Agenten senden: zusätzlicher Kontext oder Änderungswünsche nach einer Lieferung (neue Runde). Während sie arbeiten, lesen sie die Nachricht nach dem aktuellen Schritt; `deliver_now` übergibt den Stand sofort. | ja |
| `download_delivery` | Gelieferte Version als ZIP-Archiv speichern. | kostenlos |
| `rename_project` | Einem Projekt einen neuen Namen geben. `start_project` akzeptiert ebenfalls ein `title`-Feld; ohne Angabe wird der Name aus der Anfrage abgeleitet. | kostenlos |
| `list_projects` | Deine Projekte, neueste zuerst, mit Status und offenem Handlungsbedarf: findet auch Projekte aus anderen Konversationen. | kostenlos |
| `delete_project` | Löscht ein Projekt samt Dateien und Lieferungen und stoppt laufende Arbeiten. Nicht rückgängig zu machen. | kostenlos; reservierte Credits werden nach Verbrauch abgerechnet |

## Drei wichtige Hinweise

**Aufträge dauern Minuten; Tool-Aufrufe nicht.** Jede Operation wartet etwa 55 Sekunden
— für die meisten Dokumente reicht das aus — und gibt dann eine `job_id` samt Hinweis
auf `check_job` zurück. Die Verarbeitung läuft auf dem Server in jedem Fall weiter;
durch die frühe Rückkehr geht nichts verloren.

**`ai_percent` kann `null` sein, und das ist meistens eine gute Nachricht.** Turnitin
gibt `*` statt einer Zahl aus, sobald der KI-Anteil **unter 20 %** liegt — diesen
Bereich quantifiziert Turnitin nicht, da dort zu viele Fehlalarme auftreten. `null`
bedeutet also „unter 20 %, und Turnitin macht dazu keine genauere Angabe“ — niemals
„0 %“ und niemals „kein Ergebnis“.

**Ein Rechercheprojekt fragt, bevor es Credits verbraucht.** Der Plan kommt über
`act_on_project` zur Bestätigung zu dir zurück (abgerechnet wird anschließend nach
tatsächlichem Verbrauch; es gibt keinen Vorab-Festpreis) — es sei denn, du startest
das Projekt mit `autonomy` und einem `max_credits`-Budget: Dann bestätigt es passende
Pläne selbst, wählt die empfohlenen Antworten und arbeitet eigenständig weiter, ohne
dieses Limit für das gesamte Projekt je zu überschreiten. Ein Projekt läuft Minuten bis
Stunden; `wait_for_project` wartet jeweils rund 55 Sekunden und wird erneut aufgerufen,
bis das Projekt dich braucht oder fertig ist.

## Häufige Fragen

**Senkt das tatsächlich den Turnitin-KI-Score?**
Mit `balanced` meistens schon im ersten Durchgang unter 20 % — also unter die Schwelle,
ab der Turnitin `*` statt eines Prozentwerts anzeigt. Falls noch etwas übrig bleibt,
übergib einfach das Ergebnis zusammen mit dem neuen Bericht; es werden nur die weiterhin
markierten Passagen umgeschrieben.

**Funktioniert es auch mit iThenticate?**
Ja — übergib einfach einen der beiden Berichte. Das Format wird direkt aus der Datei erkannt.

**Wird mein Dokument an das Sprachmodell gesendet?**
Nein. Das Tool lädt die Datei hoch und antwortet lediglich mit einem Dateipfad. Ein
40-seitiges Paper verbraucht keine Kontext-Tokens.

## Datenschutz

Dokumente, die du an ein Tool übergibst, werden zur Verarbeitung per HTTPS an die
HumanPen-API (`api.humanpen.net`) hochgeladen; die Ergebnisse werden auf deine Festplatte
zurückgeschrieben, und verarbeitete Dateien verbleiben etwa 7 Tage serverseitig, damit
`check_job`, `retry_job` und der kostenlose Re-Humanize-Durchgang darauf zugreifen können.
Dokumentinhalte gelangen niemals in den Kontext des Sprachmodells. Die vollständige
Datenschutzerklärung — welche Daten erhoben werden, Aufbewahrungsfristen und Kontakt —
findest du unter <https://humanpen.net/legal/privacy>.

## Entwicklung

```bash
npm install
npm run build
HUMANPEN_API_KEY=hp_... node selftest.mjs sample.docx report.pdf
```

`selftest.mjs` startet den kompilierten Server und spricht über stdio per JSON-RPC mit
ihm, genau wie ein echter Client — und prüft so Protokoll, Tool-Registrierungen,
stdout-Sauberkeit sowie einen kompletten End-to-End-Auftrag, statt nur Funktionsrückgaben
zu testen. Da dafür ein Live-Key nötig ist und Credits verbraucht werden, ist es ein
Pre-Release-Check und kein CI-Schritt.

## Links

- [API-Dokumentation](https://api.humanpen.net/v1/docs.md) ·
  [OpenAPI-Schema](https://api.humanpen.net/v1/openapi.json)
- [humanpen-skill](https://github.com/humanpen/humanpen-skill) — dieselben
  Funktionen als Agent Skill, falls du keinen eigenen Server betreiben möchtest
- [humanpen.net](https://humanpen.net)

Apache-2.0
