# AI 코딩 에이전트 핸디북
### GitHub Copilot · OpenAI Codex · Claude Code 통합본 (Markdown Edition)

> 이 문서는 **2026-03-12 기준**으로 GitHub, OpenAI, Anthropic의 **공식 문서**를 바탕으로 다시 정리한 마크다운 버전입니다.  
> 기능 이름이나 지원 범위는 빠르게 바뀔 수 있으니, 실제 도입 전에는 문서 말미의 공식 링크를 한 번 더 확인하세요.

---

## 목차

1. [들어가며](#들어가며)  
2. [세 도구를 한 장으로 이해하기](#세-도구를-한-장으로-이해하기)  
3. [GitHub Copilot 핸디북](#github-copilot-핸디북)  
4. [OpenAI Codex 핸디북](#openai-codex-핸디북)  
5. [Claude Code 핸디북](#claude-code-핸디북)  
6. [어떤 도구를 고르면 좋은가](#어떤-도구를-고르면-좋은가)  
7. [세 도구를 함께 쓰는 운영 패턴](#세-도구를-함께-쓰는-운영-패턴)  
8. [실전 도입 체크리스트](#실전-도입-체크리스트)  
9. [공식 문서 출처](#공식-문서-출처)  

---

## 들어가며

최근의 AI 개발 도구는 단순한 “코드 자동완성”을 넘어서, **코드를 읽고, 수정하고, 실행하고, 검증하고, 심지어 PR까지 만드는 에이전트형 도구**로 이동하고 있습니다. GitHub Copilot, OpenAI Codex, Claude Code는 모두 이 흐름 위에 있지만, 세 도구가 잘하는 지점은 조금씩 다릅니다.[^gh-what] [^codex-overview] [^claude-overview]

이 문서의 목표는 세 가지입니다.

1. **각 도구가 정확히 무엇인지**를 이해한다.  
2. **어떤 문제를 해결하려고 나온 도구인지**를 실무 관점으로 해석한다.  
3. 단순 소개를 넘어서 **바로 적용 가능한 파일 구조와 운영 습관**까지 한 번에 잡는다.  

중요한 점이 하나 있습니다.  
공식 문서는 보통 “이 도구가 무엇을 할 수 있는지”를 설명하지, “왜 이런 문제를 해결하려고 나왔는지”를 직접 길게 해설하지는 않습니다. 그래서 이 문서의 **‘해결하려는 문제’ 섹션은 공식 기능 설명을 바탕으로 한 실무적 해석**입니다. 즉, 마케팅 문구를 옮긴 것이 아니라, 공식 기능이 겨냥하는 병목을 개발 워크플로 관점에서 재구성한 내용입니다.

---

## 세 도구를 한 장으로 이해하기

### 공통적으로 해결하려는 문제

세 도구는 출발점이 달라도, 공통적으로 아래 병목을 줄이려는 방향을 갖고 있습니다.

- 작은 반복 작업이 너무 많다.  
  예: 테스트 뼈대 만들기, 문서 갱신, 리팩터링, PR 설명 정리, 스타일 맞추기
- 코드베이스 문맥이 크고 복잡하다.  
  예: 어디를 고쳐야 하는지 찾는 데 시간이 오래 걸림
- 사람의 집중력이 자주 끊긴다.  
  예: IDE ↔ 터미널 ↔ GitHub ↔ 브라우저를 계속 왔다 갔다 함
- 긴 작업은 “지금 당장 화면 앞에 붙어 있어야” 한다.  
  예: 에이전트가 백그라운드에서 알아서 끝내고 검토만 받는 흐름이 부족함
- 팀 규칙을 매번 다시 설명해야 한다.  
  예: 빌드 명령, 테스트 방식, 폴더 규칙, 리뷰 기준을 계속 프롬프트에 반복 입력함

이 공통 문제 위에서 각 도구는 서로 다른 답을 내놓습니다.

### 한눈 비교

| 항목 | GitHub Copilot | OpenAI Codex | Claude Code |
|---|---|---|---|
| 기본 정체성 | GitHub/IDE 중심의 AI 코딩 어시스턴트 + 코딩 에이전트 | 로컬·IDE·앱·클라우드를 잇는 OpenAI의 코딩 에이전트 | 터미널/IDE/데스크톱/웹에서 동작하는 agentic coding 환경 |
| 강점 | **에디터 안에서 바로 쓰기 쉽다**. GitHub PR/리뷰 흐름과 잘 이어진다. | **로컬 ↔ 클라우드 핸드오프**와 **병렬 작업**이 강하다. | **자율성 높은 터미널 작업**, **CLAUDE.md**, **hooks/subagents/skills** 조합이 강하다. |
| 잘 맞는 팀 | 이미 GitHub + VS Code/JetBrains 중심 | 긴 작업을 병렬 위임하고 싶은 팀 | CLI 중심 개발, 커스텀 자동화가 많은 팀 |
| 핵심 설정 파일 | `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md`, `.github/prompts/*.prompt.md`, `.github/agents/*.md` | `AGENTS.md`, `AGENTS.override.md`, `.agents/skills/**/SKILL.md`, `~/.codex/config.toml` | `CLAUDE.md`, `.claude/rules/*.md`, `.claude/skills/**/SKILL.md`, `.claude/settings*.json`, `REVIEW.md` |
| 대표 사용감 | “페어 프로그래밍 + GitHub 통합” | “코딩 작업을 병렬 위임하는 작업실” | “코드베이스를 직접 탐험하고 실행하는 자율형 엔지니어” |

근거가 되는 공식 문서만 놓고 보면, Copilot은 **IDE/CLI/GitHub 웹 안에서의 보조와 협업**, Codex는 **여러 환경을 잇는 코딩 에이전트와 클라우드 위임**, Claude Code는 **에이전트형 터미널/IDE 작업과 메모리·훅·서브에이전트 기반 운영**에 무게가 실려 있습니다.[^gh-what] [^gh-features] [^gh-vscode-agents] [^codex-overview] [^codex-plan] [^codex-cloud] [^claude-overview] [^claude-how] [^claude-memory]

---

## GitHub Copilot 핸디북

### 1) GitHub Copilot이란?

GitHub Copilot은 GitHub가 제공하는 **AI coding assistant**입니다.  
IDE 안에서 코드 제안을 받거나, Copilot Chat으로 질문하거나, CLI에서 쓰거나, GitHub 웹에서 코딩 에이전트에게 작업을 맡길 수 있습니다.[^gh-what] [^gh-features]

공식 문서 기준으로 Copilot은 다음 범주의 기능을 제공합니다.[^gh-features]

- IDE에서의 코드 제안
- Copilot Chat
- Copilot CLI
- Copilot coding agent
- Copilot code review
- PR 요약 등 GitHub 협업 기능

즉, Copilot은 “한 기능”이 아니라 **GitHub 생태계 전반으로 퍼진 개발 보조 레이어**에 가깝습니다.

### 2) 어떤 문제를 해결하려고 나왔나?

실무적으로 보면 Copilot은 특히 아래 문제를 줄이려는 도구입니다.

#### A. “코드 한 줄 쓰기 전의 마찰”
가장 기본적인 문제는 **작은 코드 조각도 매번 처음부터 손으로 써야 하는 마찰**입니다. Copilot의 인라인 제안은 이 부분을 줄입니다.[^gh-what]

#### B. “질문은 많은데 IDE를 떠나기 싫다”
개발자는 계속 이런 질문을 합니다.

- 이 함수 어디서 호출되지?
- 이 버그 원인 뭐지?
- 이 로직 테스트 어떻게 짜지?
- 이 코드 리팩터링 방향이 맞나?

Copilot Chat과 Copilot CLI는 이런 질문을 **개발 환경 안에서 바로 해결**하려는 흐름입니다.[^gh-features] [^gh-cli]

#### C. “PR과 리뷰까지 AI가 같이 들어오면 좋겠다”
Copilot coding agent는 이슈를 받아 작업하고 PR을 열 수 있고, code review는 리뷰 보조를 제공합니다. 즉 Copilot은 “에디터 안 조수”에서 끝나지 않고 **GitHub 협업 루프 자체**를 줄이려는 방향으로 확장되었습니다.[^gh-features] [^gh-coding-agent]

#### D. “도구는 있는데 팀 문맥이 없다”
Copilot이 똑똑해 보여도 팀 규칙을 모르면 계속 어긋납니다. 그래서 GitHub는 repository instructions, path-specific instructions, prompt files, custom agents 같은 **문맥 주입 구조**를 제공합니다.[^gh-instructions] [^gh-prompt-files] [^gh-custom-agents]

### 3) GitHub Copilot이 특히 잘 맞는 경우

- 이미 **GitHub 중심 협업**이 팀 표준인 경우
- VS Code, Visual Studio, JetBrains 같은 **IDE 중심 개발**이 많은 경우
- “에이전트에게 완전 위임”보다 **사람이 계속 옆에서 보며 수정**하는 흐름을 선호하는 경우
- PR, 리뷰, 요약, 이슈-PR 연결 등 **GitHub 워크플로와 한 몸처럼 쓰고 싶은 경우**

### 4) Copilot을 잘 쓰는 핵심 운영 방식

Copilot은 한 번에 크게 도입하기보다, **세 층으로 나눠서 쓰는 것**이 효율적입니다.

#### 4-1. 층 1: 인라인 제안과 채팅
가장 쉬운 시작점입니다.

- 인라인 제안: 반복 코드를 빠르게 생성
- 채팅: 코드 설명, 디버깅 아이디어, 테스트 초안
- Edits/Agent mode: 여러 파일을 건드리는 작업

Copilot Edits의 agent mode는 특정 태스크를 주면 파일 선택, 코드 변경, 터미널 명령 실행을 자율적으로 이어 가며 문제를 해결하는 방향에 맞춰져 있습니다.[^gh-features]

#### 4-2. 층 2: CLI와 계획 모드
GitHub Copilot CLI는 터미널 안에서 Copilot을 쓰게 해 주며, interactive 모드와 programmatic 모드를 제공합니다. 또 interactive 인터페이스에는 기본 ask/execute 모드 외에 **plan mode**가 있어, 코드를 쓰기 전에 구조화된 구현 계획을 세울 수 있습니다.[^gh-cli]

이건 “바로 수정하기 전에 먼저 설계를 잡고 싶다”는 팀에 특히 좋습니다.

#### 4-3. 층 3: 코딩 에이전트와 PR 위임
작업이 명확하고 검토 포인트가 분명할수록, Copilot coding agent에 맡기기 좋아집니다.  
예를 들어:

- 테스트 보강
- 문서 업데이트
- 작은 기능 추가
- 버그 수정
- 기술 부채 정리

이 경우 Copilot은 작업을 백그라운드에서 수행하고 PR을 열어 사람 검토를 받는 흐름으로 연결됩니다.[^gh-coding-agent]

### 5) Copilot에서 가장 중요한 파일들

#### 5-1. `.github/copilot-instructions.md`
가장 먼저 만드는 파일입니다.  
GitHub Docs와 VS Code 문서는 이 파일을 **repo 전체에 적용되는 always-on instructions**의 핵심으로 설명합니다.[^gh-instructions] [^vscode-instructions]

```md
# .github/copilot-instructions.md

## Project context
- This repository is a TypeScript monorepo.
- Frontend lives in `apps/web`.
- Backend lives in `apps/api`.
- Shared contracts live in `packages/shared`.

## Engineering rules
- Prefer small functions with a single responsibility.
- Avoid adding new dependencies unless necessary.
- Validate external input at API boundaries.
- Keep public API changes backward-compatible unless explicitly requested.

## Quality checks
- After code changes, run `pnpm lint` and `pnpm test`.
- When changing API contracts, update tests and docs together.

## Output style
- Explain non-obvious tradeoffs briefly.
- Preserve existing naming and folder conventions.
```

이 파일에는 보통 아래만 넣으면 충분합니다.

- 저장소 구조
- 빌드/테스트 명령
- 기술 스택
- 아키텍처 핵심 제약
- 절대 어기면 안 되는 규칙

너무 많은 걸 넣으면 오히려 흐려집니다.

#### 5-2. `.github/instructions/*.instructions.md`
이 파일은 **특정 파일/경로에만 적용되는 규칙**을 넣는 용도입니다.  
파일명은 `.instructions.md`로 끝나야 하며, YAML frontmatter의 `applyTo`로 범위를 지정합니다.[^gh-instructions]

```md
---
applyTo: "**/*.ts,**/*.tsx"
---
## TypeScript rules
- Avoid `any`; prefer explicit types or `unknown`.
- Reuse shared types from `packages/shared`.
- Add tests for parsing, validation, and edge cases.
```

좋은 사용 예:

- frontend 전용 규칙
- backend 전용 규칙
- migration 파일 규칙
- test 파일 규칙

#### 5-3. `.github/prompts/*.prompt.md`
Prompt file은 **반복 작업을 재사용 가능한 slash command 형태**로 묶는 방식입니다.  
GitHub 문서 기준 현재 public preview이며, VS Code/Visual Studio/JetBrains에서 사용할 수 있습니다.[^gh-prompt-files]

VS Code 문서 기준 workspace 기본 위치는 `.github/prompts`이고, 파일 확장자는 `.prompt.md`입니다. YAML frontmatter에서 `description`, `name`, `agent` 등을 지정할 수 있습니다.[^vscode-prompt-files]

```md
---
description: "Generate tests for the current file"
agent: agent
---
Generate unit tests for [${fileBasename}](${file}).

- Put the test next to the source file.
- Cover happy path, edge cases, and failure cases.
- Use the project's existing test style.
- Do not change production code unless required to make the test pass.
```

좋은 prompt file 예:

- 테스트 생성
- PR 설명 작성
- API 문서 초안 생성
- 보안 리뷰 체크리스트
- 리팩터링 계획 생성

#### 5-4. `.github/agents/*.md`
Copilot custom agent는 “특정 업무 전용 Copilot teammate”를 만드는 방식입니다.  
GitHub Docs에 따르면 agent profile은 Markdown + YAML frontmatter 형식이며, `name`, `description`, `prompt`, `tools` 같은 속성을 둘 수 있습니다.[^gh-custom-agents]

```md
---
name: readme-creator
description: Agent specializing in creating and improving README files
---

You are a documentation specialist focused on README files.

- Work only on README or closely related documentation files.
- Keep examples copy-paste friendly.
- Prefer relative links for files inside the repository.
- Do not modify application code unless explicitly requested.
```

이건 매번 “README 전문가처럼 행동해줘”라고 설명하는 대신, **역할을 파일로 굳히는 방식**이라고 보면 됩니다.

### 6) Copilot에서 기억할 중요한 포인트

- VS Code 문서 기준, **custom instructions는 inline suggestions에는 직접 반영되지 않고 채팅 컨텍스트에 적용**됩니다.[^vscode-instructions]
- VS Code는 `.github/copilot-instructions.md`뿐 아니라 `AGENTS.md`, `CLAUDE.md`도 instruction source로 다룰 수 있어, 여러 에이전트 도구를 섞어 쓰는 팀에 유리합니다.[^vscode-instructions]
- VS Code는 `/init`으로 workspace instructions를 생성할 수 있고, 최근에는 `/create-prompt`, `/create-instruction`, `/create-skill`, `/create-agent`, `/create-hook` 같은 생성 흐름도 제공합니다.[^vscode-instructions] [^vscode-create]

### 7) Copilot 도입 한 줄 요약

> **Copilot은 “에디터 안에서 가장 빨리 붙는 AI”이자, GitHub 협업 루프까지 확장되는 보조 도구**입니다.  
> 제일 잘 쓰는 방법은 “무작정 많이 시키기”가 아니라, **instructions + prompt files + agent profiles로 팀 문맥을 구조화하는 것**입니다.

---

## OpenAI Codex 핸디북

### 1) OpenAI Codex란?

OpenAI 공식 문서 기준 Codex는 **software development를 위한 OpenAI의 coding agent**입니다.  
CLI, IDE extension, Codex app, cloud/web 등 여러 환경에서 동작하며, 로컬에서 함께 작업할 수도 있고, 클라우드에 작업을 위임할 수도 있습니다.[^codex-overview] [^codex-cli] [^codex-cloud] [^codex-plan]

도구 이름은 하나지만 사용감은 크게 두 갈래입니다.

1. **로컬/IDE에서 함께 일하는 Codex**
2. **클라우드에서 백그라운드로 위임하는 Codex**

이 둘을 이어 주는 것이 Codex의 중요한 특징입니다.

### 2) 어떤 문제를 해결하려고 나왔나?

Codex가 겨냥하는 문제는 꽤 명확합니다.

#### A. “긴 작업을 사람 손으로 계속 붙들고 있어야 한다”
OpenAI 문서와 Help Center 설명을 보면 Codex는 로컬 툴에서 함께 작업할 수 있을 뿐 아니라, 클라우드에서 백그라운드로 돌아가며 작업을 계속 진행할 수 있습니다.[^codex-cloud] [^codex-plan]

즉 Codex는 **‘AI와 대화만 하는 도구’가 아니라 ‘작업을 맡겨 놓을 수 있는 도구’**라는 점이 중요합니다.

#### B. “로컬과 클라우드가 끊겨 있다”
OpenAI 릴리스 노트는 Codex의 핵심 변화 중 하나로 **Seamless Local ↔ Cloud Handoff**를 언급합니다.[^codex-release]

이건 실무적으로 큰 차이를 만듭니다.

- 로컬에서 문제 정의
- IDE/CLI에서 함께 수정
- 긴 작업은 클라우드로 위임
- 결과를 다시 가져와 검토

즉, Codex는 **작업 장소를 옮겨도 상태를 이어 가는 흐름**을 해결하려고 나왔습니다.

#### C. “복잡한 작업은 하나의 대화에 다 몰아넣으면 흐려진다”
Codex 문서의 multi-agent 개념 설명은 context pollution, context rot 같은 문제를 직접 언급합니다. 그래서 복잡한 작업을 여러 sub-agent로 나누어 병렬 실행하고, 핵심 결과만 메인 스레드로 가져오게 설계되어 있습니다.[^codex-multi-concepts] [^codex-multi]

즉 Codex는 단순히 “에이전트를 여러 개 띄울 수 있다”를 넘어서, **큰 작업을 병렬로 분해해도 메인 컨텍스트를 덜 오염시키는 운영 모델**을 내놓은 셈입니다.

#### D. “프로젝트 규칙을 매번 다시 말해야 한다”
Codex는 `AGENTS.md`를 중심으로 프로젝트 규칙을 읽습니다. 게다가 글로벌, 프로젝트, 하위 디렉터리 override를 층층이 합칠 수 있게 설계되어 있습니다.[^codex-agents]

즉 Codex는 **프롬프트 반복**을 줄이기 위해, “작업 지시”보다 “작업 환경 자체에 규칙을 심는 방식”을 강하게 밀고 있습니다.

### 3) Codex가 특히 잘 맞는 경우

- 긴 작업을 **백그라운드로 넘기고 싶은 경우**
- 여러 작업을 **병렬로 벌려 놓고** 관리하고 싶은 경우
- 로컬 개발과 클라우드 위임을 **끊김 없이 연결**하고 싶은 경우
- “한 번성 프롬프트”보다 **에이전트 운영 체계**를 만들고 싶은 경우

### 4) Codex의 핵심 구성요소

#### 4-1. `AGENTS.md`
Codex는 일을 시작하기 전에 `AGENTS.md`를 읽습니다.  
공식 가이드에 따르면 Codex는 글로벌 범위(`~/.codex/AGENTS.md`), 프로젝트 루트, 현재 작업 디렉터리까지 내려오면서 instruction 파일을 계층적으로 합칩니다. 더 가까운 위치의 파일이 더 나중에 합쳐져, 사실상 더 강한 override 역할을 합니다.[^codex-agents]

```md
# AGENTS.md

## Working agreements
- Run `pnpm lint` and `pnpm test` before finishing.
- Do not introduce new dependencies without justification.
- Keep API responses backward-compatible unless explicitly requested.

## Architecture notes
- Frontend lives in `apps/web`.
- Backend lives in `apps/api`.
- Shared contracts live in `packages/shared`.

## Delivery expectations
- Summarize changed files and validation steps.
- Mention any unresolved risks explicitly.
```

하위 폴더에 더 구체적인 규칙이 필요하면 `AGENTS.override.md`를 둘 수 있습니다.[^codex-agents]

```md
# services/payments/AGENTS.override.md

## Payments rules
- Use `make test-payments` instead of the default test command.
- Never change money formatting helpers without adding snapshot tests.
- Flag any change that affects reconciliation jobs.
```

#### 4-2. Skills
Codex의 skills는 **반복 가능한 작업 절차를 패키징**하는 기능입니다.  
공식 문서에 따르면 skill은 `SKILL.md`를 엔트리포인트로 갖는 디렉터리이며, 필요하면 스크립트, 레퍼런스, 에셋을 함께 둘 수 있습니다. Codex는 skill description을 먼저 보고, 필요할 때만 전체 `SKILL.md`를 불러오는 progressive disclosure 방식을 씁니다.[^codex-skills]

```md
---
name: release-notes
description: Use this when the user wants a release note draft from commits or merged pull requests.
---

1. Collect commits and merged PRs in the requested range.
2. Group changes into features, fixes, internal changes.
3. Produce a concise customer-facing summary first.
4. Then produce an internal engineering changelog.
5. Explicitly list items that need human verification.
```

저장 위치도 공식적으로 정해져 있습니다.  
레포 기준으로는 `.agents/skills`를 스캔하고, 사용자 수준에서는 `$HOME/.agents/skills`를 읽습니다.[^codex-skills]

#### 4-3. Codex CLI
Codex CLI는 터미널에서 로컬 코드에 직접 접근해 **읽고, 바꾸고, 실행**할 수 있는 OpenAI의 coding agent입니다. 공식 문서 기준 open source이며 Rust로 작성되었습니다.[^codex-cli]

이 말은 곧, Codex가 단순 대화형 도우미가 아니라 **터미널 기반 실행 주체**라는 뜻입니다.

#### 4-4. Codex cloud / web
Codex cloud는 작업을 클라우드로 위임합니다. OpenAI 문서와 Help Center는 Codex가 배경에서 작업하고, 각 task를 repo와 환경이 포함된 isolated sandbox에서 실행한다고 설명합니다.[^codex-cloud] [^codex-plan]

그래서 Codex는 다음과 같은 일에 특히 잘 맞습니다.

- 오래 걸리는 구현
- 큰 리팩터링
- 테스트/검증이 많은 작업
- 내가 자리를 비워도 진행해 둘 수 있는 작업

#### 4-5. Multi-agent
Codex는 experimental multi-agent 기능을 통해 여러 sub-agent를 병렬로 띄울 수 있습니다. 공식 설명은 이를 복잡한 코드베이스 탐색, 다단계 기능 구현, 리뷰 포인트 병렬 점검 등에 유용하다고 말합니다.[^codex-multi]

이 기능의 핵심 가치는 단순 병렬성만이 아닙니다. OpenAI는 따로 concept 문서에서 **context pollution/context rot를 줄이기 위한 설계**로 multi-agent를 설명합니다.[^codex-multi-concepts]

### 5) Codex를 잘 쓰는 운영 방식

#### 5-1. 먼저 `AGENTS.md`를 작게 시작한다
처음부터 거대한 규칙집을 만들 필요는 없습니다.  
오히려 다음만 먼저 적는 것이 좋습니다.

- 빌드/테스트 명령
- 폴더 구조
- 금지 사항
- 결과 보고 형식

#### 5-2. 반복 교정이 생기면 skill로 승격한다
OpenAI best practices는 **같은 프롬프트를 반복하거나 같은 워크플로를 계속 고친다면 skill로 만들라**고 권합니다.[^codex-best]

즉 기준은 단순합니다.

- 한 번만 쓸 일 → 그냥 프롬프트
- 자주 반복되는 일 → skill
- 항상 지켜야 할 일 → `AGENTS.md`

#### 5-3. 긴 일은 클라우드로, 탐색은 병렬로
Codex의 강점은 “같이 코딩하기”보다도 **일을 나눠 맡기기**에서 크게 드러납니다.

- 탐색/분석 → multi-agent
- 구현/검증 → cloud task
- 최종 수정/승인 → 로컬 또는 IDE

이 흐름이 Codex다운 사용법입니다.

### 6) Codex 도입 한 줄 요약

> **Codex는 “AI 코딩 도구”라기보다, 로컬·IDE·앱·클라우드를 오가며 일하는 작업 시스템**에 가깝습니다.  
> 특히 **긴 작업 위임**, **병렬 탐색**, **AGENTS.md 기반 운영**이 강점입니다.

---

## Claude Code 핸디북

### 1) Claude Code란?

Claude Code 공식 문서는 이를 **agentic coding tool**로 설명합니다. 코드를 읽고, 파일을 수정하고, 명령을 실행하고, 개발 도구와 통합되며, terminal/IDE/desktop/browser 등 여러 표면에서 사용할 수 있습니다.[^claude-overview] [^claude-how]

즉 Claude Code는 “채팅창에서 코드 물어보는 제품”이 아니라, **코드베이스와 터미널을 직접 다루는 실행형 환경**입니다.

### 2) 어떤 문제를 해결하려고 나왔나?

#### A. “코드베이스를 이해하고 실행까지 이어지는 AI가 필요하다”
Claude Code는 gather context → take action → verify results의 agentic loop를 전제로 동작합니다. 단순 답변이 아니라 **이해하고, 바꾸고, 실행하고, 검증하는 루프**를 도구 차원에서 밀고 있습니다.[^claude-how]

즉 Claude Code는 “질문 응답”보다 **자율 실행형 개발 흐름**을 해결하려고 나왔습니다.

#### B. “프로젝트 기억이 매 세션 초기화된다”
Claude Code는 `CLAUDE.md`와 auto memory를 통해 세션 간 지식을 이어 가는 구조를 제공합니다. `CLAUDE.md`는 사람이 쓰는 지속 규칙이고, auto memory는 Claude가 교정과 선호를 바탕으로 쌓는 메모입니다.[^claude-memory]

이건 실무적으로 매우 중요합니다.  
“왜 이 프로젝트에서는 이 명령을 쓰는지”, “어떤 규칙을 절대 깨면 안 되는지”, “무엇이 자주 틀리는지”를 계속 다시 설명하지 않게 해 줍니다.

#### C. “규칙과 자동화를 더 세밀하게 분리하고 싶다”
Claude Code는 `CLAUDE.md`, `.claude/rules/`, skills, hooks, settings, subagents를 각각 다른 역할로 분리합니다.[^claude-memory] [^claude-settings] [^claude-skills] [^claude-subagents] [^claude-hooks]

이건 곧 다음 문제를 해결합니다.

- 항상 필요한 규칙은 메모리 파일로
- 특정 파일에만 필요한 규칙은 rules로
- 특정 작업 절차는 skill로
- 반드시 실행돼야 하는 자동화는 hook으로
- 병렬 탐색/계획/실행은 subagent로

즉 Claude Code는 **규칙, 습관, 자동화, 역할 분담을 분리해서 운영할 수 있는 체계**를 주려는 도구입니다.

#### D. “터미널 중심 개발이 강한 팀에 맞는 에이전트가 필요하다”
Claude Code는 여전히 terminal/CLI 감각이 강합니다. IDE, Desktop, Web이 붙었지만 핵심 철학은 **터미널에서 할 수 있는 일은 Claude도 하게 한다**는 쪽에 가깝습니다.[^claude-how] [^claude-ide] [^claude-desktop] [^claude-web]

### 3) Claude Code가 특히 잘 맞는 경우

- 터미널 기반 작업이 많고 빌드/스크립트/도구 체인이 다양할 때
- 프로젝트 규칙을 **메모리와 규칙 파일**로 체계화하고 싶을 때
- hook, subagent, skill 같은 **확장성 높은 자동화**가 필요할 때
- CLI와 IDE 모두에서 같은 도구 철학을 유지하고 싶을 때

### 4) Claude Code의 핵심 구성요소

#### 4-1. `CLAUDE.md`
`CLAUDE.md`는 Claude가 매 세션 시작 시 읽는 **지속 규칙 파일**입니다.  
프로젝트 루트(`./CLAUDE.md` 또는 `./.claude/CLAUDE.md`), 사용자 홈(`~/.claude/CLAUDE.md`), 조직 관리 위치 등 여러 범위가 있으며, 더 구체적인 위치가 더 강한 우선순위를 가집니다.[^claude-memory]

```md
# CLAUDE.md

## Project overview
- This repository is a Django + React application.
- Backend code lives in `server/`.
- Frontend code lives in `web/`.

## Working rules
- Run `pytest` for backend changes.
- Run `pnpm test` for frontend changes.
- Prefer incremental edits over broad rewrites.
- Do not change API contracts without updating typed clients and docs.

## Delivery rules
- Summarize changed files.
- State what was validated.
- Flag any assumption that still needs human confirmation.
```

공식 문서는 `CLAUDE.md`를 **200줄 이하 목표**로 유지하라고 권합니다. 너무 커지면 컨텍스트를 많이 먹고, 따르기 어려워지기 때문입니다.[^claude-memory]

#### 4-2. `.claude/rules/*.md`
대형 프로젝트에서는 규칙을 모듈화하는 편이 낫습니다.  
Claude Code는 `.claude/rules/` 디렉터리를 지원하며, rules는 파일 경로나 서브디렉터리에 따라 조건부로 적용될 수 있습니다.[^claude-memory]

```md
---
paths:
  - "src/api/**/*.ts"
---

# API Development Rules

- All API endpoints must include input validation.
- Use the standard error response format.
- Include OpenAPI documentation comments.
```

이 구조의 장점은 분명합니다.

- 모든 규칙을 한 파일에 몰아넣지 않아도 된다.
- 필요한 파일을 다룰 때만 relevant rule이 로드된다.
- 모노레포에서도 팀별 규칙을 비교적 깔끔하게 분리할 수 있다.

#### 4-3. Skills
Claude Code의 skills는 `SKILL.md`를 엔트리포인트로 삼는 확장 방식입니다.  
Claude는 skill을 관련 상황에서 자동으로 쓰거나, 사용자가 `/skill-name`으로 직접 호출할 수 있습니다.[^claude-skills]

```md
# .claude/skills/release-notes/SKILL.md

---
description: Draft release notes from recent commits, merged PRs, or a version range.
---

1. Gather commits and PRs for the requested range.
2. Separate user-visible changes from internal changes.
3. Produce:
   - customer-facing release notes
   - internal engineering changelog
4. Mark uncertain items clearly.
```

공식 문서 기준 skills는 개인, 프로젝트, 플러그인, 관리 범위로 나눌 수 있고, 프로젝트 기준 위치는 `.claude/skills/<skill-name>/SKILL.md`입니다.[^claude-skills]

#### 4-4. Subagents
Claude Code는 Explore, Plan, General-purpose 같은 built-in subagent를 포함하고, custom subagent도 만들 수 있습니다.[^claude-subagents]

이건 실무적으로 매우 좋습니다.

- Explore: 빠른 코드베이스 탐색
- Plan: 실행 전 계획 정리
- General-purpose: 복합 작업
- Custom: 보안 리뷰어, DB 마이그레이션 전담 등

즉 Claude Code는 “하나의 똑똑한 모델”이 아니라 **역할 분리된 작업 체계**로 커질 수 있습니다.

#### 4-5. Hooks
Hooks는 Claude Code lifecycle의 특정 지점에서 shell command, HTTP endpoint, LLM prompt 등을 자동 실행하는 기능입니다. Anthropic 문서는 이를 “certain actions always happen”하게 만드는 deterministic control로 설명합니다.[^claude-hooks]

쉽게 말해:

- 파일 수정 후 formatter 실행
- 위험 명령 차단
- 세션 시작 시 공통 컨텍스트 주입
- 작업 완료 시 알림 전송

이런 일을 LLM의 기분에 맡기지 않고 **정해진 규칙으로 묶는 기능**입니다.

#### 4-6. Desktop / Web / Code Review
Claude Code는 터미널에만 머무르지 않고, Desktop과 Web에서도 병렬 세션, 시각적 diff review, PR 모니터링, 환경 설정, 작업 위임 등을 제공합니다.[^claude-desktop] [^claude-web]

또한 Claude Code Code Review는 GitHub PR에 대해 multi-agent analysis 기반 리뷰를 제공하며, `CLAUDE.md`나 `REVIEW.md`로 리뷰 규칙을 조정할 수 있습니다. 다만 공식 문서 기준 이 기능은 research preview입니다.[^claude-review]

### 5) Claude Code를 잘 쓰는 운영 방식

#### 5-1. `CLAUDE.md`는 짧고 단단하게
이 파일은 “모든 걸 적는 문서”가 아닙니다.  
아래만 남기면 충분합니다.

- 빌드/테스트 명령
- 중요한 구조
- 핵심 규칙
- 전달 형식

세부 규칙은 `.claude/rules/`로 넘기는 편이 낫습니다.

#### 5-2. 항상 필요한 것과 가끔 필요한 것을 분리한다
Claude Code를 오래 쓰면 가장 중요한 습관은 이겁니다.

- 항상 필요 → `CLAUDE.md`
- 특정 경로 전용 → `.claude/rules/`
- 특정 작업 절차 → skills
- 반드시 실행해야 하는 자동화 → hooks

이 분리가 잘되면 Claude Code는 매우 강력해지고, 안 되면 금방 지저분해집니다.

#### 5-3. CLI 감각을 버리지 않는다
Claude Code는 채팅 제품처럼 보여도, 본질은 **도구를 직접 다루는 에이전트**입니다.  
그래서 프롬프트를 잘 쓰는 것보다도:

- 실행 가능한 명령을 정리해 두는 것
- 실패 시 어떤 검증을 해야 하는지 적어 두는 것
- 규칙 파일을 정돈해 두는 것

이 더 중요해지는 경우가 많습니다.

### 6) Claude Code 도입 한 줄 요약

> **Claude Code는 “질문형 코딩 도우미”보다 “코드베이스에서 직접 일하는 자율형 엔지니어 환경”에 가깝습니다.**  
> 특히 **CLAUDE.md + rules + skills + hooks + subagents** 조합이 핵심입니다.

---

## 어떤 도구를 고르면 좋은가

### GitHub Copilot이 좋은 경우

다음에 가깝다면 Copilot이 가장 자연스럽습니다.

- 이미 GitHub가 개발 협업의 중심이다
- IDE 안에서 바로 붙는 생산성이 중요하다
- 팀원 대부분이 VS Code/Visual Studio/JetBrains를 쓴다
- PR, 리뷰, 이슈, 요약까지 GitHub 안에서 이어지고 싶다

한마디로:

> **“가장 낮은 마찰로 AI를 개발 흐름에 넣고 싶다”면 Copilot**

### OpenAI Codex가 좋은 경우

다음에 가깝다면 Codex가 강합니다.

- 긴 작업을 **맡겨 놓고** 결과를 나중에 검토하고 싶다
- 로컬과 클라우드를 오가며 상태를 유지하고 싶다
- 병렬 탐색, 병렬 작업, 멀티에이전트 흐름이 중요하다
- 에이전트를 “도구”가 아니라 “작업 시스템”처럼 다루고 싶다

한마디로:

> **“작업 위임과 병렬 실행”이 핵심이면 Codex**

### Claude Code가 좋은 경우

다음에 가깝다면 Claude Code가 잘 맞습니다.

- 터미널 중심 개발이 강하다
- 프로젝트 메모리와 규칙을 정교하게 설계하고 싶다
- hooks, subagents, skills처럼 운영 구조를 많이 커스터마이즈하고 싶다
- 탐색 → 실행 → 검증 루프를 CLI 감각으로 깊게 쓰고 싶다

한마디로:

> **“자율성 높은 코딩 환경을 직접 길들이고 싶다”면 Claude Code**

---

## 세 도구를 함께 쓰는 운영 패턴

실제로는 셋 중 하나만 고집하기보다, 서로 다른 레이어에서 같이 쓰는 경우도 많습니다.

### 패턴 1. Copilot + Codex
- **Copilot**: IDE 안의 빠른 제안, PR 보조, GitHub 흐름
- **Codex**: 긴 작업 위임, 병렬 탐색, 클라우드 task

이 조합은 “평소는 Copilot, 오래 걸리는 일은 Codex” 구조로 잘 맞습니다.

### 패턴 2. Copilot + Claude Code
- **Copilot**: IDE 친화적인 채팅/수정
- **Claude Code**: 터미널 기반 깊은 작업, hooks, subagents, skill 시스템

이 조합은 “일상 작업은 Copilot, 복잡한 탐색/자동화는 Claude Code”라는 분업이 가능합니다.

### 패턴 3. Codex + Claude Code
- **Codex**: 로컬 ↔ 클라우드 위임, 병렬 task
- **Claude Code**: 프로젝트 메모리, 규칙, 훅 중심의 자율 CLI 작업

이 조합은 도입 난이도는 높지만, “에이전트 운영 체계”를 강하게 만들고 싶은 팀에 잘 맞습니다.

### 통합 파일 전략

VS Code 공식 문서는 Copilot instruction source로 `.github/copilot-instructions.md`뿐 아니라 `AGENTS.md`, `CLAUDE.md`도 인식할 수 있다고 설명합니다.[^vscode-instructions]

그래서 여러 도구를 섞어 쓰는 팀이라면, 아래 구조가 현실적입니다.

```text
repo-root/
├─ .github/
│  ├─ copilot-instructions.md
│  ├─ instructions/
│  │  ├─ frontend.instructions.md
│  │  └─ backend.instructions.md
│  ├─ prompts/
│  │  ├─ generate-tests.prompt.md
│  │  └─ review-api.prompt.md
│  └─ agents/
│     └─ readme-creator.md
├─ AGENTS.md
├─ .agents/
│  └─ skills/
│     └─ release-notes/
│        └─ SKILL.md
├─ CLAUDE.md
└─ .claude/
   ├─ rules/
   │  └─ api.md
   └─ skills/
      └─ release-notes/
         └─ SKILL.md
```

이 구조의 의미는 간단합니다.

- **Copilot용 문맥**은 `.github/*`
- **Codex용 문맥**은 `AGENTS.md`와 `.agents/skills`
- **Claude Code용 문맥**은 `CLAUDE.md`, `.claude/rules`, `.claude/skills`

도구마다 문법과 탐색 규칙은 다르지만, 팀이 전달하려는 지식 자체는 상당 부분 겹칩니다.  
그래서 **한 번 잘 정리한 팀 규칙을 도구별 표현으로 분배하는 방식**이 가장 안정적입니다.

---

## 실전 도입 체크리스트

### 1주 차: 최소 운영 파일만 만든다
- Copilot: `.github/copilot-instructions.md`
- Codex: `AGENTS.md`
- Claude Code: `CLAUDE.md`

여기엔 아래만 적습니다.

- 빌드/테스트 명령
- 폴더 구조
- 금지 사항
- 산출물 보고 방식

### 2주 차: 반복되는 실패를 기록한다
도구가 반복해서 틀리는 패턴을 적습니다.

- 테스트 위치를 자꾸 틀림
- API 규약을 자꾸 깨뜨림
- generated file을 건드림
- 문서 업데이트를 빼먹음

이때는 프롬프트를 길게 쓰지 말고, **규칙 파일**로 옮깁니다.

### 3주 차: 반복 작업을 skill/prompt로 고정한다
- Copilot → `.prompt.md`
- Codex → `.agents/skills/**/SKILL.md`
- Claude Code → `.claude/skills/**/SKILL.md`

기준은 간단합니다.  
**두 번 이상 반복되는 작업은 재사용 자산으로 만든다.**

### 4주 차: 역할을 분리한다
- 탐색
- 구현
- 검증
- 리뷰
- 문서화

각 역할이 분리되기 시작하면, 에이전트 사용 품질이 급격히 좋아집니다.  
Copilot custom agents, Codex multi-agent, Claude subagents는 모두 이 방향에 맞는 기능입니다.[^gh-custom-agents] [^codex-multi] [^claude-subagents]

---

## 마무리

세 도구를 단순 비교하면 이런 인상이 남습니다.

- **GitHub Copilot**  
  가장 빠르게 붙고, 가장 넓게 퍼져 있고, GitHub 협업 흐름과 잘 붙는 도구

- **OpenAI Codex**  
  로컬과 클라우드, 단일 에이전트와 병렬 에이전트를 연결하며 “작업 위임”을 강하게 밀어 주는 도구

- **Claude Code**  
  메모리, 규칙, 훅, 스킬, 서브에이전트로 자율형 개발 환경을 깊게 운영하게 해 주는 도구

정리하면 이렇게 말할 수 있습니다.

> **Copilot은 “가장 빨리 손에 익는 AI 동료”,  
> Codex는 “작업을 맡겨 굴리는 AI 작업실”,  
> Claude Code는 “길들일수록 강해지는 자율형 엔지니어 환경”** 입니다.

셋 중 무엇이 최고인지는 절대적이지 않습니다.  
당신 팀의 중심이 **IDE인지, GitHub인지, 터미널인지, 병렬 위임인지**에 따라 답이 달라집니다.

하지만 어떤 도구를 고르든, 제일 중요한 원칙은 같습니다.

1. **도구에게 문맥을 파일로 준다.**
2. **반복되는 교정은 규칙이나 skill로 승격한다.**
3. **한 번성 프롬프트보다 운영 구조를 만든다.**

그렇게 해야 AI가 “신기한 데모”가 아니라 **팀의 실제 생산성 시스템**이 됩니다.

---

## 공식 문서 출처

### GitHub Copilot
[^gh-what]: GitHub Docs, **What is GitHub Copilot?**  
<https://docs.github.com/en/copilot/get-started/what-is-github-copilot>

[^gh-features]: GitHub Docs, **GitHub Copilot features**  
<https://docs.github.com/en/copilot/get-started/features>

[^gh-coding-agent]: GitHub Docs, **About GitHub Copilot coding agent**  
<https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-coding-agent>

[^gh-instructions]: GitHub Docs, **Adding repository custom instructions for GitHub Copilot**  
<https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions>

[^gh-prompt-files]: GitHub Docs, **Your first prompt file**  
<https://docs.github.com/en/copilot/tutorials/customization-library/prompt-files/your-first-prompt-file>

[^gh-custom-agents]: GitHub Docs, **About custom agents**  
<https://docs.github.com/en/copilot/concepts/agents/coding-agent/about-custom-agents>

[^gh-cli]: GitHub Docs, **About GitHub Copilot CLI**  
<https://docs.github.com/en/copilot/concepts/agents/copilot-cli/about-copilot-cli>

[^gh-cli-use]: GitHub Docs, **Using GitHub Copilot CLI**  
<https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli-agents/overview>

[^gh-vscode-agents]: VS Code Docs, **Using agents in Visual Studio Code**  
<https://code.visualstudio.com/docs/copilot/agents/overview>

[^vscode-instructions]: VS Code Docs, **Use custom instructions in VS Code**  
<https://code.visualstudio.com/docs/copilot/customization/custom-instructions>

[^vscode-prompt-files]: VS Code Docs, **Use prompt files in VS Code**  
<https://code.visualstudio.com/docs/copilot/customization/prompt-files>

[^vscode-create]: VS Code Release Notes, **February 2026 (1.110)**  
<https://code.visualstudio.com/updates/v1_110>

### OpenAI Codex
[^codex-overview]: OpenAI Developers, **Codex**  
<https://developers.openai.com/codex/>

[^codex-plan]: OpenAI Help Center, **Using Codex with your ChatGPT plan**  
<https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan>

[^codex-cli]: OpenAI Developers, **Codex CLI**  
<https://developers.openai.com/codex/cli/>

[^codex-cloud]: OpenAI Developers, **Codex web**  
<https://developers.openai.com/codex/cloud/>

[^codex-agents]: OpenAI Developers, **Custom instructions with AGENTS.md**  
<https://developers.openai.com/codex/guides/agents-md/>

[^codex-skills]: OpenAI Developers, **Agent Skills**  
<https://developers.openai.com/codex/skills/>

[^codex-best]: OpenAI Developers, **Best practices**  
<https://developers.openai.com/codex/learn/best-practices/>

[^codex-multi]: OpenAI Developers, **Multi-agents**  
<https://developers.openai.com/codex/multi-agent/>

[^codex-multi-concepts]: OpenAI Developers, **Multi-agents concepts**  
<https://developers.openai.com/codex/concepts/multi-agents/>

[^codex-release]: OpenAI Help Center, **ChatGPT — Release Notes**  
<https://help.openai.com/en/articles/6825453-chatgpt-release-notes>

### Claude Code
[^claude-overview]: Claude Code Docs, **Claude Code overview**  
<https://code.claude.com/docs/en/overview>

[^claude-how]: Claude Code Docs, **How Claude Code works**  
<https://code.claude.com/docs/en/how-claude-code-works>

[^claude-memory]: Claude Code Docs, **How Claude remembers your project**  
<https://code.claude.com/docs/en/memory>

[^claude-settings]: Claude Code Docs, **Claude Code settings**  
<https://code.claude.com/docs/en/settings>

[^claude-skills]: Claude Code Docs, **Extend Claude with skills**  
<https://code.claude.com/docs/en/skills>

[^claude-subagents]: Claude Code Docs, **Create custom subagents**  
<https://code.claude.com/docs/en/sub-agents>

[^claude-hooks]: Claude Code Docs, **Automate workflows with hooks**  
<https://code.claude.com/docs/en/hooks-guide>

[^claude-ide]: Claude Code Docs, **Use Claude Code in VS Code**  
<https://code.claude.com/docs/en/ide-integrations>

[^claude-desktop]: Claude Code Docs, **Use Claude Code Desktop**  
<https://code.claude.com/docs/en/desktop>

[^claude-web]: Claude Code Docs, **Claude Code on the web**  
<https://code.claude.com/docs/en/claude-code-on-the-web>

[^claude-review]: Claude Code Docs, **Code Review**  
<https://code.claude.com/docs/en/code-review>

[^claude-best]: Claude Code Docs, **Best Practices for Claude Code**  
<https://code.claude.com/docs/en/best-practices>
