# Task Management System

Google Antigravity 에이전트 모드를 위한 task management 시스템입니다.

## 개요

이 시스템은 원래 Claude 에디터 플러그인으로 설계된 [task-management](https://github.com/ttorres33/task-management)를 Google Antigravity의 **workflows**와 **skills** 기반으로 재구성한 것입니다.

## 주요 특징

✅ **슬래시 커맨드**: `/tm-today`, `/tm-setup` 등으로 쉽게 실행  
✅ **자동 규칙 적용**: AI가 task 생성 시 자동으로 포맷 규칙 적용  
✅ **날짜 기반 필터링**: 오늘/이번주/다음주 작업 자동 분류  
✅ **자동 아카이빙**: 완료된 작업 자동 정리  
✅ **반복 작업 지원**: 주간/월간/분기별 반복 작업  
✅ **아이디어 관리**: 상태별 아이디어 추적  
✅ **Turbo 모드**: 자동 실행 지원  
✅ **Obsidian 통합**: Wiki-links, 그래프 뷰, 백링크 지원

## 🔮 Obsidian 통합

이 시스템은 **Obsidian Vault**로 완벽하게 작동합니다!

### Obsidian에서 열기

1. [Obsidian](https://obsidian.md) 다운로드 및 설치
2. "Open folder as vault" 선택
3. `d:\2026\ttores\tm` 폴더 선택

### 주요 기능

- **Wiki-Links**: `[[task-name]]` 형식으로 파일 간 연결
- **백링크**: 자동으로 관련 작업 추적
- **그래프 뷰**: 작업 간 관계 시각화
- **태그**: `#task`, `#idea`, `#in-progress` 등으로 분류
- **Properties**: YAML frontmatter를 GUI로 편집

### 추천 플러그인

- **Dataview**: 동적 task 쿼리 및 대시보드
- **Calendar**: 날짜 기반 네비게이션
- **Tasks**: 고급 task 관리 기능
- **Templater**: 강력한 템플릿 시스템

📖 자세한 내용은 [OBSIDIAN.md](OBSIDIAN.md) 참고  

## 빠른 시작

### 1. 초기 설정

```bash
/tm-setup
```

이 명령은 다음을 수행합니다:
- Tasks 폴더 구조 생성
- 설정 파일 확인
- 템플릿 파일 생성

### 2. 첫 번째 작업 생성

AI에게 다음과 같이 요청하세요:

```
"내일까지 보고서 작성" task를 생성해줘
```

AI가 자동으로 `manage-tasks` 스킬을 사용하여 올바른 형식의 task 파일을 생성합니다.

### 3. 오늘의 작업 확인

```bash
/tm-today
```

이 명령은 다음을 생성합니다:
- `Tasks/today.md` - 오늘 해야 할 작업 목록
- 연체된 작업
- 진행 중인 아이디어

## 사용 가능한 워크플로우

| 명령어 | 설명 |
|--------|------|
| `/tm-setup` | 초기 설정 및 폴더 구조 생성 |
| `/tm-today` | 오늘의 작업 목록 생성 |
| `/tm-this-week` | 이번 주 남은 작업 목록 |
| `/tm-next-week` | 다음 주 작업 목록 |
| `/tm-archive` | 완료된 작업 아카이빙 |
| `/tm-ideas` | 아이디어 상태별 정리 |
| `/tm-clean-imports` | import 폴더 정리 |

## 폴더 구조

```
d:/2026/ttores/tm/
├── .agent/
│   ├── workflows/              # 슬래시 커맨드
│   │   ├── tm-setup.md
│   │   ├── tm-today.md
│   │   ├── tm-this-week.md
│   │   ├── tm-next-week.md
│   │   ├── tm-archive.md
│   │   ├── tm-ideas.md
│   │   └── tm-clean-imports.md
│   ├── skills/                 # AI 자동 적용 규칙
│   │   └── manage-tasks/
│   │       ├── SKILL.md
│   │       └── examples/
│   └── config/
│       └── task-management.yaml
├── Tasks/
│   ├── tasks/                  # 마감일이 있는 작업
│   ├── ideas/                  # 마감일 없는 프로젝트
│   ├── templates/              # 재사용 가능한 템플릿
│   ├── memories/               # 참고 자료
│   ├── bugs/                   # 버그 및 이슈
│   ├── completed/              # 완료된 작업 (자동)
│   ├── import/                 # 임시 보관함
│   ├── today.md               # 오늘의 작업 (자동 생성)
│   ├── this-week.md           # 이번 주 작업 (자동 생성)
│   └── next-week.md           # 다음 주 작업 (자동 생성)
└── README.md
```

## Task 파일 형식

모든 task 파일은 YAML frontmatter와 Markdown 본문으로 구성됩니다:

```markdown
---
type: task
due: 2026-02-15
tags: [development, urgent]
---

# Task 제목

작업 설명

## 체크리스트
- [ ] 단계 1
- [ ] 단계 2
```

### 필수 필드

- **type**: `task`, `idea`, `template`, `memory`, `bug` 중 하나
- **due**: (task인 경우) `YYYY-MM-DD` 형식의 마감일

### 선택 필드

- **tags**: 태그 배열 `[tag1, tag2]`
- **completed**: 완료 날짜 `YYYY-MM-DD`
- **recurrence**: 반복 패턴 (`weekly`, `biweekly`, `monthly`, `quarterly`, `yearly`)
- **status**: (idea인 경우) `in-progress`, `noodling`, `someday`

## 사용 예시

### 일반 작업 생성

```markdown
---
type: task
due: 2026-02-10
tags: [meeting, client]
---

# 고객 미팅 준비

Q1 실적 보고 및 Q2 계획 논의
```

### 반복 작업 생성

```markdown
---
type: task
due: 2026-02-03
recurrence: weekly
tags: [meeting, team]
---

# 주간 팀 미팅

매주 월요일 오전 10시
```

### 아이디어 생성

```markdown
---
type: idea
status: in-progress
tags: [innovation, ai]
---

# AI 기반 자동화 시스템

업무 자동화를 위한 AI 시스템 구축 아이디어
```

## 워크플로우 상세

### /tm-today

**실행 결과:**
- 연체된 작업 목록
- 오늘 마감인 작업 목록
- 진행 중인 아이디어
- `Tasks/today.md` 파일 생성

**자동 실행 작업:**
- 완료된 일회성 작업 아카이빙
- 날짜 형식 표준화

### /tm-archive

**실행 결과:**
- 완료된 일회성 작업을 `completed/` 폴더로 이동
- 반복 작업의 다음 마감일 자동 업데이트
- 아카이빙 리포트 생성

**반복 작업 처리:**
- `weekly`: 7일 추가
- `biweekly`: 14일 추가
- `monthly`: 1개월 추가
- `quarterly`: 3개월 추가
- `yearly`: 1년 추가

### /tm-ideas

**실행 결과:**
- 상태별로 아이디어 분류
  - 🚀 In Progress: 진행 중
  - 🤔 Noodling: 탐색 중
  - 💭 Someday: 언젠가
- 각 아이디어의 태그 및 수정 날짜 표시

## 설정

설정 파일: `.agent/config/task-management.yaml`

```yaml
paths:
  tasks_root: "d:/2026/ttores/tm/Tasks"
  folders:
    tasks: "tasks"
    ideas: "ideas"
    # ... 기타 폴더

links:
  format: "obsidian"  # 또는 "markdown"

integrations:
  research_system: false  # research-system 통합
```

### 링크 형식

**Obsidian 형식** (기본):
```markdown
[[task-name]]
```

**Markdown 형식**:
```markdown
[task-name](tasks/task-name.md)
```

## 모범 사례

### Task 관리
- ✅ 명확하고 실행 가능한 제목 사용
- ✅ 큰 작업은 체크리스트로 세분화
- ✅ 일관된 태그 시스템 사용
- ✅ 정기적으로 `/tm-today` 실행
- ✅ 주기적으로 `/tm-archive` 실행

### Idea 관리
- ✅ 새 아이디어는 "noodling"으로 시작
- ✅ 준비되면 "in-progress"로 승격
- ✅ 월 1회 `/tm-ideas`로 검토

### 피해야 할 실수
- ❌ 파일명에 날짜 포함
- ❌ task에 마감일 누락
- ❌ 수동으로 completed/ 폴더에 파일 이동
- ❌ 일관되지 않은 날짜 형식
- ❌ 반복 작업 아카이빙

## 원본 대비 장점

| 항목 | 원본 (Claude Plugin) | 이 구현 (Antigravity) |
|------|---------------------|----------------------|
| 설치 | 플러그인 설치 필요 | 프로젝트 폴더만 있으면 됨 |
| 이식성 | Claude 전용 | 프로젝트 기반, 이식 가능 |
| 커스터마이징 | 플러그인 코드 수정 | 워크플로우/스킬 수정 |
| 자동화 | 커맨드 실행 | Turbo 모드 자동 실행 |
| 통합 | Claude 생태계 | Git, 다른 도구와 통합 |

## 문제 해결

### AI가 스킬을 자동으로 사용하지 않는 경우

`Tasks/CLAUDE.md` 파일을 생성하세요:

```markdown
# Task Management Rules

이 프로젝트에서 task를 생성하거나 수정할 때는 반드시 `manage-tasks` 스킬을 사용하세요.
```

### 워크플로우가 실행되지 않는 경우

1. `.agent/workflows/` 폴더가 존재하는지 확인
2. 워크플로우 파일이 `.md` 확장자를 가지는지 확인
3. YAML frontmatter가 올바른지 확인

## 라이선스

MIT License - 원본 프로젝트와 동일

## 참고

- 원본 프로젝트: [ttorres33/task-management](https://github.com/ttorres33/task-management)
- Google Antigravity 문서
