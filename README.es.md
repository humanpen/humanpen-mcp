# humanpen-mcp

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/humanpen/humanpen-mcp/blob/master/LICENSE)
[![MCP](https://img.shields.io/badge/Model_Context_Protocol-stdio-000000.svg)](https://modelcontextprotocol.io)
[![Node](https://img.shields.io/badge/node-%3E%3D18-339933.svg)](https://nodejs.org)

[English](https://github.com/humanpen/humanpen-mcp/blob/master/README.md) · [简体中文](https://github.com/humanpen/humanpen-mcp/blob/master/README.zh-CN.md) · [日本語](https://github.com/humanpen/humanpen-mcp/blob/master/README.ja.md) · [한국어](https://github.com/humanpen/humanpen-mcp/blob/master/README.ko.md) · Español · [Français](https://github.com/humanpen/humanpen-mcp/blob/master/README.fr.md) · [Deutsch](https://github.com/humanpen/humanpen-mcp/blob/master/README.de.md) · [Português](https://github.com/humanpen/humanpen-mcp/blob/master/README.pt.md) · [Italiano](https://github.com/humanpen/humanpen-mcp/blob/master/README.it.md) · [العربية](https://github.com/humanpen/humanpen-mcp/blob/master/README.ar.md)

[Sitio web](https://humanpen.net) · [Precios](https://humanpen.net/pricing) · [Documentación para desarrolladores](https://humanpen.net/developers)

> **Palabras clave:** humanizador de IA, AI humanizer, servidor MCP, MCP server, Model Context Protocol, detección de IA de Turnitin, turnitin ai detection, reducir porcentaje de IA, humanizar texto de IA, detector de IA, humanizador de DOCX, reescritor de contenido con IA, herramienta de escritura con IA, claude mcp, cursor mcp, informe de IA de iThenticate

**Humaniza lo marcado. Conserva el resto.** Un servidor MCP para [HumanPen](https://humanpen.net), un humanizador de IA a nivel de documento capaz de humanizar un documento completo, reescribir pasajes seleccionados por el usuario o actuar automáticamente sobre el texto marcado en un informe de detección de IA de Turnitin / iThenticate, editando archivos `.docx` / `.pptx` directamente sin perder el formato, las tablas, las imágenes, las citas ni las fórmulas. También convierte citas entre 12 estilos, condensa documentos a un límite de palabras y traduce entre 12 idiomas.

```bash
claude mcp add humanpen -s user -e HUMANPEN_API_KEY=hp_your_key -- npx -y humanpen-mcp
```

## Características

- **Reescritura selectiva según informe de detección** — importa un informe de escritura con IA de Turnitin / iThenticate para localizar exactamente los pasajes marcados; el contenido no marcado nunca se modifica
- **Mismo formato de entrada y salida** — un DOCX vuelve como DOCX y un PPTX como PPTX; el formato, las tablas, las imágenes y las fórmulas se mantienen intactos y el resultado sigue siendo editable
- **Estructura académica preservada** — las citas en el texto, listas de referencias, notas al pie, tablas de contenido (TOC), referencias cruzadas, numeración de figuras, ecuaciones y formatos especiales se tratan como objetos protegidos
- **Sin inyección de errores** — reestructura el significado y la sintaxis para variar la expresión; nunca introduce errores gramaticales, faltas de ortografía ni frases forzadas para evadir detectores
- **Documentos completos** — sin límite de palabras por entrada; un solo archivo puede pesar hasta 100 MB, sin necesidad de dividirlo en cuadros de texto
- **Reintentos gratuitos** — ¿sigue apareciendo marcado? Rehumaniza gratis con un informe actualizado hasta que la tasa de IA baje a `*` o 0 %
- **Control de extensión (experimental)** — define un rango mínimo/máximo de palabras para mantener el resultado dentro de una longitud objetivo
- **Pago por reescritura** — se factura solo por las palabras modificadas, no por todo el documento; las tareas fallidas o canceladas no tienen coste y los créditos no caducan

## Obtén una clave

Regístrate en <https://humanpen.net> y crea una clave en
<https://humanpen.net/settings/api-keys>. Las cuentas nuevas comienzan con
créditos gratuitos, suficientes para procesar un documento y comprobar el resultado.

La clave debe ir siempre en una variable de entorno, nunca en una URL. Las URL
quedan registradas en logs del servidor, logs de proxy, historial del shell y
capturas de pantalla.

## Instalación

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add humanpen -s user -e HUMANPEN_API_KEY=hp_your_key -- npx -y humanpen-mcp
```

`-s user` lo instala en todos los proyectos. El ámbito predeterminado es `local`,
que carga el servidor únicamente en el directorio desde el que ejecutaste el
comando —y puede parecer una instalación rota la primera vez que abras Claude
Code en otra carpeta.

Si tu versión rechaza `-e` ([incidencia reportada
upstream](https://github.com/anthropics/claude-code/issues/62332)), utiliza el
formato JSON:

```bash
claude mcp add-json humanpen -s user '{"command":"npx","args":["-y","humanpen-mcp"],"env":{"HUMANPEN_API_KEY":"hp_your_key"}}'
```
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

En `~/.codex/config.toml`:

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

También lee `${VAR}` en su configuración, por lo que la clave puede quedarse en
tu entorno en lugar de escribirse en el archivo:

```json
{ "mcpServers": { "humanpen": {
  "command": "npx", "args": ["-y", "humanpen-mcp"],
  "env": { "HUMANPEN_API_KEY": "${HUMANPEN_API_KEY}" }
} } }
```

`~/.codebuddy/.mcp.json` para todos los proyectos, `<project>/.mcp.json` para uno solo.
</details>

<details>
<summary><b>Gemini CLI</b></summary>

Dispone de `gemini mcp add`, pero el orden de los argumentos varía según la
versión: ejecuta `gemini mcp add --help` y sigue la línea de uso que imprima.
Pasa la clave con `-e HUMANPEN_API_KEY=...` y el ámbito con `-s user`; el valor
predeterminado es `project`, que aplica solo al directorio actual.
</details>

<details>
<summary><b>Claude Desktop</b></summary>

En `claude_desktop_config.json`. **Usa la ruta absoluta de `npx`**: ejecuta
`which npx` y pega el resultado. El sistema operativo inicia las aplicaciones de
escritorio con un `PATH` mínimo, por lo que el nombre simple que funciona en tu
terminal a menudo no se encuentra aquí y el único síntoma es que las
herramientas nunca aparecen.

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

Los tres leen la misma estructura —Cursor en `.cursor/mcp.json`, Windsurf en
`~/.codeium/windsurf/mcp_config.json` y Cline en su panel de configuración MCP:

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

En `opencode.json` — los nombres de las claves difieren ligeramente de los demás:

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
<summary><b>VS Code</b> — mantiene la clave fuera del archivo de configuración</summary>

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

VS Code solicita la clave una sola vez y la guarda en su almacén de secretos, de
modo que nunca termina en un archivo que puedas subir a un repositorio.
</details>

<details>
<summary><b>Desde el código fuente</b>, o antes de que se publique en npm</summary>

```bash
git clone https://github.com/humanpen/humanpen-mcp
cd humanpen-mcp && npm install && npm run build
```

Luego apunta tu cliente a `node /path/to/humanpen-mcp/dist/index.js` en lugar de
`npx -y humanpen-mcp`.
</details>

Funciona con cualquier cliente MCP: es un servidor stdio estándar iniciado con
`npx -y humanpen-mcp` y `HUMANPEN_API_KEY` en su entorno.

## Herramientas

| Herramienta | Qué hace | Créditos |
| --- | --- | --- |
| `humanize_document` | Reescribe un `.docx`/`.pptx` para que suene redactado por una persona y reduzca su puntuación en detectores de IA. Opcionalmente recibe un informe de detección, o los pasajes que elijas, para reescribir solo esos fragmentos. La longitud puede ajustarse a un rango de palabras para todo el documento o por pasaje (experimental: limitar las palabras debilita la reducción de la tasa de IA). | sí |
| `free_rehumanize` | Continúa **gratis** una tarea finalizada de `humanize_document`: sube un informe de detección actualizado de ese resultado y solo se reescriben los pasajes que sigan marcados. Una vez por tarea, con un límite diario; el informe debe corresponder a ese resultado. | gratis |
| `fix_citations` | Convierte las citas en el texto y la lista de referencias a APA 7, MLA 9, Harvard, Chicago, IEEE, Vancouver, GB/T 7714, AMA, ACS u OSCOLA. El cuerpo del texto no se toca. | sí |
| `condense_document` | Acorta un `.docx` a un número de palabras objetivo, o solo los pasajes seleccionados, cada uno con su propio presupuesto, conservando la estructura y las citas. Condensa reescribiendo oraciones o eliminando oraciones completas de bajo valor y manteniendo el resto literal. | sí |
| `translate_document` | Traduce archivos `.docx`/`.pdf`/`.pptx`/`.xlsx`/`.epub`/`.html`/`.txt` entre 12 idiomas conservando el diseño. | sí |
| `read_detection_report` | Lee un informe de escritura con IA de Turnitin o iThenticate: porcentaje global de IA, recuento de palabras marcadas y cada pasaje marcado con su número de palabras. | gratis |
| `check_job` | Consulta el estado de una tarea y descarga su resultado. | gratis |
| `list_jobs` | Lista tus tareas de documentos, de la más reciente a la más antigua, con su estado y créditos. | gratis |
| `cancel_job` | Cancela una tarea en cola o en ejecución; se reembolsan los créditos reservados. | gratis |
| `retry_job` | Vuelve a ejecutar una tarea fallida o cancelada con la misma configuración. | sí |
| `get_credit_balance` | Créditos restantes. | gratis |
| `start_project` | Entrega una tarea de investigación, análisis de datos o redacción a los agentes en la nube de HumanPen, con archivos locales como entrada: acotan el alcance contigo, proponen un plan, realizan el trabajo, lo someten a revisión y entregan los archivos. Requiere una clave creada con **Research projects** marcado. | al confirmar un plan |
| `get_project` | Estado actual de un proyecto: qué necesita de ti, las preguntas de alcance o el plan, el último mensaje de los agentes y las entregas. | gratis |
| `wait_for_project` | Espera hasta que un proyecto requiera tu intervención o haya finalizado. | gratis |
| `act_on_project` | Confirma el plan, responde preguntas, recarga saldo, acepta el trabajo tal como está, pausa, reanuda, cancela o envía comentarios. | al confirmar o recargar |
| `message_project` | Escribe a los agentes, con archivos adjuntos: más contexto o cambios tras una entrega (una nueva ronda). Mientras trabajan lo leen al terminar el paso en curso; `deliver_now` lo entrega de inmediato. | sí |
| `download_delivery` | Guarda una versión entregada como archivo zip. | gratis |
| `rename_project` | Cambia el nombre de un proyecto. `start_project` también acepta un `title`; si se omite, se genera un nombre a partir de la solicitud. | gratis |
| `list_projects` | Tus proyectos, del más reciente al más antiguo, con su estado y qué requiere cada uno de ti: permite encontrar proyectos iniciados en otra conversación. | gratis |
| `delete_project` | Elimina un proyecto junto con sus archivos y entregas, deteniendo cualquier trabajo en curso. No se puede deshacer. | gratis; los créditos retenidos se liquidan según el uso |

## Tres cosas que conviene saber

**Las tareas tardan minutos; las llamadas a las herramientas, no.** Cada operación
espera unos 55 segundos —suficiente para la mayoría de los documentos— y luego
devuelve un `job_id` indicando llamar a `check_job`. El trabajo continúa en el
servidor en cualquier caso; no se pierde nada porque la herramienta retorne antes.

**`ai_percent` puede ser `null`, y suele ser una buena noticia.** Turnitin
muestra `*` en lugar de un número siempre que la escritura con IA está **por
debajo del 20 %**: no cuantifica esa franja porque gran parte corresponde a
falsos positivos. Así que `null` significa «menos del 20 %, y Turnitin no
especifica más», nunca «0 %» ni «sin resultado».

**Un proyecto de investigación pregunta antes de gastar.** Su plan vuelve a ti
para que lo confirmes con `act_on_project` (a partir de ahí se cobra según el
consumo real; no hay un precio cerrado por adelantado), a menos que lo inicies
con `autonomy` y un `max_credits` que estés dispuesto a gastar: en ese caso
confirma los planes que quepan dentro del límite, responde con las opciones
recomendadas y avanza de forma autónoma sin superar nunca ese tope en todo el
proyecto. Un proyecto dura desde minutos hasta horas; `wait_for_project` espera
unos 55 segundos cada vez, así que vuelve a llamarla hasta que el proyecto te
necesite o haya terminado.

## Preguntas frecuentes

**¿Reducirá esto la puntuación de IA en Turnitin?**
Por lo general queda por debajo del 20 % en una sola pasada con `balanced` —el
umbral por debajo del cual Turnitin muestra `*` en lugar de un número. Si no
baja lo suficiente, vuelve a enviar el resultado con el nuevo informe; solo se
reescriben los pasajes que sigan marcados.

**¿Funciona también con iThenticate?**
Sí — pasa cualquiera de los dos informes. El formato se detecta directamente del archivo.

**¿Se envía mi documento al modelo?**
No. Solo se sube el archivo y la herramienta responde con una ruta. Un artículo
de 40 páginas no consume tokens.

## Política de privacidad

Los documentos que pasas a una herramienta se suben por HTTPS a la API de
HumanPen (`api.humanpen.net`) para su procesamiento; los resultados se guardan
de vuelta en tu disco y los archivos procesados permanecen en el servidor unos
7 días para que `check_job`, `retry_job` y la rehumanización gratuita puedan
acceder a ellos. El contenido del documento nunca entra en el contexto del
modelo. La política completa —qué datos se recopilan, la retención y cómo
contactarnos— está disponible en <https://humanpen.net/legal/privacy>.

## Desarrollo

```bash
npm install
npm run build
HUMANPEN_API_KEY=hp_... node selftest.mjs sample.docx report.pdf
```

`selftest.mjs` lanza el servidor compilado y se comunica con él mediante
JSON-RPC sobre stdio igual que un cliente real —verificando el protocolo, el
registro de herramientas, la limpieza de stdout y una tarea completa de extremo a
extremo, no solo que las funciones devuelvan un valor. Requiere una clave activa
y consume créditos, por lo que es una comprobación previa a cada lanzamiento y
no un paso de CI.

## Enlaces

- [Documentación de la API](https://api.humanpen.net/v1/docs.md) ·
  [Esquema OpenAPI](https://api.humanpen.net/v1/openapi.json)
- [humanpen-skill](https://github.com/humanpen/humanpen-skill) — las mismas
  operaciones como Agent Skill, si prefieres no ejecutar un servidor
- [humanpen.net](https://humanpen.net)

Apache-2.0
