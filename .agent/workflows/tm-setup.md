---
description: Initialize task management system structure
---

# Task Management Setup

This workflow sets up the task management system structure and verifies configuration.

## Steps

// turbo-all

1. **Verify Tasks folder structure exists**
   - Check that all required folders exist: tasks, ideas, templates, memories, bugs, completed, import
   - If any are missing, create them

2. **Verify configuration file**
   - Check `.agent/config/task-management.yaml` exists
   - Verify paths are correct
   - Display current configuration to user

3. **Create initial template files**
   - Create a basic task template in `Tasks/templates/`
   - Create a basic idea template in `Tasks/templates/`

4. **Create CLAUDE.md in Tasks root**
   - Add instructions for AI to use the manage-tasks skill
   - Include link format preference

5. **Display setup completion message**
   - Show folder structure
   - Show available workflows
   - Provide next steps

## Expected Output

```
✅ Task Management System Setup Complete!

Folder Structure:
  Tasks/
  ├── tasks/          (Tasks with due dates)
  ├── ideas/          (Projects without due dates)
  ├── templates/      (Reusable templates)
  ├── memories/       (Reference items)
  ├── bugs/           (Issues to fix)
  ├── completed/      (Archived tasks)
  └── import/         (Staging area)

Available Workflows:
  /tm-setup         - Run this setup again
  /tm-today         - Generate today's task list
  /tm-this-week     - Generate this week's tasks
  /tm-next-week     - Generate next week's tasks
  /tm-archive       - Archive completed tasks
  /tm-ideas         - List ideas by status
  /tm-clean-imports - Process import folder

Next Steps:
1. Create your first task using the manage-tasks skill
2. Run /tm-today to see your daily task list
```
