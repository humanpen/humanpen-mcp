# humanpen-mcp

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/humanpen/humanpen-mcp/blob/master/LICENSE)
[![MCP](https://img.shields.io/badge/Model_Context_Protocol-stdio-000000.svg)](https://modelcontextprotocol.io)
[![Node](https://img.shields.io/badge/node-%3E%3D18-339933.svg)](https://nodejs.org)

[English](https://github.com/humanpen/humanpen-mcp/blob/master/README.md) · [简体中文](https://github.com/humanpen/humanpen-mcp/blob/master/README.zh-CN.md) · [日本語](https://github.com/humanpen/humanpen-mcp/blob/master/README.ja.md) · [한국어](https://github.com/humanpen/humanpen-mcp/blob/master/README.ko.md) · [Español](https://github.com/humanpen/humanpen-mcp/blob/master/README.es.md) · Français · [Deutsch](https://github.com/humanpen/humanpen-mcp/blob/master/README.de.md) · [Português](https://github.com/humanpen/humanpen-mcp/blob/master/README.pt.md) · [Italiano](https://github.com/humanpen/humanpen-mcp/blob/master/README.it.md) · [العربية](https://github.com/humanpen/humanpen-mcp/blob/master/README.ar.md)

[Site web](https://humanpen.net) · [Tarifs](https://humanpen.net/pricing) · [Documentation développeur](https://humanpen.net/developers)

> **Mots-clés :** ai humanizer, mcp server, model context protocol, humaniseur de texte IA, détection IA Turnitin, réduire score IA, humaniser texte IA, contourner détection IA, humaniseur DOCX, réécriture de contenu IA, outil de rédaction IA, claude mcp, cursor mcp, rapport IA iThenticate

**Humanisez ce qui est signalé. Préservez le reste.** Un serveur MCP pour [HumanPen](https://humanpen.net) — un humaniseur IA à l'échelle du document entier capable d'humaniser un document complet, de réécrire uniquement les passages sélectionnés par l'utilisateur ou de cibler automatiquement le texte signalé par un rapport de détection IA Turnitin / iThenticate, en modifiant les fichiers `.docx` / `.pptx` sur place tout en préservant la mise en forme, les tableaux, les images, les citations et les formules. Permet également de convertir les citations entre 12 styles, de condenser selon un budget de mots et de traduire entre 12 langues.

```bash
claude mcp add humanpen -s user -e HUMANPEN_API_KEY=hp_your_key -- npx -y humanpen-mcp
```

## Fonctionnalités

- **Réécriture sélective selon le rapport de détection** — importez un rapport d'écriture IA Turnitin / iThenticate pour cibler précisément les passages signalés ; le contenu non signalé reste strictement intact
- **Format préservé de bout en bout** — un DOCX reste un DOCX, un PPTX reste un PPTX ; la mise en page, les tableaux, les images et les formules sont conservés intacts et le résultat demeure entièrement éditable
- **Structure académique protégée** — citations dans le texte, bibliographies, notes de bas de page, tables des matières, renvois, numérotation des figures, équations et mises en forme spéciales sont traités comme des objets protégés
- **Aucune injection d'erreurs** — restructure le sens et la syntaxe pour renouveler l'expression ; n'introduit jamais de fautes de grammaire, d'orthographe ni de tournures maladroites pour tromper les détecteurs
- **Documents complets** — aucune limite de mots par requête ; un fichier unique peut atteindre 100 Mo, sans découpage en zones de texte
- **Relances gratuites jusqu'au résultat** — encore des passages signalés ? Ré-humanisez gratuitement avec un nouveau rapport jusqu'à ce que le taux d'IA descende à `*` ou 0 %
- **Contrôle du nombre de mots (expérimental)** — définissez une plage min/max de mots pour maintenir le texte dans une longueur cible
- **Paiement à la réécriture** — facturé uniquement sur les mots réellement modifiés, pas sur l'ensemble du document ; les tâches échouées ou annulées ne coûtent rien ; les crédits n'expirent jamais

## Obtenir une clé

Inscrivez-vous sur <https://humanpen.net> et créez une clé sur
<https://humanpen.net/settings/api-keys>. Les nouveaux comptes démarrent avec des crédits gratuits,
suffisants pour traiter un document et évaluer le résultat.

La clé doit être placée dans une variable d'environnement, jamais dans une URL. Les URL se retrouvent dans les
journaux serveur, les logs de proxy, l'historique du shell et les captures d'écran.

## Installation

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add humanpen -s user -e HUMANPEN_API_KEY=hp_your_key -- npx -y humanpen-mcp
```

`-s user` l'installe pour tous vos projets. La portée par défaut est `local`, ce qui
ne charge le serveur que dans le répertoire depuis lequel vous avez lancé la commande — et donne
l'impression d'une installation cassée la première fois que vous ouvrez Claude Code ailleurs.

Si votre version rejette `-e` ([signalé en
amont](https://github.com/anthropics/claude-code/issues/62332)), utilisez la syntaxe
JSON :

```bash
claude mcp add-json humanpen -s user '{"command":"npx","args":["-y","humanpen-mcp"],"env":{"HUMANPEN_API_KEY":"hp_your_key"}}'
```
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

Dans `~/.codex/config.toml` :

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

Il lit également `${VAR}` dans sa configuration, ce qui permet de garder la clé dans votre environnement
plutôt que dans le fichier :

```json
{ "mcpServers": { "humanpen": {
  "command": "npx", "args": ["-y", "humanpen-mcp"],
  "env": { "HUMANPEN_API_KEY": "${HUMANPEN_API_KEY}" }
} } }
```

`~/.codebuddy/.mcp.json` pour tous les projets, `<project>/.mcp.json` pour un seul projet.
</details>

<details>
<summary><b>Gemini CLI</b></summary>

Il dispose de `gemini mcp add`, mais l'ordre des arguments varie selon les versions — exécutez
`gemini mcp add --help` et suivez la ligne d'utilisation affichée. Passez la clé avec
`-e HUMANPEN_API_KEY=...` et la portée avec `-s user` ; la portée par défaut est
`project`, limitée au répertoire courant.
</details>

<details>
<summary><b>Claude Desktop</b></summary>

Dans `claude_desktop_config.json`. **Utilisez le chemin absolu vers `npx`** — exécutez
`which npx` et collez le résultat : une application de bureau est lancée par le système avec un
`PATH` minimal, si bien que le nom court qui fonctionne dans votre terminal reste souvent introuvable
ici, avec pour seul symptôme que les outils n'apparaissent jamais.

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

Tous trois utilisent exactement le même format — Cursor dans `.cursor/mcp.json`, Windsurf dans
`~/.codeium/windsurf/mcp_config.json`, et Cline dans son panneau de configuration MCP :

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

Dans `opencode.json` — les noms de clés diffèrent légèrement des autres clients :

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
<summary><b>VS Code</b> — garde la clé hors du fichier de configuration</summary>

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

VS Code ne vous le demande qu'une seule fois et enregistre la clé dans son coffre de secrets, afin qu'elle ne se retrouve jamais
dans un fichier que vous risqueriez de commiter.
</details>

<details>
<summary><b>Depuis les sources</b>, ou avant la publication sur npm</summary>

```bash
git clone https://github.com/humanpen/humanpen-mcp
cd humanpen-mcp && npm install && npm run build
```

Pointez ensuite votre client sur `node /path/to/humanpen-mcp/dist/index.js` au lieu de
`npx -y humanpen-mcp`.
</details>

Tout client MCP fonctionne : il s'agit d'un simple serveur stdio lancé par
`npx -y humanpen-mcp` avec `HUMANPEN_API_KEY` dans son environnement.

## Outils

| Outil | Rôle | Crédits |
| --- | --- | --- |
| `humanize_document` | Réécrire un `.docx`/`.pptx` pour lui donner un style naturel humain et réduire son score sur les détecteurs d'IA. Accepte en option un rapport de détection ou une liste de passages choisis pour ne réécrire que ceux-ci. La longueur peut être contrainte sur l'ensemble du document ou par passage (expérimental — limiter le nombre de mots réduit l'efficacité de la baisse du taux d'IA). | payant |
| `free_rehumanize` | Poursuivre **gratuitement** une tâche `humanize_document` terminée : importez un nouveau rapport de détection du fichier obtenu et seuls les passages encore signalés sont réécrits. Utilisable une fois par tâche, dans la limite d'un plafond quotidien ; le rapport doit correspondre à ce résultat. | gratuit |
| `fix_citations` | Convertir les citations dans le texte et la bibliographie aux formats APA 7, MLA 9, Harvard, Chicago, IEEE, Vancouver, GB/T 7714, AMA, ACS ou OSCOLA. Le corps du texte reste intact. | payant |
| `condense_document` | Raccourcir un `.docx` jusqu'à un nombre de mots cible, ou uniquement certains passages selon leur budget respectif, tout en conservant structure et citations. Condense par réécriture des phrases, ou en supprimant des phrases entières à faible valeur informative tout en gardant le reste mot pour mot. | payant |
| `translate_document` | Traduire `.docx`/`.pdf`/`.pptx`/`.xlsx`/`.epub`/`.html`/`.txt` entre 12 langues tout en conservant la mise en page. | payant |
| `read_detection_report` | Lire un rapport d'écriture IA Turnitin ou iThenticate : pourcentage global d'IA, nombre de mots signalés et détail de chaque passage signalé avec son nombre de mots. | gratuit |
| `check_job` | Consulter l'état d'une tâche et télécharger son résultat. | gratuit |
| `list_jobs` | Lister vos tâches documentaires, de la plus récente à la plus ancienne, avec leur statut et les crédits associés. | gratuit |
| `cancel_job` | Annuler une tâche en file d'attente ou en cours ; les crédits réservés sont restitués. | gratuit |
| `retry_job` | Relancer une tâche échouée ou annulée avec les mêmes paramètres. | payant |
| `get_credit_balance` | Consulter le solde de crédits restant. | gratuit |
| `start_project` | Confier une tâche de recherche, d'analyse de données ou de rédaction aux agents cloud de HumanPen, avec des fichiers locaux en entrée : ils cadrent le besoin avec vous, proposent un plan, réalisent le travail, le font relire et livrent les fichiers. Nécessite une clé créée avec **Research projects** coché. | dès confirmation du plan |
| `get_project` | Connaître l'avancement d'un projet : ce qu'il attend de vous, les questions de cadrage ou le plan, le dernier message des agents et les livrables. | gratuit |
| `wait_for_project` | Attendre qu'un projet requière votre intervention ou soit terminé. | gratuit |
| `act_on_project` | Confirmer le plan, répondre aux questions, recharger les crédits, accepter le travail en l'état, mettre en pause, reprendre, annuler ou envoyer des retours. | confirmation, recharge |
| `message_project` | Écrire aux agents, avec pièces jointes : contexte supplémentaire ou modifications demandées après une livraison (nouvelle itération). En cours d'exécution, ils lisent le message après l'étape en cours ; `deliver_now` le transmet immédiatement. | payant |
| `download_delivery` | Enregistrer une version livrée sous forme d'archive zip. | gratuit |
| `rename_project` | Renommer un projet. `start_project` accepte aussi un `title` ; à défaut, un nom est généré depuis la demande. | gratuit |
| `list_projects` | Lister vos projets, du plus récent au plus ancien, avec leur état et l'action attendue : pratique pour retrouver un projet lancé dans une autre conversation. | gratuit |
| `delete_project` | Supprimer un projet avec ses fichiers et livrables, en arrêtant tout travail en cours. Action irréversible. | gratuit ; les crédits engagés sont régularisés selon l'usage |

## Trois points importants à savoir

**Les tâches prennent quelques minutes ; pas les appels d'outils.** Chaque opération attend environ 55 secondes
— ce qui suffit pour la majorité des documents — puis renvoie un `job_id` en indiquant d'appeler
`check_job`. Dans les deux cas, le traitement se poursuit sur le serveur ; rien n'est perdu si
l'outil rend la main plus tôt.

**`ai_percent` peut valoir `null`, et c'est généralement une bonne nouvelle.** Turnitin affiche
`*` au lieu d'un chiffre dès que la détection IA passe **sous les 20 %** — il refuse de
chiffrer cette tranche, car la proportion de faux positifs y est trop élevée. `null` signifie donc
« moins de 20 %, et Turnitin n'en dira pas plus », jamais « 0 % » ni « aucun résultat ».

**Un projet de recherche demande confirmation avant de dépenser.** Son plan vous revient pour validation via
`act_on_project` (la facturation dépend ensuite de l'utilisation réelle ; il n'y a pas de forfait fixe à l'avance), sauf si vous le lancez avec `autonomy` et un plafond `max_credits` que vous acceptez de dépenser : il confirme alors les
plans compatibles, sélectionne les réponses recommandées et avance en autonomie, sans jamais dépasser ce plafond sur l'ensemble du
projet. Un projet s'exécute sur quelques minutes à plusieurs heures ; `wait_for_project` attend environ 55 secondes par appel, relancez-le donc
jusqu'à ce que le projet attende une action de votre part ou soit terminé.

## Questions fréquentes

**Cela fera-t-il vraiment baisser un score IA Turnitin ?**
Généralement sous les 20 % dès le premier passage avec `balanced` — le seuil en dessous duquel
Turnitin affiche `*` à la place d'un pourcentage. S'il en reste au-dessus, renvoyez le résultat avec
le nouveau rapport ; seuls les passages encore signalés seront réécrits.

**Est-ce aussi compatible avec iThenticate ?**
Oui — fournissez indifféremment l'un ou l'autre rapport. Le format est détecté automatiquement depuis le fichier.

**Mon document est-il envoyé au modèle de chat ?**
Non. Le serveur téléverse le fichier et ne renvoie qu'un chemin local. Un article de 40 pages ne consomme aucun token.

## Politique de confidentialité

Les documents transmis à un outil sont envoyés via HTTPS à l'API HumanPen
(`api.humanpen.net`) pour traitement ; les résultats sont enregistrés sur votre disque, et
les fichiers traités sont conservés côté serveur pendant environ 7 jours afin que `check_job`, `retry_job`
et la passe gratuite de ré-humanisation puissent les retrouver. Le contenu des documents n'entre jamais dans le contexte du
modèle. La politique complète — données collectées, durée de conservation et contact —
est disponible sur <https://humanpen.net/legal/privacy>.

## Développement

```bash
npm install
npm run build
HUMANPEN_API_KEY=hp_... node selftest.mjs sample.docx report.pdf
```

`selftest.mjs` lance le serveur compilé et dialogue avec lui en JSON-RPC sur stdio exactement
comme le fait un vrai client — vérifiant ainsi le protocole, l'enregistrement des outils, la propreté de stdout
et une tâche complète de bout en bout, et pas seulement le retour des fonctions. Comme il nécessite une
clé active et consomme des crédits, il sert de vérification avant publication plutôt que d'étape CI.

## Liens

- [Documentation API](https://api.humanpen.net/v1/docs.md) ·
  [Schéma OpenAPI](https://api.humanpen.net/v1/openapi.json)
- [humanpen-skill](https://github.com/humanpen/humanpen-skill) — les mêmes
  opérations sous forme d'Agent Skill, si vous préférez ne pas exécuter de serveur
- [humanpen.net](https://humanpen.net)

Apache-2.0
