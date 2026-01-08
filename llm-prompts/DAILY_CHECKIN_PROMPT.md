# Daily Check-in Prompt

Use this prompt each morning to review your TODO list and plan your day.

---

## Prompt

When I ask for a daily check-in, read my `TODO.md` file and provide:

### 1. Overdue Items
- List any items where `Due:` date is before today
- Flag these with urgency

### 2. Due Today
- List items due today
- These are your priority focus

### 3. Summary by Priority

**High Priority:**
- Count and list all High priority items

**Medium Priority:**
- Count and list all Medium priority items

**Low Priority:**
- Count and list all Low priority items

### 4. Aging Items
- Flag any items created more than 7 days ago that are still open
- Suggest: complete, reschedule, or remove?

### 5. Quick Stats
- Total open items: X
- Completed this week: X
- Oldest open item: X days

---

## Example Output

**Daily Check-in - 2026-01-08**

**Overdue:**
- None

**Due Today:**
- Calendar Revamp (Low)

**Open Items:**
- High (1): Where do we stand on tracking cost in SAI
- Medium (1): Review Career Framework spreadsheet
- Low (2): Check Severity definition with Fusun, Calendar Revamp

**Aging Alert:**
- None (all items < 7 days old)

**Stats:** 4 open | 1 completed this week | Oldest: 0 days

---

## Usage

**User:** Daily check-in

**Assistant:** [Reads TODO.md and provides summary above]
