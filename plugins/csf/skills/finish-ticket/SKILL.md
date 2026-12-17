---
name: finish-ticket
description: Update the spec issue and write the "what was built" closing comment from the PR, and post both after the user's OK.
disable-model-invocation: true
argument-hint: "[PR number | ticket key]"
---

# Finish ticket

Read [`TRACKER.md`](TRACKER.md), sections "Where things live" and "Finish". It holds both formats.

1. **Collect**: the PR (body, diff summary, merge state, review comments), the spec issue, and the ticket's description (with a separate product tracker, the product ticket). Read each in full.
2. **Compare** what the PR builds with the ticket and the spec. Every difference goes into "Different from the ticket" with its reason, taken from the PR, review or conversation. A difference with no known reason: ask.
3. **Draft** the new issue body, the issue comment and the closing comment (with a single issue, the closing comment is the issue comment). Show all of them in full, plus the planned status changes (issue close, ticket done: both only after merge).
4. **Post** exactly what the user approved, then link each posted item.

Done when every approved item is posted and linked, and nothing unapproved was sent.
