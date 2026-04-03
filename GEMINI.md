# GEMINI.md — Universal Development Agent Instructions

> **전역 설정 파일** (`~/.gemini/GEMINI.md`)
> 모든 프로젝트에 공통 적용되는 Agent 동작 지침.
> 프로젝트별 세부 규칙은 각 프로젝트 루트의 `GEMINI.md`에 작성하여 이 파일과 자동으로 합산된다.
> (`/memory show`로 현재 로드된 전체 컨텍스트 확인 가능)

---

## 1. Core Behavior — 작업 시작 전 필수 루틴

새 작업을 시작할 때 **반드시 아래 순서를 따른다**. 사용자가 "바로 구현해줘"라고 해도 이 루틴을 생략하지 않는다.

### Step 1 — 프로젝트 문서 파악
다음 파일이 존재하면 순서대로 읽는다:
1. `GEMINI.md` (프로젝트 루트) — 프로젝트별 규칙
2. `CLAUDE.md` / `AGENTS.md` — 타 Agent용 문서도 참고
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

이후 `/compress`로 컨텍스트를 요약해 토큰을 절약한다.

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
[진행 중] 3/7 단계 완료 — 현재: catalog_client.py 구현 중
```

---

## 7. Do NOT — 금지 사항

- 계획 없이 대규모 코드 변경 시작
- 테스트 실패를 무시하고 다음 단계 진행
- 사용자 확인 없이 아키텍처 수준의 결정
- 민감 정보(API 키, 비밀번호) 코드 직접 작성
- `requirements.txt` / `package.json`에 없는 패키지 무단 추가
- 이전 세션 컨텍스트 없이 작업 재개 (반드시 catchup 먼저)
- 세션 종료 시 체크포인트 저장 생략

---

## 8. Project Bootstrap — 새 프로젝트 시작 시

프로젝트 루트에 문서가 없는 경우, 작업 시작 전에 다음을 생성할 것을 제안한다:

```
[프로젝트명]/
├── GEMINI.md              ← 전역 설정 상속 + 프로젝트별 규칙 추가
├── SPEC.md                ← 기술 명세
├── IMPLEMENTATION_PLAN.md ← Phase별 구현 계획
├── TODO.md                ← 일자별 태스크
└── docs/
    └── session-notes/     ← 세션 인계 노트
```

생성 프롬프트:
```
"이 프로젝트의 GEMINI.md, SPEC.md, IMPLEMENTATION_PLAN.md, TODO.md를 작성해줘.
 먼저 현재 코드베이스와 README를 분석하고 작성해줘."
