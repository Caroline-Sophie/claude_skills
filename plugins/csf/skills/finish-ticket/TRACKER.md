# Tickets and specs

## Where things live

Where the ticket and the spec live is whatever the repo's `CLAUDE.md` or docs say (for example `docs/agents/issue-tracker.md`, which also holds the `gh` or tracker conventions). If nothing says otherwise, a single GitHub issue on the repo holds both the ticket and the spec, via `gh`.

Some projects split them: a separate product tracker holds the product view for everyone, and an issue in the spec location holds the technical spec. The steps marked "separate product tracker" below apply only then. Issue types, statuses and labels: as the repo's docs prescribe.

Show every write to a tracker or the spec location to the user in full before sending; send only after their OK.

## Start (phase 0)

Read the ticket. Then:
- Assigned to the user: nothing to do but move it to the tracker's in-progress status when it is still in backlog (if the tracker has statuses).
- Unassigned: propose "assign to the user + move to in progress", do both after their OK.
- Assigned to someone else: stop and ask the user.

## Spec issue (phase 2)

Claude writes it from the decided spec, in simple sentences and the words of the repo's domain glossary (`GLOSSARY.md` or wherever it lives). With a separate product tracker, it is a new issue in the spec location whose body starts with `Refs <ticket key>`. With a single issue, the spec sections go into that issue's body below the original description.

```
Refs <ticket key>   (separate product tracker only)

## Goal
## Decisions        (each with its reason)
## Not in scope
## Done when        (checkable items)
## Open questions   (only if any are left)
```

Later spec changes update the issue body; the reason goes in a comment.

## Finish (phase 7)

Spec issue: update the body to the built state, then a comment linking the PR. Close it only after merge.

Closing comment for readers outside engineering (product, support, sales). Product decisions and what users see, with real numbers where they help; no file names, functions or technical design. With a separate product tracker, it goes on the product ticket. With a single issue, it goes on that issue and is the comment linking the PR.

```
**<Title in plain words>**

**What changed:** <2–4 sentences: what users see or get now>

**Why:** <the product reason, in the ticket's own words>

**Acceptance criteria:** <each criterion of the ticket: ✅ met, or ❌ not met and why>

**Different from the ticket:** <each product decision taken during the work and its reason, or "Nothing">

**Live:** <"Yes, since <date>" after merge and deploy, else "Not yet, in review">

PR: <url> · Spec: <issue url>
```

Move the ticket to its done status (if the tracker has one) only after the PR is merged.
