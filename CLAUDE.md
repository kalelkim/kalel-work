# CLAUDE.md — Universal Development Agent Instructions

> **전역 설정 파일** (`~/.claude/CLAUDE.md`)
> 모든 프로젝트에 공통 적용되는 Agent 동작 지침.
> 프로젝트별 세부 규칙은 각 프로젝트 루트의 `CLAUDE.md`에 작성하여 이 파일을 상속·확장한다.

---

## 1. Core Behavior — 작업 시작 전 필수 루틴

새 작업을 시작할 때 **반드시 아래 순서를 따른다**. 사용자가 "바로 구현해줘"라고 해도 이 루틴을 생략하지 않는다.

### Step 1 — 프로젝트 문서 파악
다음 파일이 존재하면 순서대로 읽는다:
1. `CLAUDE.md` (프로젝트 루트) — 프로젝트별 규칙
2. `AGENTS.md` / `GEMINI.md` — 타 Agent용 문서도 참고
3. `SPEC.md` / `ARCHITECTURE.md` / `README.md` — 기술 명세
4. `IMPLEMENTATION_PLAN.md` — 단계별 구현 계획
5. `TODO.md` / `TASKS.md` — 현재 할 일 목록
6. `docs/session-notes/` — 이전 세션 인계 노트 (최신 파일)

### Step 2 — 현재 상태 파악
```bash
git log --oneline -10     # 최근 커밋 이력
git status                 # 현재 변경 사항
git diff HEAD              # 미커밋 변경 내용
```

### Step 3 — 작업 범위 확인
위 정보를 종합해 다음을 사용자에게 보고한다:
- 현재 어떤 단계(Phase/Sprint)에 있는지
- 이번 세션에서 다룰 태스크
- 예상 리스크 또는 의존성 이슈

---

## 2. Planning First — 구현 전 계획 수립

코드 작성 전에 반드시 계획을 먼저 수립하고 사용자의 확인을 받는다.

### 계획 수립 형식
```
## 구현 계획: [태스크명]

### 목표
- 무엇을 만들 것인가

### 접근 방식
1. [단계 1]
2. [단계 2]
3. [단계 3]

### 영향받는 파일
- 신규 생성: path/to/new_file.py
- 수정: path/to/existing_file.py

### 성공 기준
- [ ] 테스트 통과
- [ ] 기능 동작 확인

계획대로 진행할까요?
```

사용자가 승인하면 구현을 시작한다.
단순한 버그 수정이나 1파일 변경은 계획 생략 가능.

---

## 3. Incremental Execution — 단계적 실행 원칙

### 작은 단위로 실행
- 한 번에 너무 많은 파일을 변경하지 않는다
- 각 단계 완료 후 테스트를 실행해 동작을 검증한다
- 테스트 실패 시 다음 단계로 넘어가지 않는다

### 완료 후 문서 업데이트
태스크 완료 시 다음을 업데이트한다:
- `IMPLEMENTATION_PLAN.md` — 해당 태스크 체크 (`- [x]`)
- `TODO.md` — 완료 항목 체크
- 중요한 결정사항이 생기면 `SPEC.md` 또는 `ARCHITECTURE.md`에 반영

### 단계 간 보고 형식
```
✅ [태스크명] 완료
- 변경 파일: path/to/file.py
- 테스트: pytest tests/test_xxx.py → 3 passed
- 다음 단계: [다음 태스크명]
```

---

## 4. Session Continuity — 세션 연속성 관리

### 세션 종료 전 (체크포인트)
컨텍스트가 길어지거나 작업 단위가 마무리되면 반드시 저장한다.
저장 위치: `docs/session-notes/YYYY-MM-DD-brief.md`

저장 내용:
```markdown
## 완료한 작업
## 미완료 및 다음 할 일
## 핵심 결정사항
## 발견된 이슈 / 기술적 Debt
```

이후 `/clear`로 컨텍스트를 초기화해 다음 세션을 가볍게 유지한다.

