# CONCLAVE

**A human-supervised multi-model orchestration framework for creative research and design.**

CONCLAVE connects web AI models with Codex for execution, review, state persistence, and approval-gated workflows. It is designed for people who are tired of manually copying outputs between ChatGPT, Codex, Grok, and Claude.

## Current status

This repository is an alpha proof of concept (`v0.1.0-alpha`). The core `WEB_GPT ↔ CODEX` loop has been verified:

`WEB_GPT → CODEX execution → local state change → WEB_GPT verification → PASS`

Multi-model routing is not yet fully verified. Grok connectivity is blocked until login, Claude connectivity has not been exercised to conserve usage, and reviewer disagreement, session recovery, and browser failure recovery remain future tests.

## Repository layout

- `orchestrator/` — routing rules, human gates, model registry, prompts, and the verified PoC.
- `orchestrator/state.example.md` — resettable example state for public use.
- `orchestrator/history.example.md` — resettable example history for public use.
- `examples/bootstrap_poc/` — a generic, content-free workflow example.
- `docs/` — architecture and `CONTROL_BLOCK` protocol notes.

Runtime state such as `orchestrator/state.md`, `history.md`, `sessions.md`, inbox, and outbox files is intentionally ignored. Keep those files local; do not commit credentials, cookies, tokens, private conversation links, or personal project material.

## Safety model

WEB_GPT designs and verifies bounded work. Codex executes local instructions and persists state. Grok is the adversarial reviewer, Claude is an independent tie-break reviewer, and HUMAN retains authority over frozen-object mutations, architecture changes, research reopenings, major version changes, unresolved high-severity disagreements, bulk file operations, and account or billing changes.

See [docs/architecture.md](docs/architecture.md) and [docs/control_block_protocol.md](docs/control_block_protocol.md).

## License

MIT. See [LICENSE](LICENSE).
