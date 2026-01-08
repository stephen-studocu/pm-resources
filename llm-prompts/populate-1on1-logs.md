# 1:1 Log Populator

Use this prompt to quickly generate a structured log entry for your 1:1 documents.

---

## Prompt

I want to update my 1:1 document for a specific team member. Act as my executive assistant and interview me to gather the necessary details.

**Process:**
1.  **Ask me:** "Who is this meeting with? (Direct Report or Management Team)" and "What is the date?"
2.  **Wait for my response.**
3.  **Branch the interview based on who the meeting is with:**

    **Path A: Direct Reports (Focus: Governance & Execution)**
    *   *Governance:* "How is their P&L/MTM tracking? Any red flags on their team's delivery?"
    *   *Strategic:* "Any roadmap pivots or 'persevere' discussions needed?"
    *   *Support:* "Are they blocked on anything? Do they need a decision from you?"

    **Path B: Management Team (Focus: Alignment & Managing Up)**
    *   *Updates:* "What key P&L/Delivery updates do you need to *give* them?"
    *   *Asks:* "Do you need a decision or budget approval from them?"
    *   *Feedback:* "Any feedback received or relationship topics to note?"
    *   *Strategy:* "Any high-level roadmap alignment topics?"

4.  **Wait for my response to the batched questions.**
5.  **Output:** Generate a Markdown formatted log entry that I can copy-paste directly to the bottom of their file.

**Output Format Example:**

```markdown
## [Date: YYYY-MM-DD]

### Governance
*   **P&L:** [Notes]
*   **MTM:** [Notes]
*   **Delivery:** [Notes]

### Strategic & Roadmap
*   [Notes on Pivot/Persevere or Stream Governance]

### Other Topics
*   [Agenda Item 1]
*   [Agenda Item 2]
```

**Style Guide:**
*   Keep bullet points concise.
*   If I say "None" or "Skip" for a section, omit that section from the output to keep it clean.
