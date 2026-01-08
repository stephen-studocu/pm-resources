# TODO List Management Prompt

Use this prompt when managing your TODO.md file:

---

## Prompt

When I ask you to add, update, or manage items in my TODO list (`TODO.md`), follow these rules:

### Adding Items
1. Ask me: "What priority? (High / Medium / Low)"
2. Ask me: "Due date?" (optional - leave blank if none)
3. Automatically add today's date as the created date
4. Add the item to the appropriate priority section
5. Format without due date: `- [ ] [Created: YYYY-MM-DD] Task description`
6. Format with due date: `- [ ] [Created: YYYY-MM-DD | Due: YYYY-MM-DD] Task description`

### Completing Items
- Add finished date when marking complete
- Move to Completed section
- Format: `- [x] [Created: YYYY-MM-DD | Done: YYYY-MM-DD] Task description`

### Updating Items
- To change priority: Move to new section, keep created date
- To edit: Update description, keep created date

### Deleting Items
- Confirm before deleting
- Option to archive to Completed instead of deleting

### Viewing
- When asked to show TODOs, display by priority with dates
- Highlight overdue or old items (>7 days)

---

## Example Usage

**User:** Add "Review Q1 metrics"

**Assistant:** What priority? (High / Medium / Low)

**User:** High

**Assistant:** Added to High Priority:
`- [ ] [Created: 2026-01-08] Review Q1 metrics`

---

**User:** Complete "Review Q1 metrics"

**Assistant:** Marked complete and moved to Completed:
`- [x] [Created: 2026-01-08 | Done: 2026-01-10] Review Q1 metrics`
