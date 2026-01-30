---
description: Archive completed one-time tasks
---

# Archive Completed Tasks

This workflow moves completed one-time tasks from `tasks/` to `completed/` folder. Recurring tasks are never archived.

## Steps

// turbo-all

1. **Scan all task files**
   - Read all files in `Tasks/tasks/` folder
   - Parse YAML frontmatter
   - Extract: type, completed status, recurrence

2. **Identify tasks to archive**
   - Must have `completed` field with a date
   - Must NOT have `recurrence` field (recurring tasks stay in tasks/)
   - Must be type: task

3. **Move completed tasks**
   - For each task to archive:
     - Move file from `Tasks/tasks/` to `Tasks/completed/`
     - Preserve filename
     - Log the move

4. **Update recurring tasks**
   - For completed recurring tasks:
     - Calculate next due date based on recurrence pattern
     - Update `due` field to next occurrence
     - Clear `completed` field
     - Save updated task file

5. **Generate archive report**
   - List all archived tasks with completion dates
   - List all recurring tasks that were updated
   - Show total counts

## Recurrence Calculation

- **weekly**: Add 7 days to current due date
- **biweekly**: Add 14 days to current due date
- **monthly**: Add 1 month to current due date
- **quarterly**: Add 3 months to current due date
- **yearly**: Add 1 year to current due date

## Output Format

```markdown
# Archive Report - 2026-01-30

## ✅ Archived Tasks (3)

1. **implement-api-endpoint.md**
   - Completed: 2026-01-28
   - Moved to: completed/

2. **write-documentation.md**
   - Completed: 2026-01-29
   - Moved to: completed/

3. **code-review.md**
   - Completed: 2026-01-30
   - Moved to: completed/

---

## 🔄 Updated Recurring Tasks (2)

1. **team-meeting.md**
   - Previous due: 2026-01-30
   - Next due: 2026-02-06
   - Recurrence: weekly

2. **backup-database.md**
   - Previous due: 2026-01-30
   - Next due: 2026-02-27
   - Recurrence: monthly

---

## Summary
- ✅ Archived: 3 tasks
- 🔄 Updated: 2 recurring tasks
- **Total processed**: 5 tasks
```

## Important Notes

- **Never archive recurring tasks** - They should stay in tasks/ folder
- **Preserve task content** - Only move the file, don't modify content (except recurring tasks)
- **Maintain history** - Completed tasks in completed/ folder serve as history