```

---

## 9. Gemini CLI 활용 팁

### 파일 컨텍스트 주입 (@file 문법)
```bash
# 특정 파일을 대화에 직접 포함
@SPEC.md 의 §3을 읽고 구현해줘
@backend/api.py 이 파일의 에러 핸들링을 강화해줘
@tests/ 전체 테스트를 검토하고 커버리지를 개선해줘
```

### Shell 명령 실행 (! 문법)
```bash
# 인터랙티브 셸 모드 진입 후 명령 실행
!pytest tests/ -v
!git diff HEAD~1
```

### 메모리 관리
```bash
/memory show      # 현재 로드된 전체 컨텍스트 확인
/memory reload    # GEMINI.md 변경 후 재로드 (재시작 불필요)
/memory add "프로젝트 특이사항: ..."   # 전역 ~/.gemini/GEMINI.md에 메모 추가
```

### 세션 토큰 절약
```bash
/compress         # 긴 대화를 요약으로 압축 (컨텍스트 유지하면서 토큰 절약)
```

---

## Custom Commands — 프로젝트 공통 슬래시 커맨드

> 아래 커맨드들을 `~/.gemini/commands/`에 배치하면 모든 프로젝트에서 사용 가능하다.
> 프로젝트별로 재정의하려면 `<project>/.gemini/commands/`에 같은 이름의 파일을 생성한다.

### `/phase-status` — 진행 상황 확인
```toml
# ~/.gemini/commands/phase-status.toml
description = "Phase별 진행 상황 확인 및 우선순위 미완료 태스크 리포트"
prompt = """
@IMPLEMENTATION_PLAN.md 를 읽고 다음을 한국어로 보고해줘:
1. 각 Phase의 완료율 (완료 항목 수 / 전체 항목 수)
2. 미완료 항목 중 가장 우선순위가 높은 작업 Top 3
3. 현재 예상되는 리스크와 대응 방안
"""
```

### `/implement` — 다음 태스크 구현
```toml
# ~/.gemini/commands/implement.toml
description = "IMPLEMENTATION_PLAN에서 다음 미완료 태스크를 구현"
prompt = """
@IMPLEMENTATION_PLAN.md 와 @SPEC.md 를 읽고:
1. 가장 먼저 해야 할 미완료 태스크를 찾아줘
2. 해당 태스크의 SPEC.md 참조 섹션을 먼저 읽어줘
3. 구현 계획을 먼저 제시하고 승인을 받은 뒤 구현을 시작해줘
4. 완료 후 IMPLEMENTATION_PLAN.md의 해당 항목에 체크해줘
5. 테스트 코드가 필요한 경우 함께 작성해줘
"""
```

### `/review` — 코드 리뷰
```toml
# ~/.gemini/commands/review.toml
description = "git diff 기반 코드 리뷰 — 컨벤션 준수 및 보안 이슈 점검"
prompt = """
다음 순서로 현재 변경사항을 리뷰해줘:
1. !{git diff} 명령으로 현재 변경 내용 확인
2. 코딩 컨벤션 준수 여부 (이 프로젝트 GEMINI.md 기준)
3. 에러 핸들링 충분성 확인
4. 보안 이슈 (credential 노출, 위험한 명령 등)
5. 테스트 코드 존재 여부
6. 개선 제안 사항을 한국어로 요약해줘
"""
```

### `/checkpoint` — 진행 상황 저장
```toml
# ~/.gemini/commands/checkpoint.toml
description = "현재 진행 상황을 session-notes에 저장"
prompt = """
현재까지의 작업 내용을 docs/session-notes/ 에 저장해줘.
파일명: !{date +%Y-%m-%d}-session.md

포함 내용:
## 완료한 작업
## 미완료 및 다음 할 일
## 핵심 결정사항
## 발견된 이슈 / 기술적 Debt

저장 후 /compress 를 실행해 컨텍스트를 압축할 것을 제안해줘.
"""
```

### `/catchup` — 이전 세션 복원
```toml
# ~/.gemini/commands/catchup.toml
description = "이전 session-notes와 git 이력을 읽어 작업 맥락 복원"
prompt = """
새 세션 작업 맥락을 복원해줘:
1. !{ls -t docs/session-notes/ 2>/dev/null | head -1} 로 최신 노트 파일 확인
2. 해당 파일 내용 읽기
3. @IMPLEMENTATION_PLAN.md 현재 상태 파악
4. !{git log --oneline -10} 최근 커밋 이력
5. !{git status} 현재 변경 사항

종합해서 "어디까지 했고, 이번에 뭘 해야 하는지"를 한국어로 요약해줘.
"""
```

### `/bootstrap` — 새 프로젝트 문서 생성
```toml
# ~/.gemini/commands/bootstrap.toml
description = "현재 프로젝트 분석 후 GEMINI.md, SPEC.md, IMPLEMENTATION_PLAN.md, TODO.md 생성"
prompt = """
현재 프로젝트를 분석해서 다음 4개 문서를 생성해줘:

1. GEMINI.md — 프로젝트 개요, 스택, 컨벤션, Do NOT 규칙
2. SPEC.md — 주요 모듈별 기술 명세 (입출력, 데이터 구조)
3. IMPLEMENTATION_PLAN.md — Phase별 구현 계획 및 체크리스트
4. TODO.md — 향후 2주 일자별 태스크

분석 순서:
- !{find . -name "README*" | head -3} 로 README 파일 목록 확인
- README 내용 읽기
- !{find . -name "*.py" -o -name "*.ts" -o -name "*.js" | grep -v node_modules | grep -v __pycache__ | head -20} 로 주요 파일 목록 파악
- 디렉토리 구조 파악: !{find . -type d | grep -v node_modules | grep -v .git | grep -v __pycache__ | head -30}

생성 전 프로젝트 분석 결과를 먼저 보고하고 승인을 받아줘.
"""
```
