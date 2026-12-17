# Ticket workflow

The phases one ticket goes through, and the skill for each. Suggest the next one when a phase ends. `/csf:ticket-flow` finds the current phase for a ticket.

Where the ticket and the spec live, and the formats for each write: [`TRACKER.md`](TRACKER.md).

| # | Phase | Skill / action | Done when |
|---|---|---|---|
| 0 | Start | Ask which topic or ticket, see [`TRACKER.md`](TRACKER.md). Code work runs in a `claude -w` session | topic named; with a ticket, the ticket read in full |
| 1 | Decide | First three independent read-only agents, same brief: the whole ticket (description, every comment, every attachment, every linked work item with its own comments), how the codebase did it before, which rules apply (the repo's coding standards, nested `CLAUDE.md`, ADRs, the domain glossary), where each piece belongs, what to reuse, which tests. Compare them and re-check contradictions in the code. Then `/csf:grilling` on the open points (new domain words or an ADR-worthy decision: `/csf:grill-with-docs`). A flow, state or data path the user cannot yet explain back: `/archify` during the grilling | each agent lists every comment, attachment and linked item it read; every open question has an answer |
| 2 | Spec | Claude writes the spec, see [`TRACKER.md`](TRACKER.md). Then stop: building starts on the user's go | spec sections in the issue body |
| 3 | Build | `/csf:lean` (it applies codebase-design to new or reshaped modules). UI: `/csf:ui-variants` to pick a design, then `csf:ui-break` | lean's checks green |
| 4 | Prove | `/csf:verify` in the running app | change seen working |
| 5 | Review | `/csf:review-fix-loop` | report says READY |
| 6 | PR | `/csf:pr-ready`, then `/csf:pr` for the body | PR open |
| 7 | Finish | After merge: suggest marking the ticket done, see [`TRACKER.md`](TRACKER.md) | issue body says what was built and the issue is closed, or there is no ticket |

Notes:
- Phase 5: starting the skill is the user's OK for its fixer's commits (no push). Pass `origin/<default branch>` as base and the issue. If the repo has no review-fix-loop profile yet, `/csf:review-fix-loop-setup` creates one; that is the repo maintainers' call.
- A small, purely technical fix (dependency update, typo, small refactor: no product decision, nothing customers see) may run without a ticket: phase 0 is only the question, phase 7 has nothing to close. Anything with a product decision or a visible change needs a ticket; when unsure, ask the user.
- After phase 7: delete the ticket's plan and progress notes from memory. Keep lessons that prevent repeat mistakes: personal ones in a guide or skill, team ones as a proposed repo PR.
- Phases 3 and 5 may loop back to 1 when a new question comes up.
- One issue per PR; work that blocks each other belongs in the same issue and PR. A sister ticket touching the same code: once both branches have commits, `git merge-tree --write-tree HEAD <other-branch>`; on a shared function, propose a merge order.

## On demand

| When | Skill |
|---|---|
| retries, stale or missing data, parallel jobs, status changes that can interleave | `tla-model-check` (starts by itself) |
| a decision is made that others must know later | `/csf:to-adr` |
| the work is too big for one session | `/csf:to-tickets`; huge and foggy: `/csf:wayfinder` |
| stopping mid-ticket | `/csf:handoff` |
| a new concept to learn | `/csf:teach` |
| a message did not land | `/csf:wait-what` |
