# CLAUDE.md 생성

> 작업일: 2026-03-16

## 생성 파일

`/CLAUDE.md` — Claude Code가 프로젝트를 이해하는 데 사용하는 컨텍스트 문서

## 포함 내용

### 1. 프로젝트 개요
- Anthropic 공개 저장소 37개를 8개 카테고리로 분류한 마크다운 문서 모음

### 2. 디렉토리 구조
```
anthropic_repos/
├── README.md
├── 01_SDK/          (7개)
├── 02_Product/      (3개)
├── 03_Tutorial/     (5개)
├── 04_Research/     (7개)
├── 05_Integration/  (6개)
├── 06_Plugin/       (4개)
├── 07_Vertical/     (2개)
└── 08_Safety/       (3개)
```

### 3. 문서 형식 규칙
- YAML frontmatter + 설명 + 설치/사용 예시
- 루트/카테고리 README는 한국어, 개별 문서는 영어 기반

### 4. 카테고리별 핵심 저장소 테이블

### 5. 작업별 참조 라우팅 (후속 추가)
키워드 기반으로 관련 카테고리를 자동 참조하도록 라우팅 규칙 추가:

| 키워드 | 참조 디렉토리 |
|--------|-------------|
| SDK, API 클라이언트, pip/npm | `01_SDK/` |
| Claude Code, Agent SDK | `02_Product/` |
| 튜토리얼, 예제, 학습 | `03_Tutorial/` |
| 연구, 논문, 평가 | `04_Research/` |
| MCP, GitHub Action, CI/CD | `05_Integration/` |
| 플러그인, 스킬 | `06_Plugin/` |
| 헬스케어, 생명과학 | `07_Vertical/` |
| 안전, 보안, 모니터링 | `08_Safety/` |

### 6. 편집 시 주의사항
- git repo 아님
- 새 저장소 추가 시 3곳 업데이트 필요 (파일 + 카테고리 README + 루트 README)
