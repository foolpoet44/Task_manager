# 📊 Task Management Dashboard

> 마지막 업데이트: 2026-01-30

## 🎯 빠른 링크

- [[today|오늘의 작업]]
- [[this-week|이번 주 작업]]
- [[next-week|다음 주 작업]]
- [[ideas-overview|아이디어 현황]]

## 📅 오늘 마감 작업

```dataview
TABLE due as "마감일", tags as "태그"
FROM "Tasks/tasks"
WHERE type = "task" AND due = date(today) AND !completed
SORT due ASC
```

## ⚠️ 연체된 작업

```dataview
TABLE due as "마감일", tags as "태그"
FROM "Tasks/tasks"
WHERE type = "task" AND due < date(today) AND !completed
SORT due ASC
```

## 📆 이번 주 작업

```dataview
TABLE due as "마감일", tags as "태그"
FROM "Tasks/tasks"
WHERE type = "task" 
  AND due >= date(today) 
  AND due <= date(today) + dur(7 days)
  AND !completed
SORT due ASC
```

## 🚀 진행 중인 아이디어

```dataview
TABLE status as "상태", tags as "태그", file.mtime as "수정일"
FROM "Tasks/ideas"
WHERE type = "idea" AND status = "in-progress"
SORT file.mtime DESC
```

## 🤔 탐색 중인 아이디어

```dataview
TABLE status as "상태", tags as "태그", file.mtime as "수정일"
FROM "Tasks/ideas"
WHERE type = "idea" AND status = "noodling"
SORT file.mtime DESC
```

## 📊 통계

### 작업 현황

```dataview
TABLE WITHOUT ID
  length(rows.file) as "개수"
FROM "Tasks/tasks"
WHERE type = "task" AND !completed
GROUP BY choice(due < date(today), "⚠️ 연체", choice(due = date(today), "📅 오늘", choice(due <= date(today) + dur(7 days), "📆 이번 주", "📋 향후"))) as "상태"
```

### 아이디어 현황

```dataview
TABLE WITHOUT ID
  length(rows.file) as "개수"
FROM "Tasks/ideas"
WHERE type = "idea"
GROUP BY status as "상태"
```

## 🏷️ 주요 태그

```dataview
TABLE WITHOUT ID
  length(rows.file) as "개수"
FROM "Tasks"
FLATTEN file.tags as tag
WHERE tag != null
GROUP BY tag
SORT length(rows.file) DESC
LIMIT 10
```

## 📝 최근 수정된 파일

```dataview
TABLE file.mtime as "수정일", tags as "태그"
FROM "Tasks"
WHERE type != null
SORT file.mtime DESC
LIMIT 10
```

---

## 🔧 빠른 작업

- [ ] `/tm-today` 실행하여 오늘의 작업 업데이트
- [ ] `/tm-archive` 실행하여 완료된 작업 정리
- [ ] `/tm-ideas` 실행하여 아이디어 현황 확인

## 📚 참고 문서

- [[README|시스템 가이드]]
- [[OBSIDIAN|Obsidian 통합 가이드]]
- [[QUICKSTART|빠른 시작 가이드]]

---

*이 대시보드는 Dataview 플러그인이 설치되어 있어야 제대로 작동합니다.*
