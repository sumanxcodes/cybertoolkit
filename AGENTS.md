# AGENTS.md — CyberToolkit

This file is read by any AI coding agent (Claude Code, Codex, Copilot, Cursor, Gemini CLI, etc.) at the start of every session. Keep it short. Detailed/task-specific instructions live in `agent_docs/` and are loaded on demand — see the pointer table below.

## What this project is
A client-side-first web app for encoding/decoding, hashing, encryption, and cryptanalysis utilities — a "CyberChef-lite." Full spec: `docs/REQUIREMENTS.md`.

## Non-negotiable rules (apply to every task, no exceptions)
1. **No server-side data flow for core operations.** All encode/decode/hash/encrypt logic runs in-browser. Only the WHOIS proxy (Phase 6) touches a backend, and even then no request content is logged — see `agent_docs/security_rules.md`.
2. **Every cryptographic/encoding operation must pass published test vectors before being marked done.** See `agent_docs/testing.md`. No exceptions for "looks right."
3. **Never render decoded/user-supplied content via `innerHTML` or `dangerouslySetInnerHTML`.** Text-node rendering only. See `agent_docs/security_rules.md`.
4. **No accounts, no server-side persistence, no telemetry.** The app is stateless by design (`docs/DECISIONS.md` #1).
5. **Don't start writing code for a new feature without an approved plan.** Follow the spec workflow below.

## Tech stack (summary — full detail in `docs/ARCHITECTURE.md`)
React (Vite) + Tailwind, Web Crypto API as primary crypto source, `crypto-js`/`node-forge` only for algorithms Web Crypto excludes, pure-function operations registry pattern (`/src/operations`), no backend except an optional WHOIS proxy in later phases.

## Workflow for every new feature
1. Create `specs/<YYYY-MM-DD>-<feature-name>/requirements.md` — pull the relevant slice from `docs/REQUIREMENTS.md`, don't restate the whole doc.
2. Draft `specs/<...>/plan.md` — implementation approach, files to touch, no code yet. **Stop and wait for human review/approval before implementing.**
3. Implement against the approved plan only.
4. Run and record test vectors in `specs/<...>/validation.md` — show actual command output, not just a claim that it passed.
5. Update `PROGRESS.md` (check the box).
6. Draft a short first-pass entry for `LEARNING_LOG.md` — the human will rewrite it in their own words; don't skip this step even though you assume it's "just for them."

## Pointer table — read only what's relevant to your current task
| File | When to read it |
|---|---|
| `docs/REQUIREMENTS.md` | Always, for the relevant section only — don't load the whole doc into every prompt |
| `docs/ARCHITECTURE.md` | Before touching project structure, build config, or adding a dependency |
| `docs/DECISIONS.md` | Before making any architectural choice that might already be settled |
| `agent_docs/code_conventions.md` | Before writing any code |
| `agent_docs/testing.md` | Before implementing any crypto/encoding operation |
| `agent_docs/security_rules.md` | Before implementing anything that renders user-supplied content |
| `agent_docs/building_the_project.md` | Before running build/dev/test commands |
| `PROGRESS.md` | At the start of a session, to know what's done and what's next |

## Human in the loop
The project owner is learning each feature while building it. Plans should explain *why*, not just *what* — the plan-review step is also the teaching moment. Don't skip straight to "done" without walking through the approach first.
