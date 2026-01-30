---
description: List and organize ideas by status
---

# Ideas Management

This workflow lists all ideas organized by their status (in-progress, noodling, someday).

## Steps

// turbo-all

1. **Scan all idea files**
   - Read all files in `Tasks/ideas/` folder
   - Parse YAML frontmatter
   - Extract: type, status, tags, creation date

2. **Categorize ideas by status**
   - **In Progress**: Actively working on
   - **Noodling**: Exploring, might become in-progress
   - **Someday**: Interesting but not current priority
   - **No Status**: Ideas without status field

3. **Sort within each category**
   - Sort by most recently modified first
   - Show modification date

4. **Generate ideas report**
   - Display ideas grouped by status
   - Show tags for each idea
   - Include brief description if available

5. **Display summary statistics**
   - Count of ideas in each status
   - Total ideas
   - Suggest next actions

## Output Format

```markdown
# Ideas Overview - 2026-01-30

## 🚀 In Progress (2)

### [[ai-automation-system]]
- **Tags**: innovation, research
- **Last modified**: 2026-01-29
- Building AI-powered automation for repetitive tasks

### [[new-dashboard-design]]
- **Tags**: ui, design
- **Last modified**: 2026-01-27
- Redesigning main dashboard with modern UI

---

## 🤔 Noodling (3)

### [[blockchain-integration]]
- **Tags**: blockchain, exploration
- **Last modified**: 2026-01-25
- Exploring blockchain for data integrity

### [[mobile-app-version]]
- **Tags**: mobile, app
- **Last modified**: 2026-01-20
- Considering mobile app development

### [[api-versioning-strategy]]
- **Tags**: api, architecture
- **Last modified**: 2026-01-15
- Researching best practices for API versioning

---

## 💭 Someday (4)

### [[machine-learning-features]]
- **Tags**: ml, future
- **Last modified**: 2026-01-10

### [[internationalization]]
- **Tags**: i18n, global
- **Last modified**: 2026-01-05

### [[voice-interface]]
- **Tags**: voice, accessibility
- **Last modified**: 2025-12-20

### [[gamification]]
- **Tags**: engagement, fun
- **Last modified**: 2025-12-15

---

## ❓ No Status (1)

### [[random-idea]]
- **Tags**: misc
- **Last modified**: 2026-01-28
- _Status not set - consider categorizing_

---

## Summary
- 🚀 In Progress: 2 ideas
- 🤔 Noodling: 3 ideas
- 💭 Someday: 4 ideas
- ❓ No Status: 1 idea
- **Total**: 10 ideas

## Suggested Actions
1. Review "No Status" ideas and assign status
2. Consider promoting a "Noodling" idea to "In Progress"
3. Archive or delete stale "Someday" ideas
```

## Notes

- Ideas without a `status` field should be flagged for review
- Consider archiving ideas that haven't been modified in 6+ months
- Promote noodling ideas to in-progress when ready to commit
