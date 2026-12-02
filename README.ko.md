# humanpen-mcp

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/humanpen/humanpen-mcp/blob/master/LICENSE)
[![MCP](https://img.shields.io/badge/Model_Context_Protocol-stdio-000000.svg)](https://modelcontextprotocol.io)
[![Node](https://img.shields.io/badge/node-%3E%3D18-339933.svg)](https://nodejs.org)

[English](https://github.com/humanpen/humanpen-mcp/blob/master/README.md) · [简体中文](https://github.com/humanpen/humanpen-mcp/blob/master/README.zh-CN.md) · [日本語](https://github.com/humanpen/humanpen-mcp/blob/master/README.ja.md) · 한국어 · [Español](https://github.com/humanpen/humanpen-mcp/blob/master/README.es.md) · [Français](https://github.com/humanpen/humanpen-mcp/blob/master/README.fr.md) · [Deutsch](https://github.com/humanpen/humanpen-mcp/blob/master/README.de.md) · [Português](https://github.com/humanpen/humanpen-mcp/blob/master/README.pt.md) · [Italiano](https://github.com/humanpen/humanpen-mcp/blob/master/README.it.md) · [العربية](https://github.com/humanpen/humanpen-mcp/blob/master/README.ar.md)

[웹사이트](https://humanpen.net) · [요금제](https://humanpen.net/pricing) · [개발자 문서](https://humanpen.net/developers)

> **키워드:** AI humanizer, MCP server, Model Context Protocol, Turnitin AI 검사, AI 탐지율 감소, AI 텍스트 휴머나이즈, AI 탐지 우회, docx AI 휴머나이저, AI 글쓰기 재작성, AI 작문 도구, Claude MCP, Cursor MCP, iThenticate AI 리포트

**지정된 부분만 휴머나이즈하고, 나머지는 그대로 유지합니다.** [HumanPen](https://humanpen.net)을 위한 MCP 서버입니다. 문서 전체를 휴머나이즈하거나, 사용자가 선택한 단락만 다시 작성하거나, Turnitin / iThenticate AI 탐지 리포트에서 표시된 문장만 자동으로 겨냥해 `.docx` / `.pptx` 파일을 직접 편집하며 서식, 표, 이미지, 인용, 수식은 온전히 보존합니다. 또한 12가지 스타일 간의 인용 변환, 목표 단어 수에 맞춘 요약(축약), 12개 언어 간 번역도 지원합니다.

```bash
claude mcp add humanpen -s user -e HUMANPEN_API_KEY=hp_your_key -- npx -y humanpen-mcp
```

## 주요 기능

- **탐지 리포트 기반 선택적 재작성** — Turnitin / iThenticate AI Writing Report를 불러와 표시된 단락만 정확히 찾아 다시 작성하며, 표시되지 않은 내용은 전혀 건드리지 않습니다
- **입력 서식 그대로 출력** — DOCX는 DOCX로, PPTX는 PPTX로 반환되며 서식, 표, 이미지, 수식이 손상 없이 유지되고 결과 파일도 그대로 편집할 수 있습니다
- **학술 구조 보존** — 본문 내 인용, 참고문헌 목록, 각주, 목차(TOC) 필드, 상호 참조, 그림 번호, 수식 및 특수 서식을 보호 대상으로 취급해 그대로 유지합니다
- **오류 주입 없음** — 의미와 문장 구조를 재구성해 표현을 바꿀 뿐, AI 탐지를 피하기 위해 일부러 문법 오류나 오탈자, 부자연스러운 문장을 삽입하지 않습니다
- **장문 문서 전체 처리** — 입력 단어 수 제한이 없으며 단일 파일 최대 100 MB까지 지원하므로 텍스트 상자에 쪼개 넣을 필요가 없습니다
- **남은 부분 무료 재실행** — 아직 탐지율이 남아 있다면 최신 리포트로 무료 재휴머나이즈를 실행해 AI 비율이 `*` 또는 0%로 떨어질 때까지 이어서 다듬을 수 있습니다
- **단어 수 제어(실험적 기능)** — 최소/최대 단어 수 범위를 지정해 출력 길이를 목표 범위 안에 맞출 수 있습니다
- **실제 수정량 기반 과금** — 문서 전체가 아니라 실제로 수정된 단어 수에만 과금되며, 실패하거나 취소된 작업은 비용이 청구되지 않고 크레딧은 만료되지 않습니다

## API 키 발급

<https://humanpen.net>에서 회원가입한 뒤 <https://humanpen.net/settings/api-keys>에서
키를 생성하세요. 신규 계정에는 문서를 한 번 돌려 결과를 확인해 볼 수 있을 만큼의
무료 크레딧이 제공됩니다.

API 키는 반드시 환경 변수에 설정해야 하며 URL에 포함해서는 안 됩니다. URL은
서버 로그, 프록시 로그, 셸 히스토리 및 스크린샷에 그대로 남기 때문입니다.

## 설치 방법

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add humanpen -s user -e HUMANPEN_API_KEY=hp_your_key -- npx -y humanpen-mcp
```

`-s user` 옵션을 주면 모든 프로젝트에 적용됩니다. 기본 범위는 `local`이므로
명령을 실행한 디렉터리에서만 서버가 로드되며, 다른 경로에서 Claude Code를 처음
열었을 때 설치가 안 된 것처럼 보일 수 있습니다.

사용 중인 버전에서 `-e` 옵션을 거부하는 경우([업스트림 이슈
보고](https://github.com/anthropics/claude-code/issues/62332)) JSON 형식을
사용하세요:

```bash
claude mcp add-json humanpen -s user '{"command":"npx","args":["-y","humanpen-mcp"],"env":{"HUMANPEN_API_KEY":"hp_your_key"}}'
```
</details>

<details>
<summary><b>OpenAI Codex</b></summary>

`~/.codex/config.toml` 파일에 추가:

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

설정 파일에서 `${VAR}` 치환도 지원하므로 키를 파일에 적지 않고 환경 변수에
그대로 둘 수 있습니다:

```json
{ "mcpServers": { "humanpen": {
  "command": "npx", "args": ["-y", "humanpen-mcp"],
  "env": { "HUMANPEN_API_KEY": "${HUMANPEN_API_KEY}" }
} } }
```

모든 프로젝트에 적용하려면 `~/.codebuddy/.mcp.json`, 특정 프로젝트에만 적용하려면 `<project>/.mcp.json`을 사용하세요.
</details>

<details>
<summary><b>Gemini CLI</b></summary>

`gemini mcp add` 명령을 제공하지만 버전에 따라 인자 순서가 다를 수 있으므로
`gemini mcp add --help`를 실행해 출력되는 사용법을 따르세요. 키는
`-e HUMANPEN_API_KEY=...`로, 범위는 `-s user`로 전달합니다. 기본값은
`project`로, 명령을 실행한 디렉터리에서만 동작합니다.
</details>

<details>
<summary><b>Claude Desktop</b></summary>

`claude_desktop_config.json` 파일에 추가합니다. **`npx`의 절대 경로를 사용하세요** —
터미널에서 `which npx`를 실행해 나온 경로를 붙여 넣으세요. 데스크톱 앱은 OS가
최소한의 `PATH`만 설정해 실행하므로 터미널에서는 잘 동작하던 짧은 명령어 이름을
찾지 못하는 경우가 많으며, 이 경우 별다른 오류 없이 도구 목록만 나타나지 않게 됩니다.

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

세 클라이언트 모두 동일한 형식을 사용합니다 — Cursor는 `.cursor/mcp.json`, Windsurf는
`~/.codeium/windsurf/mcp_config.json`, Cline은 MCP 설정 패널에 입력하세요:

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

`opencode.json` 파일에 추가합니다 — 키 이름이 다른 클라이언트와 약간 다릅니다:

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
<summary><b>VS Code</b> — 설정 파일에 키를 저장하지 않는 방식</summary>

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

VS Code가 한 번만 입력을 요청한 뒤 자체 시크릿 저장소에 키를 보관하므로,
Git에 커밋할 수 있는 설정 파일에 키가 남지 않습니다.
</details>

<details>
<summary><b>소스 코드에서 빌드</b> (또는 npm 배포 전 사용)</summary>

```bash
git clone https://github.com/humanpen/humanpen-mcp
cd humanpen-mcp && npm install && npm run build
```

그런 다음 클라이언트 설정에서 `npx -y humanpen-mcp` 대신 `node /path/to/humanpen-mcp/dist/index.js`를
가리키도록 지정하세요.
</details>

`HUMANPEN_API_KEY`가 환경 변수로 전달되는 일반 stdio 서버이므로 어떤 MCP
클라이언트에서도 동작합니다.

## 제공 도구

| 도구 | 기능 | 크레딧 |
| --- | --- | --- |
| `humanize_document` | `.docx`/`.pptx` 파일을 사람이 쓴 것처럼 자연스럽게 다듬어 AI 탐지 점수를 낮춥니다. 선택적으로 탐지 리포트나 직접 고른 단락만 전달해 해당 부분만 다시 작성할 수 있으며, 문서 전체 또는 단락별 단어 수 범위도 지정할 수 있습니다(실험적 기능 — 단어 수를 제한하면 AI 탐지율 감소 효과가 약해집니다). | 사용 |
| `free_rehumanize` | 완료된 `humanize_document` 작업을 **무료로** 이어서 처리합니다. 결과 파일의 새 탐지 리포트를 업로드하면 여전히 표시된 단락만 다시 작성합니다. 작업당 1회, 일일 횟수 제한이 있으며, 리포트는 해당 결과 파일과 일치해야 합니다. | 무료 |
| `fix_citations` | 본문 내 인용과 참고문헌 목록을 APA 7, MLA 9, Harvard, Chicago, IEEE, Vancouver, GB/T 7714, AMA, ACS 또는 OSCOLA 스타일로 변환합니다. 본문 텍스트는 건드리지 않습니다. | 사용 |
| `condense_document` | 구조와 인용을 유지한 채 `.docx` 문서를 목표 단어 수로 줄이거나, 선택한 단락만 각각의 단어 예산에 맞춰 축약합니다. 문장을 다시 써서 줄이거나, 중요도가 낮은 문장 전체를 삭제하고 나머지는 원문 그대로 남기는 방식을 선택할 수 있습니다. | 사용 |
| `translate_document` | `.docx`/`.pdf`/`.pptx`/`.xlsx`/`.epub`/`.html`/`.txt` 문서를 레이아웃을 유지한 채 12개 언어 간 번역합니다. | 사용 |
| `read_detection_report` | Turnitin 또는 iThenticate AI Writing 리포트를 읽어 전체 AI 비율, 표시된 단어 수, 표시된 각 단락과 단어 수를 반환합니다. | 무료 |
| `check_job` | 작업 상태를 조회하고 결과 파일을 다운로드합니다. | 무료 |
| `list_jobs` | 내 문서 작업 목록을 최신순으로 상태 및 크레딧과 함께 조회합니다. | 무료 |
| `cancel_job` | 대기 중이거나 실행 중인 작업을 취소합니다. 예약된 크레딧은 반환됩니다. | 무료 |
| `retry_job` | 실패하거나 취소된 작업을 동일한 설정으로 다시 실행합니다. | 사용 |
| `get_credit_balance` | 남은 크레딧 잔액을 확인합니다. | 무료 |
| `start_project` | 로컬 파일을 입력으로 전달해 연구, 데이터 분석 또는 글쓰기 작업을 HumanPen 클라우드 에이전트에게 맡깁니다. 에이전트가 요구사항을 함께 구체화하고 계획을 제안한 뒤 작업을 수행하고 검토를 거쳐 결과 파일을 전달합니다. **Research projects** 항목을 체크해 발급한 키가 필요합니다. | 계획 확정 시 과금 |
| `get_project` | 프로젝트의 현재 상태를 확인합니다. 사용자에게 필요한 조치, 구체화 질문 또는 계획, 에이전트의 마지막 메시지, 전달된 결과물을 조회합니다. | 무료 |
| `wait_for_project` | 프로젝트가 사용자의 응답을 필요로 하거나 완료될 때까지 대기합니다. | 무료 |
| `act_on_project` | 계획 확정, 질문 답변, 크레딧 충전, 현재 상태 그대로 수락, 일시 중지, 재개, 취소, 피드백 전달을 수행합니다. | 확정·충전 시 |
| `message_project` | 에이전트에게 파일과 함께 메시지를 보냅니다. 추가 맥락을 전달하거나 결과물 수령 후 수정(새 라운드)을 요청할 때 사용합니다. 작업 중에는 현재 단계가 끝난 뒤 메시지를 읽으며, `deliver_now`를 사용하면 즉시 전달됩니다. | 사용 |
| `download_delivery` | 전달된 버전의 결과물을 zip 파일로 저장합니다. | 무료 |
| `rename_project` | 프로젝트에 새 이름을 지정합니다. `start_project`에서도 `title`을 받을 수 있으며, 생략하면 요청 내용을 바탕으로 이름이 자동 생성됩니다. | 무료 |
| `list_projects` | 내 프로젝트를 최신순으로 상태 및 필요한 조치와 함께 나열합니다. 다른 대화에서 시작한 프로젝트를 찾을 때 유용합니다. | 무료 |
| `delete_project` | 파일과 결과물을 포함해 프로젝트를 삭제하고 진행 중인 작업을 중단합니다. 삭제 후에는 되돌릴 수 없습니다. | 무료 (보류된 크레딧은 사용량에 따라 정산) |

## 알아두면 좋은 세 가지

**작업은 몇 분 걸리지만 도구 호출은 금방 반환됩니다.** 각 작업은 약 55초 동안
대기한 뒤(대부분의 문서가 이 안에 완료됩니다), 아직 진행 중이면 `check_job`을
호출하라는 안내와 함께 `job_id`를 반환합니다. 도구가 먼저 반환되더라도 서버에서는
작업이 계속 진행되므로 손실되는 내용은 없습니다.

**`ai_percent`가 `null`일 수 있으며, 보통 좋은 신호입니다.** Turnitin은 AI 작성
비율이 **20% 미만**이면 숫자 대신 `*`을 표시합니다. 이 구간은 오탐 비율이 너무
높아 수치를 매기지 않기 때문입니다. 따라서 `null`은 "20% 미만이며 Turnitin이 더
이상 수치를 제시하지 않음"을 뜻하며, 절대 "0%"나 "결과 없음"이 아닙니다.

**연구 프로젝트는 비용을 쓰기 전에 먼저 확인을 받습니다.** 사전에 정해진 고정
가격은 없으며, 에이전트가 제안한 계획을 사용자가 `act_on_project`로 확정해야 이후
사용량에 따라 과금됩니다. 단, `autonomy`와 지출 가능한 `max_credits`를 지정해
시작하면 조건에 맞는 계획은 자동으로 확정하고 권장 답변을 선택해 프로젝트 전체
상한선을 넘지 않는 범위에서 자율적으로 진행합니다. 프로젝트는 수 분에서 수 시간까지
걸릴 수 있으며, `wait_for_project`는 한 번에 약 55초씩 대기하므로 사용자 입력이
필요하거나 완료될 때까지 반복 호출하세요.

## 자주 묻는 질문

**Turnitin AI 점수를 낮출 수 있나요?**
보통 `balanced` 모드로 한 번만 돌려도 Turnitin이 숫자 대신 `*`을 표시하는
기준인 20% 미만으로 내려갑니다. 기준에 미치지 못하면 결과 문서와 새 리포트를
다시 전달하세요. 여전히 표시된 단락만 골라 다시 작성됩니다.

**iThenticate 리포트도 지원하나요?**
네, 어느 쪽 리포트를 전달해도 됩니다. 파일에서 형식을 자동으로 판별합니다.

**내 문서 내용이 모델에 전송되나요?**
아니요. 도구는 파일을 업로드하고 경로만 응답으로 돌려줍니다. 40페이지짜리 논문이라도 토큰을 전혀 소모하지 않습니다.

## 개인정보 처리방침

도구로 전달한 문서는 처리를 위해 HTTPS를 통해 HumanPen API(`api.humanpen.net`)로
업로드되며, 결과물은 사용자의 디스크에 다시 저장됩니다. 처리된 파일은 `check_job`,
`retry_job`, 무료 재휴머나이즈 기능을 위해 서버에 약 7일간 보관됩니다. 문서 내용은
모델의 컨텍스트에 절대 들어가지 않습니다. 수집 항목, 보관 기간 및 문의 방법이 담긴
전체 정책은 <https://humanpen.net/legal/privacy>에서 확인할 수 있습니다.

## 개발

```bash
npm install
npm run build
HUMANPEN_API_KEY=hp_... node selftest.mjs sample.docx report.pdf
```

`selftest.mjs`는 빌드된 서버를 직접 띄우고 실제 클라이언트처럼 stdio를 통해
JSON-RPC 통신을 주고받으며 프로토콜, 도구 등록, stdout 청결도 및 실제 종단간
작업 한 건을 검증합니다. 함수가 단순히 반환되는지만 확인하는 테스트가 아니므로 실제
API 키가 필요하고 크레딧을 소모하며, CI 단계가 아닌 배포 전 검증용으로 사용합니다.

## 링크

- [API 문서](https://api.humanpen.net/v1/docs.md) ·
  [OpenAPI 스키마](https://api.humanpen.net/v1/openapi.json)
- [humanpen-skill](https://github.com/humanpen/humanpen-skill) — 서버를 띄우지 않고
  Agent Skill로 동일한 작업을 사용하고 싶을 때
- [humanpen.net](https://humanpen.net)

Apache-2.0
