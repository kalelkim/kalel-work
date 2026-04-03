# Code Agent Instruction Guide

이 폴더는 Code Agent들에게 일관되고 재사용 가능한 방식으로 작업을 지시하기 위한 범용 가이드 모음입니다.  
프로젝트 문서 구조, 작업 시작 루틴, 계획 승인 흐름, 세션 복원, 코드 리뷰, 체크포인트 저장 같은 운영 원칙을 문서와 커맨드 템플릿으로 정리합니다.

## 목적

- Agent가 작업 전에 무엇을 먼저 읽어야 하는지 표준화합니다.
- 구현 전에 계획을 세우고 승인받는 흐름을 강제합니다.
- 세션이 끊겨도 이전 작업 상태를 빠르게 복원할 수 있게 합니다.
- 코드 변경뿐 아니라 문서화, 리뷰, 진행 상황 보고까지 같은 방식으로 다루게 합니다.

## 포함 내용

- `AGENTS.md`: Codex 계열 Agent용 범용 작업 규칙
- `CLAUDE.md`: Claude Code 계열 Agent용 범용 작업 규칙
- `GEMINI.md`: Gemini CLI 계열 Agent용 범용 작업 규칙
- `claude-commands/`: Claude Code에서 재사용할 수 있는 slash command 템플릿
- `gemini-commands/`: Gemini에서 재사용할 수 있는 슬래시 커맨드 템플릿
- `agent_workflow_diagram.svg`: Agent 작업 흐름 개요
- `document_roles.svg`: 각 문서의 역할과 관계
- `workflow_with_docs.svg`: 문서 중심 작업 흐름 보조 다이어그램

## 파일 구조
이 저장소 안의 실제 파일 배치와, 각 Agent 환경에서 배치할 대상 경로는 아래와 같습니다.

```text
kalel-work/
├── AGENTS.md
├── CLAUDE.md
├── GEMINI.md
├── README.md
├── claude-commands/
│   ├── bootstrap.md
│   ├── catchup.md
│   ├── checkpoint.md
│   ├── implement.md
│   ├── phase-status.md
│   └── review.md
├── gemini-commands/
│   ├── bootstrap.toml
│   ├── catchup.toml
│   ├── checkpoint.toml
│   ├── implement.toml
│   ├── phase-status.toml
│   └── review.toml
└── img/
    ├── agent_workflow_diagram.svg
    ├── document_roles.svg
    └── workflow_with_docs.svg
```

배치 대상 경로 예시는 다음과 같습니다.

```text
Codex:
  ~/.codex/AGENTS.md

Claude Code:
  ~/.claude/CLAUDE.md
  ~/.claude/commands/bootstrap.md
  ~/.claude/commands/catchup.md
  ~/.claude/commands/checkpoint.md
  ~/.claude/commands/implement.md
  ~/.claude/commands/phase-status.md
  ~/.claude/commands/review.md

Gemini CLI:
  ~/.gemini/GEMINI.md
  ~/.gemini/commands/bootstrap.toml
  ~/.gemini/commands/catchup.toml
  ~/.gemini/commands/checkpoint.toml
  ~/.gemini/commands/implement.toml
  ~/.gemini/commands/phase-status.toml
  ~/.gemini/commands/review.toml
```

## Agent Workflow

<img src="./img/agent_workflow_diagram.svg" alt="Agent workflow" width="720" style="max-width: 100%; height: auto;" />

이 다이어그램은 Agent가 새 작업을 받을 때 따라야 하는 기본 흐름을 보여줍니다. 핵심은 다음과 같습니다.

1. 관련 문서를 먼저 읽고 현재 상태를 파악합니다.
2. 구현 전에 작업 계획을 작성하고 승인받습니다.
3. 작은 단위로 구현하고 각 단계마다 검증합니다.
4. 작업이 끝나면 계획 문서, TODO, 세션 노트를 갱신합니다.

## Document Roles

<img src="./img/document_roles.svg" alt="Document roles" width="720" style="max-width: 100%; height: auto;" />

