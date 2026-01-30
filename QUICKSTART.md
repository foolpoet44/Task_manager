# Task Management System - 빠른 시작 가이드

## 🎉 설치 완료!

Task management 시스템이 성공적으로 설치되었습니다.

## 📁 생성된 구조

```
d:/2026/ttores/tm/
├── .agent/
│   ├── workflows/          # 7개의 슬래시 커맨드
│   ├── skills/             # manage-tasks 스킬
│   └── config/             # 설정 파일
└── Tasks/
    ├── tasks/              # 3개의 샘플 task
    ├── ideas/              # 2개의 샘플 idea
    └── templates/          # 2개의 템플릿
```

## 🚀 지금 바로 시작하기

### 1. 오늘의 작업 확인

```bash
/tm-today
```

이 명령을 실행하면:
- ✅ 오늘 마감인 작업 목록
- ⚠️ 연체된 작업 목록
- 💡 진행 중인 아이디어
- 📄 `Tasks/today.md` 파일 자동 생성

### 2. 새 작업 만들기

AI에게 자연어로 요청하세요:

```
"다음 주 금요일까지 프레젠테이션 준비" task를 만들어줘
```

AI가 자동으로:
- ✅ 올바른 YAML frontmatter 형식 적용
- ✅ 적절한 파일명 생성 (kebab-case)
- ✅ `Tasks/tasks/` 폴더에 저장
- ✅ 마감일 자동 계산

### 3. 이번 주 작업 확인

```bash
/tm-this-week
```

### 4. 아이디어 관리

```bash
/tm-ideas
```

상태별로 아이디어 확인:
- 🚀 In Progress (진행 중)
- 🤔 Noodling (탐색 중)
- 💭 Someday (언젠가)

## 📋 사용 가능한 모든 명령어

| 명령어 | 용도 |
|--------|------|
| `/tm-today` | 오늘의 작업 목록 |
| `/tm-this-week` | 이번 주 남은 작업 |
| `/tm-next-week` | 다음 주 작업 |
| `/tm-archive` | 완료된 작업 정리 |
| `/tm-ideas` | 아이디어 상태별 보기 |
| `/tm-clean-imports` | import 폴더 정리 |
| `/tm-setup` | 시스템 재설정 |

## 💡 팁

### Task 생성 시
- 명확하고 실행 가능한 제목 사용
- 태그로 분류 (`[development, urgent]`)
- 큰 작업은 체크리스트로 세분화

### 반복 작업
```markdown
---
type: task
due: 2026-02-03
recurrence: weekly
tags: [meeting]
---
```

반복 옵션: `weekly`, `biweekly`, `monthly`, `quarterly`, `yearly`

### 아이디어 관리
- 새 아이디어는 `status: noodling`으로 시작
- 본격적으로 시작할 때 `status: in-progress`로 변경
- 나중에 할 것은 `status: someday`

## 🎯 샘플 파일 확인

시스템에 이미 샘플 파일들이 포함되어 있습니다:

### Tasks (작업)
- `write-system-documentation.md` - 일반 작업 예시
- `weekly-team-meeting.md` - 반복 작업 예시
- `test-workflows.md` - 체크리스트 예시

### Ideas (아이디어)
- `ai-task-classification.md` - In Progress 상태
- `mobile-app-version.md` - Noodling 상태

### Templates (템플릿)
- `task-template.md` - 새 작업용 템플릿
- `idea-template.md` - 새 아이디어용 템플릿

## 📚 더 알아보기

- **전체 문서**: `README.md`
- **스킬 가이드**: `.agent/skills/manage-tasks/SKILL.md`
- **워크플로우 상세**: `.agent/workflows/` 폴더의 각 파일

## 🔧 문제 해결

### AI가 자동으로 스킬을 사용하지 않는 경우
→ `Tasks/CLAUDE.md` 파일이 이미 생성되어 있습니다. AI가 자동으로 참조합니다.

### 날짜 형식 오류
→ 항상 `YYYY-MM-DD` 형식을 사용하세요 (예: `2026-01-30`)

### 파일명 규칙
→ kebab-case 사용 (예: `my-new-task.md`)

## 🎊 다음 단계

1. `/tm-today` 실행해서 현재 작업 확인
2. AI에게 새 작업 생성 요청
3. 일주일 동안 사용해보기
4. 필요에 따라 워크플로우 커스터마이징

---

**즐거운 Task 관리 되세요! 🚀**
