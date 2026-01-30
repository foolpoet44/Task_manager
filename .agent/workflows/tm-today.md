---
description: Generate today's task list with overdue and current tasks
---

# Today's Tasks

This workflow generates a comprehensive list of tasks for today, including overdue items and in-progress ideas.

## Steps

// turbo-all

1. **Get current date**
   - Store today's date in YYYY-MM-DD format

2. **Scan all task files**
   - Read all files in `Tasks/tasks/` folder
   - Parse YAML frontmatter from each file
   - Extract: type, due date, completed status, recurrence, tags

3. **Filter tasks for today**
   - **Overdue tasks**: due date < today AND not completed
   - **Due today**: due date = today AND not completed
   - **In progress ideas**: type = idea AND status = in-progress

4. **Generate today.md file**
   - Create/overwrite `Tasks/today.md`
   - Include sections:
     - 📌 Overdue Tasks (sorted by due date, oldest first)
     - 📅 Due Today (sorted by priority/tags)
     - 💡 In Progress Ideas
     - (Optional) 📚 Research Digest (if research_system integration enabled)

5. **Archive completed tasks**
   - Move completed one-time tasks to `Tasks/completed/`
   - Skip recurring tasks

6. **Normalize date formats**
   - Ensure all dates in task files are in YYYY-MM-DD format
   - Update any non-standard formats

7. **Display summary**
   - Show count of overdue, due today, and in-progress items
   - Provide path to generated file

## Output Format

The generated `today.md` file should look like:

```markdown
# Today's Tasks - 2026-01-30

## 📌 Overdue Tasks (2)

### [[implement-api-endpoint]]
- **Due**: 2026-01-28
- **Tags**: development, urgent
- **Overdue by**: 2 days

### [[write-documentation]]
- **Due**: 2026-01-29
- **Tags**: documentation
- **Overdue by**: 1 day

---

## 📅 Due Today (3)

### [[team-meeting]]
- **Tags**: meeting, weekly
- **Recurrence**: weekly

### [[code-review]]
- **Tags**: development

### [[update-dependencies]]
- **Tags**: maintenance

---

## 💡 In Progress Ideas (1)

### [[ai-automation-system]]
- **Status**: in-progress
- **Tags**: innovation, research

---

## Summary
- 📌 Overdue: 2 tasks
- 📅 Due Today: 3 tasks
- 💡 In Progress: 1 idea
- **Total**: 6 items
```

## Notes

- Use the link format specified in config (obsidian or markdown)
- Recurring tasks should never be archived
- If a task is completed, update its `completed` field with today's date
