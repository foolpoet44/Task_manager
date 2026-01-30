---
description: Generate this week's task list (excluding today)
---

# This Week's Tasks

This workflow generates a list of tasks due for the remainder of this week (excluding today).

## Steps

// turbo-all

1. **Calculate date range**
   - Get today's date
   - Calculate the end of this week (Sunday)
   - Date range: tomorrow to end of week

2. **Scan all task files**
   - Read all files in `Tasks/tasks/` folder
   - Parse YAML frontmatter
   - Extract: type, due date, completed status, tags

3. **Filter tasks for this week**
   - Due date > today AND due date <= end of this week
   - Not completed
   - Group by day of week

4. **Generate this-week.md file**
   - Create/overwrite `Tasks/this-week.md`
   - Organize by day of week
   - Show day name and date for each section

5. **Display summary**
   - Show total count of tasks this week
   - Show breakdown by day

## Output Format

```markdown
# This Week's Tasks

Week of: 2026-01-27 to 2026-02-02

---

## Friday, 2026-01-31 (2 tasks)

### [[client-presentation]]
- **Tags**: presentation, client

### [[deploy-to-staging]]
- **Tags**: deployment, development

---

## Saturday, 2026-02-01 (1 task)

### [[backup-database]]
- **Tags**: maintenance
- **Recurrence**: weekly

---

## Sunday, 2026-02-02 (0 tasks)

_No tasks scheduled_

---

## Summary
- **Total tasks this week**: 3
- **Days with tasks**: 2
- **Busiest day**: Friday (2 tasks)
```
