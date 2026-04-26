# claude-agent

Claude Code 에서 자주 쓰는 에이전트(agent)와 스킬(skill) 모음.

React 19 + Vite 7, Node.js + Express, PostgreSQL/MySQL, Flutter 환경 기준으로 정리되어 있다.

---

## 디렉토리 구조

```
claude-agent/
├── agents/    # 12개 — 단일 .md 파일
└── skills/    # 12개 — 폴더 안에 SKILL.md
```

---

## 설치

### 글로벌 설치 (모든 프로젝트에서 사용)

```bash
# 에이전트
mkdir -p ~/.claude/agents
cp agents/*.md ~/.claude/agents/

# 스킬
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

### 프로젝트 단위 설치

```bash
# 에이전트
mkdir -p <project>/.claude/agents
cp agents/*.md <project>/.claude/agents/

# 스킬
mkdir -p <project>/.claude/skills
cp -r skills/* <project>/.claude/skills/
```

---

## 에이전트 (12)

| 에이전트 | 역할 | 호출 시점 |
|---------|------|----------|
| `planner` | 구현 계획 수립 | 모든 기능 구현·리팩토링 시작 전 |
| `architect` | 시스템 설계 | "설계", "구조", 신규 서비스/모듈 |
| `tdd-guide` | TDD 워크플로우 | 모든 버그 수정, 신규 기능 |
| `build-error-resolver` | 빌드/타입 에러 수정 | 빌드 실패, 타입 에러 발생 |
| `refactor-cleaner` | 코드 정리 | 미사용 코드 제거, 리팩토링 실행 |
| `doc-updater` | 문서 업데이트 | 기능 완료 후 |
| `react-specialist` | React 19 + Vite 7 | 프론트엔드 코드 작성 |
| `express-engineer` | Node.js + Express | 백엔드 API 작성 |
| `database-reviewer` | DB 리뷰 | DB 설계·쿼리·마이그레이션 |
| `security-reviewer` | 보안 분석 | 인증·권한·민감 데이터 |
| `e2e-runner` | E2E 테스트 | Playwright E2E 테스트 |
| `flutter-game-builder` | Flutter 게임 빌드 | WSL 환경 Flutter 게임 빌드/배포 |

---

## 스킬 (12)

| 스킬 | 역할 |
|------|------|
| `code-reviewer` | 코드 변경 후 자동 리뷰 |
| `convention-enforcer` | 네이밍·라우팅·권한·상태관리·파일구조 컨벤션 |
| `mobile-first-checker` | 모바일 안티패턴 사전 차단 |
| `error-prevention-rules` | React 런타임 에러(무한 렌더, race, stale closure 등) 차단 |
| `verification-loop` | 빌드·타입·린트·테스트 검증 루프 |
| `verify` | 빌드/타입/린트/테스트 검증 |
| `checkpoint` | 체크포인트 생성·검증 |
| `dispatcher` | 자동 도구 선택 (어떤 에이전트·스킬 쓸지) |
| `feature-critic` | 기능 필요성 검토 |
| `tdd-workflow` | TDD 워크플로우 강제 (80%+ 커버리지) |
| `test-coverage` | 테스트 커버리지 분석 및 누락 테스트 생성 |
| `project-structure-guide` | 폴더구조·네이밍 컨벤션 강제 |

---

## 표준 워크플로우

### 기능 구현
```
planner → react-specialist 또는 express-engineer → code-reviewer
```

### 버그 수정
```
tdd-guide → react-specialist 또는 express-engineer → code-reviewer
```

### 아키텍처/설계
```
architect → planner → 전문 에이전트
```

### 리팩토링
```
planner → refactor-cleaner → code-reviewer
```

---

## 참고

- 에이전트는 `Task` 툴 또는 명시적 호출로 실행
- 스킬은 자동 트리거되거나 슬래시 커맨드(`/<skill>`)로 호출
- 각 파일 상단의 frontmatter(name·description·tools)로 호출 조건이 정의됨
