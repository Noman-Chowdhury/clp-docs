# ADR-003 — AI-driven development

Date: 10 Dec 2026 · Status: Accepted

## Decision
AI agents write the code. Humans own the documents, the review of each pull request and every decision.

## How
1. **Docs are the source of truth.** Agents implement only what `clp-docs` says. Missing behaviour → `open-questions.md`, never a guess.
2. **Rules travel with the code.** `clp/CLAUDE.md` and `clp/.claude/rules/*` hold the stack, conventions and the mandatory flow.
3. **Mandatory flow per change:** implement → tests in the same commit → independent `code-reviewer` agent → fix HIGH/MEDIUM → pull request → human review → merge.
4. **Independent review.** The reviewer agent is read-only and gets only the diff and the docs, not the author's reasoning.
5. **Vertical slices.** One requirement group at a time, demoable to the client.
6. **CI is the gate.** Lint, static analysis, tests, coverage floor and build must pass before merge.
