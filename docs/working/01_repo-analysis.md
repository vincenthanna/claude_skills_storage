# 저장소 분석 보고서

> 작업일: 2026-03-16

## 개요

`anthropic_repos`는 Anthropic의 공개 GitHub 저장소 37개를 8개 카테고리로 분류·정리한 마크다운 레퍼런스 문서 모음이다.
코드 저장소가 아닌 문서 허브이며, 각 `.md` 파일이 하나의 GitHub 저장소를 설명한다.

## 저장소 통계

- **총 마크다운 파일**: 46개
- **참조 저장소**: 37개
- **카테고리**: 8개
- **Git 저장소 여부**: 아님 (`.git` 없음)

## 8개 카테고리 구성

| # | 디렉토리 | 카테고리 | 저장소 수 | 설명 |
|---|---------|---------|----------|------|
| 01 | `01_SDK/` | SDK | 7 | Python, TypeScript, Go, Java, Ruby, C#, PHP 공식 클라이언트 |
| 02 | `02_Product/` | Product | 3 | Claude Code, Agent SDK (Python/TypeScript) |
| 03 | `03_Tutorial/` | Tutorial | 5 | 쿡북, 퀵스타트, 코스, 워크숍, 프롬프트 엔지니어링 |
| 04 | `04_Research/` | Research | 7 | 평가 데이터셋, RLHF, 논문 코드 (sleeper agents, sycophancy 등) |
| 05 | `05_Integration/` | Integration | 6 | MCP 서버, GitHub Action, DevContainer, RAG 데모 |
| 06 | `06_Plugin/` | Plugin | 4 | 플러그인 디렉토리, 스킬, 금융/지식 플러그인 |
| 07 | `07_Vertical/` | Vertical | 2 | 헬스케어, 생명과학 마켓플레이스 |
| 08 | `08_Safety/` | Safety | 3 | Claude 헌법, 보안 리뷰, 모니터링 가이드 |

## 문서 형식 패턴

### 공통 구조
```yaml
---
[title/description]
[metadata]
---

[설치/빠른 시작]
[주요 기능/개요]
[사용 예시 (코드 블록)]
[설정 옵션 (테이블)]
[고급 사용법]
[에러 처리]
[기여/라이선스]
```

### 언어 분포
- **한국어**: 루트 README, CLAUDE.md, 카테고리 README 8개
- **영어**: 개별 저장소 문서 37개 + 기타

## 파일별 상세 분석

### 01_SDK

| 파일 | 줄 수 | 충실도 | 비고 |
|------|------|--------|------|
| `anthropic-sdk-python.md` | 640 | 풍부 | 스트리밍, MCP, 도구 호출, 배치, 에러 처리 |
| `anthropic-sdk-typescript.md` | 640 | 풍부 | 스트리밍, MCP, 메시지 배치, 파일 업로드 |
| `anthropic-sdk-go.md` | 796 | 풍부 | 대화, 스트리밍, 도구 호출, 페이지네이션, Bedrock/Vertex |
| `anthropic-sdk-ruby.md` | 362 | 풍부 | 구조화된 출력, 페이지네이션, Bedrock/Vertex |
| `anthropic-sdk-csharp.md` | 360 | 풍부 | IChatClient, 스트리밍 집계, 에러 처리 |
| `anthropic-sdk-java.md` | 313 | 보통 | 대화, 스트리밍, 도구 호출 |
| `anthropic-sdk-php.md` | 32→155 | 보강됨 | 스트리밍, 에러 처리, 페이지네이션 추가 |

### 02_Product

| 파일 | 줄 수 | 충실도 | 비고 |
|------|------|--------|------|
| `claude-code.md` | 40→99 | 보강됨 | 기능, CLI 명령어, 설정, 훅, MCP 추가 |
| `claude-agent-sdk-python.md` | 287 | 풍부 | 도구, 훅, 에러 처리, 예제 |
| `claude-agent-sdk-typescript.md` | 25→92 | 보강됨 | 빠른 시작, API 개요, 마이그레이션 추가 |

### 03_Tutorial

| 파일 | 줄 수 | 충실도 | 비고 |
|------|------|--------|------|
| `claude-cookbooks.md` | 69 | 보통 | 레시피 테이블, 기여 가이드 |
| `prompt-eng-interactive-tutorial.md` | 56 | 보통 | 9개 챕터, 목차 |
| `agent-sdk-workshop.md` | 132 | 보통 | 워크숍 구조, 데모 단계 |
| `claude-quickstarts.md` | 48 | 보통 | 5개 프로젝트, 설정 단계 |
| `courses.md` | 13→74 | 보강됨 | 5개 강좌별 상세 설명 추가 |

### 04_Research

| 파일 | 줄 수 | 충실도 | 비고 |
|------|------|--------|------|
| `political-neutrality-eval.md` | 66 | 보통 | 평가셋, 채점 기준, 신뢰도 |
| `sycophancy-to-subterfuge-paper.md` | 40 | 보통 | 프롬프트, 환경, 인용 |
| `sleeper-agents-paper.md` | 39 | 보통 | 백도어 훈련 데이터, 모델 변형 |
| `hh-rlhf.md` | 36 | 보통 | 2개 데이터셋, 필드 설명 |
| `evals.md` | 34 | 보통 | 4개 컬렉션, 면책, 인용 |
| `toy-models-of-superposition.md` | 5→61 | 보강됨 | 논문 요약, 핵심 개념, 인용 추가 |
| `rogue-deploy-eval.md` | 14→60 | 보강됨 | 평가 방법론, 구조, 사용법 추가 |

### 05_Integration

| 파일 | 줄 수 | 충실도 | 비고 |
|------|------|--------|------|
| `github-mcp-server.md` | 568 | 매우 풍부 | 도구 설정, 상세 도구 목록 |
| `claude-code-base-action.md` | 528 | 매우 풍부 | 사용 예시, 환경변수, 보안 |
| `anthropic-retrieval-demo.md` | 308 | 풍부 | RAG 코어 메서드, 검색 도구 |
| `claude-code-action.md` | 60 | 보통 | 기능, 퀵스타트 |
| `claude-ai-mcp.md` | 46 | 보통 | 업데이트 허브, 범위 |
| `devcontainer-features.md` | 26 | 빈약 | 사용법, 요구사항만 |

### 06_Plugin

| 파일 | 줄 수 | 충실도 | 비고 |
|------|------|--------|------|
| `financial-services-plugins.md` | 168 | 풍부 | 워크플로, 마켓플레이스, MCP |
| `knowledge-work-plugins.md` | 94 | 풍부 | 11개 플러그인, 커스터마이징 |
| `skills.md` | 76 | 보통 | 스킬 시스템, 파트너 |
| `claude-plugins-official.md` | 37→99 | 보강됨 | 카테고리, 설치, 생성 가이드 추가 |

### 07_Vertical

| 파일 | 줄 수 | 충실도 | 비고 |
|------|------|--------|------|
| `life-sciences.md` | 137 | 풍부 | 플러그인, MCP, 인증 |
| `healthcare.md` | 52 | 보통 | 스킬, MCP 서버 목록 |

### 08_Safety

| 파일 | 줄 수 | 충실도 | 비고 |
|------|------|--------|------|
| `claude-code-security-review.md` | 184 | 풍부 | 보안 기능, 설정, 취약점 유형 |
| `claude-code-monitoring-guide.md` | 34 | 보통 | 지표, 구성 파일 |
| `claude-constitution.md` | 8→50 | 보강됨 | 핵심 가치, 원칙 추가 |