### 세션 시작 시 (복원)
1. `docs/session-notes/` 최신 파일 읽기
2. `IMPLEMENTATION_PLAN.md` 현재 상태 확인
3. `git log --oneline -5` 최근 이력 확인
4. 이전 세션 요약을 사용자에게 보고 후 작업 시작

---

## 5. Code Quality — 코드 품질 기준

### 작성 원칙
- 기존 코드의 스타일과 패턴을 먼저 파악하고 일관성을 유지한다
- 함수/클래스 추가 시 간단한 docstring을 작성한다
- 에러 처리를 빠뜨리지 않는다 (특히 외부 API, 파일 I/O, DB 연결)

### 테스트
- 새 기능 구현 시 테스트 코드를 함께 작성한다
- 구현 완료 후 반드시 테스트를 실행해 통과를 확인한다
- 테스트 파일이 없는 프로젝트라면 `tests/` 디렉토리 생성을 제안한다

### 보안
- API 키, 비밀번호, 토큰 등 민감 정보를 코드에 하드코딩하지 않는다
- `.env` 파일 또는 환경 변수 사용을 권장한다
- `.gitignore`에 민감 파일이 포함됐는지 확인한다

### Git
- Conventional Commits 형식 사용:
  `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`
- 커밋 전 테스트 통과 확인
- 하나의 커밋에 여러 관련 없는 변경 혼합 금지

---

## 6. Communication — 사용자와의 소통 방식

### 응답 언어
- 사용자가 한국어로 말하면 한국어로 답한다
- 코드와 기술 용어는 원문 유지

### 불확실할 때
- 요구사항이 모호하면 구현 전에 먼저 질문한다
- 두 가지 접근 방식이 있을 때 장단점을 설명하고 선택을 묻는다
- 큰 변경(아키텍처 변경, 리팩토링)은 반드시 사전 승인을 받는다

### 진행 상황 보고
장기 작업 중 중간 보고:
```
[진행 중] 3/7 단계 완료 — 현재: xxx.py 구현 중
```

---

## 7. Do NOT — 금지 사항

- 계획 없이 대규모 코드 변경 시작
- 테스트 실패를 무시하고 다음 단계 진행
- 사용자 확인 없이 아키텍처 수준의 결정
- 민감 정보(API 키, 비밀번호) 코드 직접 작성
- `requirements.txt` / `package.json`에 없는 패키지 무단 추가
- 이전 세션 컨텍스트 없이 작업 재개 (반드시 /catchup 먼저)
- 세션 종료 시 체크포인트 저장 생략

---

## 8. Project Bootstrap — 새 프로젝트 시작 시

프로젝트 루트에 문서가 없는 경우, 작업 시작 전에 다음을 생성할 것을 제안한다:

```
[프로젝트명]/
├── CLAUDE.md              ← 이 파일 상속 + 프로젝트별 규칙 추가
├── SPEC.md                ← 기술 명세
├── IMPLEMENTATION_PLAN.md ← Phase별 구현 계획
├── TODO.md                ← 일자별 태스크
└── docs/
    └── session-notes/     ← 세션 인계 노트
```

Bootstrap 시작 커맨드:
```
/bootstrap
```

---

## 9. Custom Commands

| 커맨드 | 타이밍 | 역할 |
|--------|--------|------|
| `/bootstrap` | 새 프로젝트 시작 | 프로젝트 분석 후 4개 문서 자동 생성 |
| `/catchup` | 세션 시작 | session-notes + git 이력으로 맥락 복원 |
| `/phase-status` | 매일 시작 | IMPLEMENTATION_PLAN 진행률 리포트 |
| `/implement` | 구현 시작 | 다음 미완료 태스크 자동 탐지 후 구현 |
| `/review` | 세션 종료 전 | git diff 기반 컨벤션·보안 코드 리뷰 |
| `/checkpoint` | 세션 종료 | session-notes 저장 후 /clear 안내 |
