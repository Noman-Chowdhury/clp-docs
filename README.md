# clp-docs — Laundry system design docs

This repository is the **source of truth** for the laundry system (first client: Laundry Room, Bashundhara R/A).
The code repository (`clp`) is written by AI agents **from these documents**. If a behaviour is not written here, it is not built.

## Documents

| File | What it holds |
|---|---|
| `00_overview.md` | Product, users, scope, principles, glossary |
| `01_requirements.md` | Requirements as user stories (`REQ-xx-nn`) with acceptance criteria |
| `02_basic_design.md` | Screens (`SCR-nn`), what each shows and does, linked to the design canvas |
| `03_domain_model.md` | Entities, fields, relations, constraints |
| `05_business_rules.md` | Rules (`BR-nn`): pricing, token, counting, payment, day-end |
| `06_state_transition.md` | State machines: order, task, payment — allowed and forbidden transitions |
| `07_role_permission.md` | Role × action matrix |
| `09_rtm.md` | Traceability: requirement → screen → API → test |
| `adr/` | Architecture decisions |
| `CHANGES.md` | Change requests and how a change flows into code |
| `open-questions.md` | What is not decided yet |

Planned, written when the backend starts: `api/openapi.yaml` (generated from the Laravel app by Scramble, then reviewed here).

## Rules for editing

1. Every change starts here, never in code first (see `CHANGES.md`).
2. IDs never change and are never reused. A removed requirement is marked `Removed (CR-nn)`, not deleted.
3. Unknowns go to `open-questions.md`, not into a guess.
4. Design canvas (screens): https://claude.ai/artifact/GMW2aT1bhXFjsoc4PF4fJF
5. Proposal for the client (plain language): https://claude.ai/artifact/FiFCezWHS22b47xvieRLdK