문서들은 각각 역할이 다릅니다.

- `AGENTS.md` / `CLAUDE.md` / `GEMINI.md`: Agent 행동 규칙과 금지사항
- `SPEC.md` / `ARCHITECTURE.md`: 기술적 기준과 설계 의도
- `IMPLEMENTATION_PLAN.md`: 단계별 실행 계획과 진행률
- `TODO.md` / `TASKS.md`: 현재 해야 할 작업 목록
- `docs/session-notes/`: 세션 종료 시점의 인계 기록

## Claude Code Commands

`claude-commands/`에는 Claude Code에서 반복 작업을 줄이기 위한 slash command 템플릿이 들어 있습니다.

- `bootstrap.md`: 새 프로젝트 분석 후 기본 문서 초안 생성
- `catchup.md`: 이전 세션 노트와 Git 상태를 바탕으로 작업 맥락 복원
- `checkpoint.md`: 현재 세션 내용을 `docs/session-notes/`에 저장
- `implement.md`: 다음 미완료 태스크 선정, 계획 제시, 구현 흐름 진행
- `phase-status.md`: 구현 계획 진행률과 우선순위 태스크 리포트
- `review.md`: `git diff` 기준 컨벤션, 품질, 보안, 테스트 점검

이 템플릿들은 Claude Code가 세션 시작, 구현, 리뷰, 종료를 일정한 절차로 수행하게 만드는 운영 프롬프트 역할을 합니다.

## 권장 작업 지시 방식

좋은 작업 지시는 다음 정보를 포함합니다.

- 목표: 무엇을 만들거나 수정할지
- 범위: 어떤 파일과 기능을 건드릴지
- 제약: 사용하면 안 되는 패키지, 유지해야 할 규칙, 보안 조건
- 검증 기준: 어떤 테스트나 확인으로 완료를 판단할지
- 문서 반영 범위: 계획서, TODO, 세션 노트까지 갱신할지

예시:

```text
이 프로젝트의 README와 주요 소스 파일을 먼저 읽고 현재 구조를 파악해줘.
그 다음 인증 모듈 리팩토링 계획을 제시하고 승인받은 뒤 진행해줘.
구현 후 테스트를 실행하고 IMPLEMENTATION_PLAN.md, TODO.md도 함께 갱신해줘.
```

## Gemini Custom Commands

`gemini-commands/`에는 반복 작업을 줄이기 위한 템플릿이 들어 있습니다.

- `bootstrap.toml`: 새 프로젝트 문서 초기화
- `catchup.toml`: 이전 세션 복원
- `checkpoint.toml`: 현재 작업 상태 저장
- `implement.toml`: 다음 미완료 태스크 구현
- `phase-status.toml`: 진행률과 우선순위 확인
- `review.toml`: 현재 변경사항 리뷰

이 템플릿들은 "문서 확인 → 계획 수립 → 구현 → 검증 → 기록" 흐름을 Agent가 반복적으로 따르도록 설계되어 있습니다.

## 이 폴더를 쓰는 방법

1. 프로젝트 루트에 맞는 `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` 중 필요한 파일을 복사해 기본 규칙으로 사용합니다.
2. 프로젝트 특화 규칙은 해당 프로젝트 루트 문서에서 추가합니다.
3. 필요하면 `claude-commands/`, `gemini-commands/` 템플릿을 각 사용자 환경의 commands 디렉터리에 배치해 재사용합니다.
4. 프로젝트마다 `SPEC.md`, `IMPLEMENTATION_PLAN.md`, `TODO.md`, `docs/session-notes/` 구조를 함께 두는 것을 권장합니다.

## 적합한 사용처

- 여러 Code Agent에게 같은 작업 기준을 적용해야 하는 팀
- 세션이 자주 끊겨도 작업 맥락을 유지해야 하는 환경
- 문서 기반으로 구현을 통제하고 싶은 프로젝트
- 구현뿐 아니라 리뷰, 체크포인트, 인수인계까지 표준화하려는 경우
