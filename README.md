# DGPT-Orchestration

대구대학교 D-GPT의 Claude를 T3 Code에서 작업자로 사용하기 위한 오케스트레이션 프리셋 사본입니다. Windows에서 먼저 DGPT CLI로 Claude의 응답을 확인한 뒤, T3 Code의 메인 에이전트에게 같은 호출을 맡겨 봅니다. 원본 프리셋은 [Oh-My-Orchestration](https://github.com/Leehyunbin0131/Oh-My-Orchestration)입니다.

**현재 확인한 범위**는 DGPT CLI 1.8.0에서 `dgpt/claude-sonnet-5-5`가 질문에 답하는 단계까지입니다. 이 사본의 기본 설계·구현 담당은 아직 원본의 `claudeAgent`입니다. 아래 5단계는 T3에서 DGPT를 명령으로 한 번 호출하는 실습이며, `delegate_task`로 DGPT에 자동 위임하는 기능은 아직 연결 전입니다.

## Windows에서 따라 하기

### 1. 사본을 작업 폴더로 열기

Git이 설치된 PC에서 PowerShell을 열고 다음 명령을 실행합니다. 이미 이 저장소를 내려받았다면 해당 폴더로 이동해 마지막 명령만 실행합니다.

```powershell
git clone https://github.com/seung-gwan/DGPT-Orchestration.git
cd DGPT-Orchestration
git remote get-url origin
```

주소가 `https://github.com/seung-gwan/DGPT-Orchestration.git`인지 확인합니다. 이번 실습에는 전역 설치가 필요하지 않습니다. 이 폴더에서 진행하면 기존 오케스트레이션 프리셋을 계속 사용할 수 있습니다.

### 2. DGPT CLI 설치 확인

```powershell
dgpt --version
```

버전 번호가 나오면 3단계로 넘어갑니다. 명령을 찾을 수 없다면 아래 Windows 설치 명령을 실행한 뒤 **새 PowerShell**에서 버전을 다시 확인합니다. 설치 스크립트는 릴리스 파일의 SHA-256을 검증합니다. [DGPT CLI 설치 가이드](https://github.com/Leehyunbin0131/dgpt-cli#시작하기)

```powershell
irm https://raw.githubusercontent.com/Leehyunbin0131/dgpt-cli/main/install.ps1 | iex
```

### 3. 대구대학교 D-GPT 키 등록

대구대학교 홈페이지 상단 **D-GPT**에서 학번 또는 사번으로 로그인하고, 포털의 **API키관리**에서 개인 키를 발급받습니다. 이미 발급받은 키가 있으면 그대로 사용합니다. [대구대학교 이용 안내](https://aisw.daegu.ac.kr/article/notice25/detail/227835?pageIndex=1) · [DGPT CLI 인증 가이드](https://github.com/Leehyunbin0131/dgpt-cli/blob/main/docs/dgpt-guide.ko.md#인증-설정)

```powershell
dgpt auth login dgpt
```

키는 실행 후 나타나는 입력란에만 붙여넣고 Enter를 누릅니다. 키가 이미 이 PC에 등록돼 있다면 바로 4단계로 넘어갑니다.

### 4. Claude가 실제로 답하는지 확인

```powershell
dgpt -p --model dgpt/claude-sonnet-5-5 --no-session --no-tools --no-mcp --no-skills --no-context-files --no-extensions "Reply with the number only. What is 37 plus 48?"
$LASTEXITCODE
```

이 PC에서 확인한 출력은 첫 줄 `85`, 다음 줄 `0`이었습니다. 첫 줄은 Claude의 답이고, 둘째 줄은 CLI가 정상 종료됐다는 뜻입니다. 다른 옵션 없이 모델 목록만 조회하려면 `dgpt --list-models`를 사용합니다. 모델 사용 권한은 실제 호출로 확인합니다. [DGPT 모델 및 인증 오류 안내](https://github.com/Leehyunbin0131/dgpt-cli/blob/main/docs/dgpt-guide.ko.md)

| 증상 | 다음 확인 |
| --- | --- |
| `No API key found for dgpt` | 3단계를 다시 실행하고 키 입력란에 값을 붙여넣었는지 확인합니다. |
| `401 authentication_error` | 포털에서 키의 유효 상태를 확인하고 유효한 키를 다시 등록합니다. |
| `403 model_not_allowed` 또는 `permission_denied` | 포털에서 해당 키의 모델 권한을 확인하고, 허용된 Claude 모델 ID로 다시 실행합니다. |

### 5. T3 Code에서 같은 호출을 맡기기

T3 Code 데스크톱 앱을 실행합니다. 1단계의 저장소 폴더에서 아래 명령을 실행하면 해당 폴더가 앱에 열립니다. 이 명령은 T3 Code CLI `v0.1.13`의 `t3 app --help`에서 확인했습니다. [T3 Code](https://github.com/pingdotgg/t3code)

```powershell
t3 app .
```

로컬 터미널을 실행할 수 있는 메인 에이전트의 새 채팅에 다음 요청을 입력합니다.

> README 4단계의 `dgpt -p` 명령을 이 프로젝트의 로컬 터미널에서 한 번 실행해 줘. 실행한 모델 ID, 실제 표준 출력, 종료 코드를 알려줘.

채팅의 터미널 실행 기록에서 모델 ID가 `dgpt/claude-sonnet-5-5`인지 확인합니다. 그 호출의 출력이 `85`이고 종료 코드가 `0`이면 T3 에이전트가 로컬 DGPT CLI를 통해 Claude 응답을 받은 것입니다. T3에서만 `dgpt`를 찾을 수 없으면 설치 후 앱을 완전히 닫았다가 다시 열어 새 PATH를 적용합니다.

## 다음 개발 단계와 원본 프리셋

자동 위임을 연결할 때는 먼저 T3에서 DGPT Claude를 호출할 수 있는 provider 인스턴스를 확인해야 합니다. 그런 다음 이 사본의 [역할 설정](./skills/my-orchestration/SKILL.md)에 해당 인스턴스와 모델 ID를 지정하고, [작업 지시서 양식](./templates/BRIEF.md)으로 읽기 전용 작업 하나를 위임해 결과를 확인합니다. 아래 역할표와 그림은 출발점이 된 원본 프리셋 구성을 설명합니다.

## Architecture

### 4-Tier Auto-Routing

![4-Tier Auto-Routing](./assets/auto-routing.png)

### Hub-and-Spoke Dynamic Routing (Option A)

![Hub-and-Spoke Dynamic Routing](./assets/dynamic-routing.png)

---

## Model Roster

| Role | Provider | Model | Options | Scope |
| :--- | :--- | :--- | :--- | :--- |
| **Director / PM & Docs** | Main thread (`antigravity`) | `Gemini 4 Neon` | `{"thought_level": "high"}` | Routing, 7-field briefs, verification, fix-cycle cap, reporting, and direct docs/copywriting (`docs/`, `README.md`, `CHANGELOG.md`, UI/i18n) |
| **Architect / Scout** | `claudeAgent` | `claude-opus-5-5` | `{"effort": "xhigh"}` | Read-only scouting, architecture blueprints, mid-flight design pivots |
| **Code Worker / Builder** | `claudeAgent` | `claude-opus-5-5` | `{"effort": "medium"}` | Tier 2 edits, Tier 3 parallel/worktree slices, failing-test-first fixes |
| **Visual / Asset Designer** | Native / `codex` | `image-generator` / `gpt-6.2-sol` | `--` / `{"reasoningEffort": "medium"}` | Raster art/icons/banners (`image-generator`); charts/SVG/GIF scripts (`gpt-6.2-sol`) |
| **Playtester / Senior Reviewer** | `codex` | `gpt-6.2-astra` | `{"reasoningEffort": "xhigh"}` | Read-only independent cross-provider playtesting & test-quality audit |

> **Why cross-family review?** Same-family reviewers share the builder's blind spots. Keeping design & implementation on **Claude (`Opus 5.5`)** while delegating independent, evidence-based review to **Codex (`GPT 6.2 Astra xhigh`)** — supervised neutrally by **Gemini (`Gemini 4 Neon`)** — prevents rubber-stamping and catches silent regressions without inflating speculative nitpicks.

---

## Key Engineering Disciplines

- **Mandatory 7-Field Handoff `BRIEF`**: Every child delegate starts with zero parent history. All briefs specify `BRIEF FOR`, `ROLE`, `GOAL`, `CONTEXT`, `DONE WHEN` (an executable exit-0 command or objective checklist — never an opinion), `DO NOT`, and `RETURN`. See [`templates/BRIEF.md`](./templates/BRIEF.md).
- **Direct PM Docs (Clean Separation of Concerns)**: The Director/PM (`Gemini 4 Neon`) owns user-facing documentation directly without spawning a separate copywriter model. Documentation rules live cleanly in the optional [`skills/write-docs/SKILL.md`](./skills/write-docs/SKILL.md) skill rather than being coupled into `my-orchestration`.
- **Failing Test First**: When fixing testable bugs or `[Critical]`/`[Major]` review findings, builders write a failing regression test reproducing the issue *before* writing the fix.
- **Evidence-Based Playtester Checklist**: `GPT 6.2 Astra` audits both **code and test quality** against empty/null inputs, huge boundaries, concurrency/race conditions, slow/failing I/O, Unicode/non-ASCII strings, auth/permission edge cases, and blueprint drift — reporting only reproducible defects or concrete test gaps (or `No issues found` when clean).
- **Hard Circuit Breakers**:
  - **Max 3 Error-Fix Cycles** (`1/3 Targeted Fix` -> `2/3 Root-Cause Pivot` -> `3/3 Final Controlled Attempt` -> **Hard Stop & Human Escalation**).
  - **Sensitive-File Lock**: `.env*`, DB `migrations`, and CI/deploy configs cannot be edited without explicit human approval.
  - **Autonomous Handoff Cap**: Max 4 unattended agent-to-agent handoffs without checking in with the user.
- **Worktree & Resource Hygiene**: At most 1 writer on the main checkout for overlapping paths; use `isolation: "worktree"` for large independent parallel features and keep concurrent builders lean (<= 2–3) to avoid MCP/RAM bloat.
- **Language Separation**: All internal briefs, blueprints, reports, and reviews stay strictly in concise English for token efficiency and technical precision; user-facing replies and docs default to natural Korean (easily customizable in `SKILL.md`).

---

## Optional Companion Skill: `write-docs`

[`skills/write-docs/SKILL.md`](./skills/write-docs/SKILL.md) is bundled as an **opt-in** skill decoupled from `my-orchestration`. It defines a safe documentation workflow (`Draft or Revise -> [Optional Polish] -> Format`) for standalone or orchestrated docs tasks:

1. **Formal Korean Register, Precision & Revision Preservation**: Enforces formal vocabulary and endings (forbidding colloquialisms, anthropomorphism, and classroom metaphors in place of domain terms), introduces beginner concepts in `term -> 1-sentence definition -> real numeric/code example` order, caps bolding to key terms/values, and preserves existing headings/tone during revisions (flagging growth `>= 1.5x` pre-edit length).
2. **Strict Opt-In Korean Polishing (`humanize-korean`)**: Never runs without an explicit user request (agents may suggest scanning if translationese is observed); when requested, pairs with [`epoko77-ai/im-not-ai`](https://github.com/epoko77-ai/im-not-ai) using `--genre report`, conservative intensity, and locked identifiers/numbers/headings.
3. **Final Markdown Formatting (`make-md`, Always Last for Markdown)**: Applies an installed `make-md` skill (CommonMark 0.31.2) *after* the last prose edit on Markdown deliverables only (preserving native formats for JSON/i18n/presentations), with a built-in CommonMark fallback.

---

## Repository Layout

```text
DGPT-Orchestration/
├── README.md
├── LICENSE
├── install.sh                          # Installs core skill (--with-docs / --all for write-docs)
├── assets/
│   ├── auto-routing.png
│   └── dynamic-routing.png
├── docs/
│   └── ai-agent-orchestration-guide-ko.md  # Deep-dive Korean blog guide (overview, tools, architecture)
├── examples/
│   └── claude-code-subagents/          # Starter read-only subagent definitions for Claude Code
│       ├── scout-readonly.md
│       └── reviewer-readonly.md
├── skills/
│   ├── my-orchestration/
│   │   └── SKILL.md                    # Compact 71-line zero-dependency orchestration skill
│   └── write-docs/
│       └── SKILL.md                    # Optional decoupled documentation workflow skill
└── templates/
    └── BRIEF.md                        # Reusable 7-field handoff brief templates by role
```

---

## Customization

- **Swap models/providers**: Edit Section 1 (`Roster`) in [`skills/my-orchestration/SKILL.md`](./skills/my-orchestration/SKILL.md) (for example, switching Architect to `claude-fable-5-2` when available).
- **Customize documentation style**: Edit [`skills/write-docs/SKILL.md`](./skills/write-docs/SKILL.md) independently without touching orchestration rules.
- **Change user-facing language**: Edit Section 6 (`Operations, Language & Overrides`) in `SKILL.md` if you prefer English or another language for user replies and documentation.
- **Per-thread overrides**: Simply tell the Director in chat (e.g., *"use Tier 3 for this"* or *"use `xhigh` for the builder"*); per-thread overrides work without modifying `SKILL.md`.

## License

[MIT](./LICENSE)
