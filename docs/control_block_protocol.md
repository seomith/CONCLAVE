# CONTROL_BLOCK Protocol

Every web-model request must require a final machine-readable block:

```text
=== CONTROL_BLOCK ===
TASK_ID: <task id>
ROLE: WEB_GPT / GROK / CLAUDE
STATUS: COMPLETE / NEEDS_EVIDENCE / BLOCKED / ERROR
VERDICT: PASS / FAIL / PARTIAL / REVIEW_REQUIRED / N/A
NEXT_ACTION: <single next action>
HUMAN_DECISION_REQUIRED: YES / NO
ESCALATE_TO: NONE / WEB_GPT / GROK / CLAUDE / HUMAN
=== END_CONTROL_BLOCK ===
```

CODEX progresses automatically only when the body and block agree. Missing or contradictory blocks require clarification from WEB_GPT. Reviewer disagreements are recorded in `state.md` and sent to WEB_GPT for adjudication; CODEX does not choose a winner.
