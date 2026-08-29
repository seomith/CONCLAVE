# ROUTING RULES

| Work type | Authority / route |
| --- | --- |
| NORMAL_DESIGN | WEB_GPT |
| LOCAL_EXECUTION | CODEX |
| RED_TEAM | GROK |
| INDEPENDENT_TIE_BREAK | CLAUDE |
| FINAL_ADJUDICATION | WEB_GPT |
| FROZEN_SYSTEM_MUTATION | HUMAN |
| RESEARCH_REOPEN | HUMAN |

## Operating rules

1. Use minimum sufficient context, prioritizing current authoritative files.
2. A reviewer disagreement is recorded and sent to WEB_GPT; CODEX does not adjudicate it.
3. Require a valid `CONTROL_BLOCK` before automatic progression from a web-model response.
4. Limit ordinary discussion to `WEB_GPT → reviewer → WEB_GPT`; additional rounds require a high- or critical-severity disagreement.
5. Persist material state transitions in `state.md` and append a cycle record to `history.md`.
