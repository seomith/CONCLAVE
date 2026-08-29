# Architecture

CONCLAVE is a human-supervised workflow with a narrow division of authority:

1. **WEB_GPT** designs the next bounded task and performs final verification.
2. **CODEX** reads the task, executes local file work, validates results, and persists state.
3. **GROK** attacks claims and artifacts as an adversarial red-team reviewer when routed.
4. **CLAUDE** independently reviews disputed or conceptually ambiguous issues when needed.
5. **HUMAN** approves frozen-system mutations, architecture changes, research reopenings, major version changes, unresolved high-severity disagreements, bulk file operations, and account or billing actions.

The files are the memory boundary. `state.md` is the current state, `history.md` is append-only cycle history, and the example files provide resettable public templates. Use minimum sufficient context and never treat a working or superseded artifact as authoritative without an explicit checkpoint.

The normal cycle is:

`WEB_GPT design → CODEX execution → CODEX report → WEB_GPT verification → PASS / correction / reviewer route`
