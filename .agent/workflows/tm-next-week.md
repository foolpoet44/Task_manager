---
description: Generate next week's task list
---

# Next Week's Tasks

This workflow generates a list of tasks due for next week.

## Steps

// turbo-all

1. **Calculate date range**
   - Get today's date
   - Calculate next Monday (start of next week)
   - Calculate next Sunday (end of next week)
   - Date range: next Monday to next Sunday

2. **Scan all task files**
   - Read all files in `Tasks/tasks/` folder
   - Parse YAML frontmatter
   - Extract: type, due date, completed status, tags

3. **Filter tasks for next week**
   - Due date >= start of next week AND due date <= end of next week
   - Not completed
   - Group by day of week

4. **Generate next-week.md file**
   - Create/overwrite `Tasks/next-week.md`
   - Organize by day of week (Monday to Sunday)
   - Show day name and date for each section

5. **Display summary**
   - Show total count of tasks next week
   - Show breakdown by day
   - Highlight busiest days

## Output Format

```markdown
# Next Week's Tasks

Week of: 2026-02-03 to 2026-02-09

---

## Monday, 2026-02-03 (3 tasks)

### [[sprint-planning]]
- **Tags**: meeting, planning
- **Recurrence**: biweekly

### [[review-pull-requests]]
- **Tags**: development, code-review

### [[update-roadmap]]
- **Tags**: planning, documentation

---

## Tuesday, 2026-02-04 (1 task)

### [[performance-optimization]]
- **Tags**: development, performance

---

## Wednesday, 2026-02-05 (0 tasks)

_No tasks scheduled_

---

## Thursday, 2026-02-06 (2 tasks)

### [[security-audit]]
- **Tags**: security, audit

### [[team-retrospective]]
- **Tags**: meeting, team

---

## Friday, 2026-02-07 (1 task)

### [[deploy-to-production]]
- **Tags**: deployment, production

---

## Saturday, 2026-02-08 (0 tasks)

_No tasks scheduled_

---

## Sunday, 2026-02-09 (0 tasks)

_No tasks scheduled_

---

## Summary
- **Total tasks next week**: 7
- **Days with tasks**: 4
- **Busiest day**: Monday (3 tasks)
- **Lightest days**: Wednesday, Saturday, Sunday (0 tasks)
```
