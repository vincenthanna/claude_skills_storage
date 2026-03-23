# Claude AI 에코시스템 레퍼런스

Anthropic 공개 GitHub 저장소 43개 + PLUSINSIGHT 커스텀 에이전트 22개 + 스킬 8개를 10개 카테고리로 분류·정리한 레퍼런스 저장소.
코드가 아닌 **마크다운 문서 모음**이며, 각 `.md` 파일이 하나의 GitHub 저장소, Claude Code 에이전트, 또는 스킬을 설명한다.

## 구조

```
├── README.md                 # 전체 목차 (한국어)
├── 01_SDK/                   # 언어별 공식 SDK (8개)
├── 02_Product/               # 핵심 제품 - Claude Code, Agent SDK (3개)
├── 03_Tutorial/              # 학습 자료 - 쿡북, 퀵스타트, 코스 (8개)
├── 04_Research/              # 연구 & 평가 - 논문 코드, 데이터셋 (8개)
├── 05_Integration/           # 통합 - MCP, GitHub Action, DevContainer (6개)
├── 06_Extension/             # 플러그인 & 스킬 플랫폼 (4개)
├── 07_Agent/                 # 전문가 서브에이전트 - 22개를 7그룹으로 (22개)
├── 08_Workflow/              # 개발 워크플로우 스킬 & 템플릿 - commit, PR, release 등 (9개)
├── 09_Vertical/              # 산업별 솔루션 - 헬스케어, 생명과학 (2개)
└── 10_Safety/                # 안전 & 보안 - 헌법, 모니터링 (4개)
```

## 문서 형식 규칙

- 각 카테고리 디렉토리에 `README.md` (카테고리 요약 + 항목 목록)
- Anthropic 저장소 파일은 YAML frontmatter + 설명 + 설치/사용 예시
- Agent 파일은 YAML frontmatter (name, source, type, agents) + 그룹 개요 + 개별 에이전트 역량
- Workflow 스킬 파일은 YAML frontmatter (name, source, type) + 개요 + 워크플로우 + 의존성
- 루트 README는 한국어, 개별 저장소 설명은 영어 기반, 워크플로우 스킬은 한국어 기반
- 코드 예시 포함 (SDK: 해당 언어, Product: CLI 명령어, Workflow: bash/python 등)

## 카테고리별 핵심 저장소

| 카테고리 | 주요 저장소 |
|---------|-----------|
| SDK | anthropic-sdk-python, anthropic-sdk-typescript |
| Product | claude-code, claude-agent-sdk-python/typescript |
| Tutorial | claude-cookbooks, courses, claude-quickstarts |
| Research | evals, hh-rlhf, sleeper-agents-paper |
| Integration | github-mcp-server, claude-code-action, claude-ai-mcp |
| Extension | skills, claude-plugins-official |
| Agent | python-pro, fastapi-pro, frontend-developer, debugger, deep-explore 등 22개 |
| Workflow | commit, develop, pr, testbranch, qa, release, releasebranch, review-claudemd, phased-development |
| Vertical | healthcare, life-sciences |
| Safety | claude-constitution, claude-code-security-review |

## 작업별 참조 라우팅

사용자의 질문이나 작업 내용에 따라 아래 규칙으로 관련 파일을 **먼저 읽고** 답변에 활용할 것.

| 키워드 / 작업 성격 | 참조할 디렉토리 | 우선 참조 파일 |
|---|---|---|
| SDK, API 클라이언트, 언어별 설치, pip/npm/go install | `01_SDK/` | 해당 언어의 `.md` 파일 |
| Claude Code, Agent SDK, 에이전트 개발 | `02_Product/` | `claude-code.md`, `claude-agent-sdk-*.md` |
| 튜토리얼, 예제, 쿡북, 학습, 프롬프트 엔지니어링 | `03_Tutorial/` | `claude-cookbooks.md`, `courses.md` |
| 연구, 논문, 평가(eval), RLHF, 안전성 실험 | `04_Research/` | 관련 논문 `.md` 파일 |
| MCP, GitHub Action, CI/CD, DevContainer, 통합 | `05_Integration/` | `github-mcp-server.md`, `claude-code-action.md` |
| 플러그인, 스킬 플랫폼, 확장 기능 | `06_Extension/` | `skills.md`, `claude-plugins-official.md` |
| 서브에이전트, 전문가 에이전트, subagent_type | `07_Agent/` | 해당 그룹의 `.md` 파일 |
| 커밋, PR, 테스트, 릴리스, 개발 워크플로우 | `08_Workflow/` | `commit.md`, `develop.md`, `pr.md`, `testbranch.md` |
| 헬스케어, 생명과학, 산업별 솔루션 | `09_Vertical/` | `healthcare.md`, `life-sciences.md` |
| 안전, 보안, 모니터링, 헌법, 거버넌스 | `10_Safety/` | `claude-constitution.md`, `claude-code-security-review.md` |

- 키워드가 여러 카테고리에 걸치면 관련 디렉토리를 **모두** 참조
- 카테고리 내 어떤 파일을 읽어야 할지 불확실하면 해당 카테고리의 `README.md`를 먼저 읽고 판단
- 전체 현황 파악이 필요하면 루트 `README.md` + 각 카테고리 `README.md`를 순회

## 편집 시 주의사항

- 이 저장소는 git repo가 아님 (`.git` 없음)
- 새 저장소 추가 시: 해당 카테고리 디렉토리에 `.md` 파일 생성 + 카테고리 README 업데이트 + 루트 README 저장소 수 업데이트
- 번호 접두사(01_, 02_ …)는 논리적 순서를 나타냄 (기초 → 전문)
- 마크다운 테이블과 링크 형식을 기존과 일관되게 유지할 것
