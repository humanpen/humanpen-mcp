# humanpen-mcp

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/humanpen/humanpen-mcp/blob/master/LICENSE)
[![MCP](https://img.shields.io/badge/Model_Context_Protocol-stdio-000000.svg)](https://modelcontextprotocol.io)
[![Node](https://img.shields.io/badge/node-%3E%3D18-339933.svg)](https://nodejs.org)

[English](https://github.com/humanpen/humanpen-mcp/blob/master/README.md) · [简体中文](https://github.com/humanpen/humanpen-mcp/blob/master/README.zh-CN.md) · [日本語](https://github.com/humanpen/humanpen-mcp/blob/master/README.ja.md) · [한국어](https://github.com/humanpen/humanpen-mcp/blob/master/README.ko.md) · [Español](https://github.com/humanpen/humanpen-mcp/blob/master/README.es.md) · [Français](https://github.com/humanpen/humanpen-mcp/blob/master/README.fr.md) · [Deutsch](https://github.com/humanpen/humanpen-mcp/blob/master/README.de.md) · Português · [Italiano](https://github.com/humanpen/humanpen-mcp/blob/master/README.it.md) · [العربية](https://github.com/humanpen/humanpen-mcp/blob/master/README.ar.md)

[Site](https://humanpen.net) · [Preços](https://humanpen.net/pricing) · [Documentação para desenvolvedores](https://humanpen.net/developers)

> **Palavras-chave:** ai humanizer, humanizador de IA, mcp server, servidor MCP, model context protocol, detecção de IA Turnitin, turnitin ai detection, reduzir índice de IA, humanizar texto de IA, contornar detecção de IA, humanizador de DOCX, reescritor de conteúdo IA, ferramenta de escrita com IA, claude mcp, cursor mcp, relatório de IA iThenticate

**Humanize o que foi sinalizado. Preserve o restante.** Um servidor MCP para o [HumanPen](https://humanpen.net) — um humanizador de IA em nível de documento capaz de humanizar um documento inteiro, reescrever trechos selecionados pelo usuário ou focar automaticamente nos trechos sinalizados em um relatório de detecção de IA do Turnitin / iThenticate, editando arquivos `.docx` / `.pptx` no próprio arquivo original enquanto preserva formatação, tabelas, imagens, citações e fórmulas. Também converte citações entre 12 estilos, condensa para um orçamento de palavras e traduz entre 12 idiomas.

```bash
claude mcp add humanpen -s user -e HUMANPEN_API_KEY=hp_your_key -- npx -y humanpen-mcp
```

## Recursos

- **Reescrita seletiva por relatório de detecção** — importe um relatório de escrita com IA do Turnitin / iThenticate para localizar com precisão os trechos sinalizados; o conteúdo não sinalizado permanece intocado
- **Mesmo formato na entrada e na saída** — um DOCX retorna como DOCX e um PPTX como PPTX; formatação, tabelas, imagens e fórmulas permanecem intactas e o resultado continua editável
- **Estrutura acadêmica preservada** — citações no texto, listas de referências, notas de rodapé, campos de sumário (TOC), referências cruzadas, numeração de figuras, equações e formatações especiais são tratados como objetos protegidos
- **Sem injeção de erros** — reestrutura sentido e sintaxe para variar a expressão; nunca introduz erros gramaticais, ortográficos ou frases artificiais como estratégia contra detectores
- **Documentos completos** — sem limite de palavras por envio; um único arquivo pode ter até 100 MB, sem precisar dividir em caixas de texto
- **Reprocessamento gratuito** — ainda há trechos sinalizados? Re-humanize gratuitamente com um novo relatório até a taxa de IA cair para `*` ou 0%
- **Controle de contagem de palavras (experimental)** — defina um intervalo mínimo/máximo de palavras para manter a saída dentro da extensão desejada
- **Pague por reescrita** — cobrança calculada apenas sobre as palavras efetivamente alteradas, não sobre o documento inteiro; tarefas que falham ou são canceladas não custam nada; créditos nunca expiram

## Obtenha uma chave

Cadastre-se em <https://humanpen.net> e crie uma chave em
<https://humanpen.net/settings/api-keys>. Novas contas recebem créditos gratuitos
iniciais, suficientes para processar um documento e conferir o resultado.

A chave deve ficar em uma variável de ambiente, nunca em uma URL. URLs acabam em
logs de servidor, logs de proxy, histórico de shell e capturas de tela.

## Instalação

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add humanpen -s user -e HUMANPEN_API_KEY=hp_your_key -- npx -y humanpen-mcp
```

`-s user` disponibiliza o servidor em todos os projetos. O escopo padrão é `local`,
que carrega o servidor apenas no diretório em que o comando foi executado — o que
faz parecer uma instalação quebrada na primeira vez que você abre o Claude Code em outro lugar.

Se a sua versão rejeitar `-e` ([relatado no repositório oficial](https://github.com/anthropics/claude-code/issues/62332)), use o formato JSON:

```bash
claude mcp add-json humanpen -s user '{"command":"npx","args":["-y","humanpen-mcp"],"env":{"HUMANPEN_API_KEY":"hp_your_key"}}'
```
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

Em `~/.codex/config.toml`:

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

Ele também lê `${VAR}` na configuração, permitindo manter a chave no ambiente
em vez de gravá-la no arquivo:

```json
{ "mcpServers": { "humanpen": {
  "command": "npx", "args": ["-y", "humanpen-mcp"],
  "env": { "HUMANPEN_API_KEY": "${HUMANPEN_API_KEY}" }
} } }
```

`~/.codebuddy/.mcp.json` para todos os projetos, `<project>/.mcp.json` para um único projeto.
</details>

<details>
<summary><b>Gemini CLI</b></summary>

Possui o comando `gemini mcp add`, mas a ordem dos argumentos varia entre versões — execute
`gemini mcp add --help` e siga a linha de uso exibida. Informe a chave com
`-e HUMANPEN_API_KEY=...` e o escopo com `-s user`; o padrão é
`project`, válido apenas para o diretório atual.
</details>

<details>
<summary><b>Claude Desktop</b></summary>

Em `claude_desktop_config.json`. **Use o caminho absoluto para o `npx`** — execute
`which npx` e cole o resultado: aplicativos desktop são iniciados pelo sistema operacional
com um `PATH` mínimo, portanto o nome curto que funciona no terminal muitas vezes não é encontrado
aqui, e o único sintoma é as ferramentas nunca aparecerem.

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

Os três usam o mesmo formato — Cursor em `.cursor/mcp.json`, Windsurf em
`~/.codeium/windsurf/mcp_config.json`, Cline no painel de configurações MCP:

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

Em `opencode.json` — os nomes das chaves diferem um pouco dos demais clientes:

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
<summary><b>VS Code</b> — mantém a chave fora do arquivo de configuração</summary>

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

O VS Code solicita a chave uma única vez e a armazena no cofre de segredos, evitando que
ela vá parar em um arquivo que possa ser versionado no Git.
</details>

<details>
<summary><b>A partir do código-fonte</b>, ou antes de o pacote sair no npm</summary>

```bash
git clone https://github.com/humanpen/humanpen-mcp
cd humanpen-mcp && npm install && npm run build
```

Depois aponte o cliente para `node /path/to/humanpen-mcp/dist/index.js` em vez de
`npx -y humanpen-mcp`.
</details>

Qualquer cliente MCP funciona: trata-se de um servidor stdio padrão iniciado por
`npx -y humanpen-mcp` com `HUMANPEN_API_KEY` definida no ambiente.

## Ferramentas

| Ferramenta | O que faz | Créditos |
| --- | --- | --- |
| `humanize_document` | Reescreve um `.docx`/`.pptx` para soar escrito por humanos e reduzir a pontuação em detectores de IA. Opcionalmente recebe um relatório de detecção ou trechos escolhidos por você para reescrever apenas essas partes. A extensão pode ser mantida dentro de um intervalo de palavras para todo o documento ou por trecho (experimental — limitar palavras reduz a queda do índice de IA). | sim |
| `free_rehumanize` | Continua uma tarefa concluída de `humanize_document` **gratuitamente**: envie um novo relatório de detecção gerado sobre o resultado e apenas os trechos ainda sinalizados serão reescritos. Uma vez por tarefa, com limite diário; o relatório deve corresponder àquele resultado. | gratuito |
| `fix_citations` | Converte citações no texto e a lista de referências para APA 7, MLA 9, Harvard, Chicago, IEEE, Vancouver, GB/T 7714, AMA, ACS ou OSCOLA. O texto do corpo permanece intocado. | sim |
| `condense_document` | Encurta um `.docx` até uma contagem-alvo de palavras, ou apenas trechos escolhidos, cada um no seu próprio orçamento, preservando estrutura e citações. Condensa reescrevendo frases ou removendo frases inteiras de baixo valor mantendo o restante literalmente intacto. | sim |
| `translate_document` | Traduz `.docx`/`.pdf`/`.pptx`/`.xlsx`/`.epub`/`.html`/`.txt` entre 12 idiomas, mantendo o layout. | sim |
| `read_detection_report` | Lê um relatório de escrita com IA do Turnitin ou iThenticate: percentual geral de IA, contagem de palavras sinalizadas e cada trecho sinalizado com sua respectiva contagem de palavras. | gratuito |
| `check_job` | Consulta uma tarefa e baixa o resultado. | gratuito |
| `list_jobs` | Lista suas tarefas de documentos, da mais recente para a mais antiga, com status e créditos. | gratuito |
| `cancel_job` | Cancela uma tarefa na fila ou em execução; os créditos reservados são devolvidos. | gratuito |
| `retry_job` | Executa novamente uma tarefa que falhou ou foi cancelada com as mesmas configurações. | sim |
| `get_credit_balance` | Créditos restantes. | gratuito |
| `start_project` | Entrega uma tarefa de pesquisa, análise de dados ou escrita aos agentes em nuvem do HumanPen, com arquivos locais como entrada: eles alinham o escopo com você, propõem um plano, executam o trabalho, realizam revisão e entregam os arquivos. Requer uma chave criada com **Research projects** marcado. | após a confirmação do plano |
| `get_project` | Estado atual de um projeto: o que precisa de você, as perguntas de escopo ou o plano, a última mensagem dos agentes e as entregas. | gratuito |
| `wait_for_project` | Aguarda até que um projeto precise da sua resposta ou seja concluído. | gratuito |
| `act_on_project` | Confirma o plano, responde a perguntas, recarrega créditos, aceita o trabalho como está, pausa, retoma, cancela ou envia feedback. | confirmação, recarga |
| `message_project` | Envia instruções aos agentes, com arquivos: mais contexto ou alterações após uma entrega (uma nova rodada). Enquanto trabalham, eles leem após concluir a etapa atual; `deliver_now` repassa imediatamente. | sim |
| `download_delivery` | Salva uma versão entregue como arquivo zip. | gratuito |
| `rename_project` | Dá um novo nome a um projeto. `start_project` também aceita `title`; sem ele, um nome é gerado a partir da solicitação. | gratuito |
| `list_projects` | Seus projetos, do mais recente ao mais antigo, com estado e pendências: encontra projetos iniciados em outra conversa. | gratuito |
| `delete_project` | Exclui um projeto com seus arquivos e entregas, interrompendo qualquer trabalho em andamento. Não pode ser desfeito. | gratuito; créditos retidos são acertados pelo uso |

## Três coisas que vale saber

**As tarefas levam minutos; as chamadas de ferramenta, não.** Cada operação aguarda cerca de 55 segundos
— tempo suficiente para a maioria dos documentos — e então retorna um `job_id` com a instrução de chamar
`check_job`. O processamento continua no servidor de qualquer forma; nada se perde quando a ferramenta
retorna antes.

**`ai_percent` pode ser `null`, e geralmente isso é uma boa notícia.** O Turnitin exibe
`*` em vez de um número sempre que o índice de escrita por IA fica **abaixo de 20%** — ele não
quantifica essa faixa porque há muitos falsos positivos. Portanto, `null` significa
"abaixo de 20%, e o Turnitin não informa mais do que isso", nunca "0%" e nunca "sem resultado".

**Um projeto de pesquisa pergunta antes de gastar.** O plano volta para você confirmar com
`act_on_project` (a cobrança ocorre pelo consumo real; não há preço fechado antecipado), a menos que você o inicie com `autonomy` e um `max_credits` que esteja disposto a gastar: nesse caso ele confirma
planos compatíveis, responde com as alternativas recomendadas e prossegue sozinho, sem nunca ultrapassar esse teto em todo o
projeto. Um projeto dura de minutos a horas; `wait_for_project` aguarda cerca de 55 segundos por vez, então chame novamente
até o projeto precisar de você ou ser concluído.

## Perguntas frequentes

**Isso realmente reduz a pontuação de IA no Turnitin?**
Geralmente fica abaixo de 20% em uma única passada com `balanced` — o limite abaixo do qual
o Turnitin exibe `*` em vez de um número. Se ainda passar, envie o resultado novamente com
o novo relatório; apenas os trechos ainda sinalizados serão reescritos.

**Funciona também com o iThenticate?**
Sim — passe qualquer um dos dois relatórios. O formato é detectado automaticamente a partir do arquivo.

**Meu documento é enviado para o modelo?**
Não. A ferramenta envia o arquivo e responde com um caminho local. Um artigo de 40 páginas não consome tokens.

## Política de Privacidade

Os documentos passados a uma ferramenta são enviados via HTTPS para a API do HumanPen
(`api.humanpen.net`) para processamento; os resultados são gravados de volta no seu disco, e
os arquivos processados ficam armazenados no servidor por cerca de 7 dias para que `check_job`, `retry_job`
e a re-humanização gratuita possam acessá-los. O conteúdo do documento nunca entra no contexto
do modelo. A política completa — dados coletados, retenção e contato —
está disponível em <https://humanpen.net/legal/privacy>.

## Desenvolvimento

```bash
npm install
npm run build
HUMANPEN_API_KEY=hp_... node selftest.mjs sample.docx report.pdf
```

`selftest.mjs` inicia o servidor compilado e se comunica com ele em JSON-RPC via stdio
como um cliente real faria — validando o protocolo, o registro das ferramentas, a limpeza
de stdout e uma tarefa ponta a ponta, não apenas se as funções retornam. Ele exige uma
chave ativa e consome créditos, funcionando como verificação pré-lançamento e não como etapa de CI.

## Links

- [Documentação da API](https://api.humanpen.net/v1/docs.md) ·
  [Esquema OpenAPI](https://api.humanpen.net/v1/openapi.json)
- [humanpen-skill](https://github.com/humanpen/humanpen-skill) — as mesmas
  operações como Agent Skill, caso prefira não executar um servidor
- [humanpen.net](https://humanpen.net)

Apache-2.0
