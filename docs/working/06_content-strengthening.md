# 빈약한 문서 보강 작업

> 작업일: 2026-03-16

## 보강 대상 및 결과

### 1. `04_Research/toy-models-of-superposition.md`
- **이전**: 5줄 (한 줄 설명만)
- **이후**: 61줄
- **추가 내용**: 논문 요약, 핵심 개념 (superposition, feature sparsity, phase changes, interference, geometric structures), 저장소 구조, 의존성, BibTeX 인용

### 2. `04_Research/rogue-deploy-eval.md`
- **이전**: 14줄 (코드 참조만)
- **이후**: 60줄
- **추가 내용**: 개요 (블로그 포스트 링크), 평가 방법론 (코드 변조, 모니터 회피, 이중 과제 성능), 저장소 구조, 전제조건, 사용법

### 3. `01_SDK/anthropic-sdk-php.md`
- **이전**: 32줄 (설치/기본 사용만)
- **이후**: 155줄
- **추가 내용**: `createStream()` 스트리밍 예시, 전체 예외 타입 및 HTTP 상태 매핑, 재시도 설정, 자동 페이지네이션 이터레이터, 값 객체, 고급 사용법

### 4. `02_Product/claude-agent-sdk-typescript.md`
- **이전**: 25줄 (마이그레이션 링크만)
- **이후**: 92줄
- **추가 내용**: 설치 요구사항, 빠른 시작 코드 예시, 주요 기능 목록, `query()` API 개요, 작업 디렉토리 설정, 도구 권한, 마이그레이션 노트

### 5. `02_Product/claude-code.md`
- **이전**: 40줄 (기능 목록만)
- **이후**: 99줄
- **추가 내용**: 주요 기능 섹션, 플랫폼 지원, CLI 명령어 목록, 설정 메커니즘, 훅 (PreToolUse/PostToolUse/Notification), MCP 지원, 플러그인 구조, Agent SDK 참조

### 6. `03_Tutorial/courses.md`
- **이전**: 13줄 (목록만)
- **이후**: 74줄
- **추가 내용**: 5개 강좌별 "What you'll learn" 항목, 전제조건, 디렉토리 경로, 대체 버전 정보

### 7. `06_Plugin/claude-plugins-official.md`
- **이전**: 37줄 (구조/링크만)
- **이후**: 99줄
- **추가 내용**: 플러그인 카테고리, 기능 설명, 다중 설치 방법, 관리 명령어, plugin.json 상세, MCP 서버 설정, 단계별 생성 가이드, 보안 고려사항

### 8. `08_Safety/claude-constitution.md`
- **이전**: 8줄 (간략 설명/링크)
- **이후**: 50줄
- **추가 내용**: 핵심 가치 우선순위 (safe > ethical > compliant > helpful), 주요 원칙 (정직, 해악 방지, 3종 주체, 지시 가능 행동, 판단력, Claude의 본성, 교정 가능성)

## 요약

| 지표 | 값 |
|------|---|
| 보강 파일 수 | 8개 |
| 총 추가 줄 수 | ~520줄 |
| 평균 확장률 | 약 4배 |
