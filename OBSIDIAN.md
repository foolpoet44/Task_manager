# Obsidian Vault - Task Management System

이 폴더는 **Obsidian Vault**로 설정되어 있습니다.

## 🚀 Obsidian에서 열기

1. Obsidian 앱 실행
2. "Open folder as vault" 선택
3. 이 폴더 선택: `d:\2026\ttores\tm`

## 📱 주요 기능

### Wiki-Style Links
- `[[task-name]]` 형식으로 파일 간 연결
- 백링크 자동 추적
- 그래프 뷰로 관계 시각화

### 태그 시스템
- `#task` - 작업
- `#idea` - 아이디어
- `#in-progress` - 진행 중
- `#noodling` - 탐색 중
- `#someday` - 언젠가
- `#ai-transformation` - AI 변혁
- `#urgent` - 긴급

### 단축키
- `Ctrl/Cmd + T` - Daily Note 열기
- `Ctrl/Cmd + O` - Quick Switcher
- `Ctrl/Cmd + Shift + F` - 전체 검색
- `Ctrl/Cmd + Shift + P` - Command Palette

## 🎨 추천 플러그인

### 필수 플러그인
1. **Dataview** - 동적 task 쿼리
2. **Calendar** - 날짜 기반 네비게이션
3. **Tasks** - 고급 task 관리
4. **Templater** - 강력한 템플릿 시스템

### 선택 플러그인
- **Kanban** - 칸반 보드 뷰
- **Excalidraw** - 다이어그램 그리기
- **Mind Map** - 마인드맵 생성
- **Advanced Tables** - 테이블 편집

## 📊 Dataview 쿼리 예시

### 오늘 마감인 작업
\`\`\`dataview
TABLE due as "마감일", tags as "태그"
FROM "Tasks/tasks"
WHERE type = "task" AND due = date(today)
SORT due ASC
\`\`\`

### 진행 중인 아이디어
\`\`\`dataview
TABLE status as "상태", tags as "태그"
FROM "Tasks/ideas"
WHERE type = "idea" AND status = "in-progress"
SORT file.mtime DESC
\`\`\`

### 연체된 작업
\`\`\`dataview
TABLE due as "마감일", tags as "태그"
FROM "Tasks/tasks"
WHERE type = "task" AND due < date(today) AND !completed
SORT due ASC
\`\`\`

## 🎯 워크플로우 통합

Antigravity 워크플로우와 Obsidian을 함께 사용:

1. **AI로 작업 생성**: Antigravity에서 `/tm-today` 실행
2. **Obsidian에서 확인**: 생성된 `today.md` 확인
3. **링크 추가**: 관련 파일들을 `[[wiki-link]]`로 연결
4. **그래프 탐색**: 작업 간 관계를 그래프 뷰로 확인

## 📁 폴더 구조

```
Tasks/
├── tasks/          # 📅 마감일이 있는 작업
├── ideas/          # 💡 프로젝트 아이디어
├── templates/      # 📝 재사용 템플릿
├── memories/       # 📚 참고 자료
├── bugs/           # 🐛 버그 및 이슈
├── completed/      # ✅ 완료된 작업
├── import/         # 📥 임시 보관함
└── attachments/    # 📎 첨부 파일
```

## 🎨 테마 추천

- **Minimal** - 깔끔하고 미니멀한 디자인
- **Things** - Things 앱 스타일
- **Obsidian Nord** - 북유럽 색상 테마
- **Blue Topaz** - 한국어 친화적

## 💡 팁

1. **Daily Notes 활용**: 매일 일지를 작성하고 작업 링크 추가
2. **Graph View**: 작업 간 연결 관계 시각화
3. **Search**: 강력한 검색으로 빠른 작업 찾기
4. **Properties**: YAML frontmatter를 GUI로 편집

---

**Obsidian + Antigravity = 최강의 Task Management 시스템** 🚀
