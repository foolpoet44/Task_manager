---
description: Process and organize files from import folder
---

# Clean Import Folder

This workflow processes files in the `import/` folder and moves them to appropriate locations based on their `type` field.

## Steps

// turbo-all

1. **Scan import folder**
   - Read all files in `Tasks/import/` folder
   - Parse YAML frontmatter from each file
   - Extract: type, due date, status, tags

2. **Validate each file**
   - Check if `type` field exists
   - Check if `type` is valid (task, idea, template, memory, bug)
   - Flag files with missing or invalid type

3. **Move files to appropriate folders**
   - **type: task** → `Tasks/tasks/`
   - **type: idea** → `Tasks/ideas/`
   - **type: template** → `Tasks/templates/`
   - **type: memory** → `Tasks/memories/`
   - **type: bug** → `Tasks/bugs/`

4. **Validate moved files**
   - For tasks: ensure `due` field exists
   - For ideas: ensure `status` field exists (or add default: "noodling")
   - For all: ensure proper YAML frontmatter format

5. **Generate import report**
   - List all processed files and their destinations
   - List files that couldn't be processed (with reasons)
   - Show summary statistics

## Output Format

```markdown
# Import Processing Report - 2026-01-30

## ✅ Successfully Processed (5)

### Tasks (2)
1. **new-feature-request.md**
   - Moved to: tasks/
   - Due: 2026-02-05

2. **bug-fix-urgent.md**
   - Moved to: tasks/
   - Due: 2026-01-31

### Ideas (2)
1. **product-improvement.md**
   - Moved to: ideas/
   - Status: noodling (auto-assigned)

2. **research-topic.md**
   - Moved to: ideas/
   - Status: someday

### Bugs (1)
1. **login-issue.md**
   - Moved to: bugs/

---

## ⚠️ Issues Found (2)

1. **untitled-note.md**
   - **Issue**: Missing `type` field
   - **Action**: Please add type field and re-run

2. **invalid-type.md**
   - **Issue**: Invalid type "project" (must be: task, idea, template, memory, bug)
   - **Action**: Update type field to valid value

---

## Summary
- ✅ Successfully processed: 5 files
- ⚠️ Issues found: 2 files
- 📁 Remaining in import/: 2 files

## Next Steps
1. Fix issues in remaining files
2. Re-run /tm-clean-imports
3. Verify moved files are in correct locations
```

## Validation Rules

### For Tasks
- **Required**: `type: task`, `due: YYYY-MM-DD`
- **Optional**: `tags`, `recurrence`, `completed`

### For Ideas
- **Required**: `type: idea`
- **Optional**: `status` (default: "noodling"), `tags`

### For Templates
- **Required**: `type: template`
- **Optional**: Any fields that will be used in the template

### For Memories
- **Required**: `type: memory`
- **Optional**: `tags`, `date`

### For Bugs
- **Required**: `type: bug`
- **Optional**: `priority`, `tags`, `status`

## Notes

- Files without valid `type` field remain in import/ folder
- The import/ folder serves as a staging area for triage
- Always review files before moving them from import/
