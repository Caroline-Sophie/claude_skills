# Tickets and specs

## Where things live

Where tickets live is whatever the repo's `CLAUDE.md` or docs say (for example `docs/agents/issue-tracker.md`). If nothing says otherwise, one GitHub issue on the repo that changes holds both the ticket and its spec. Lasting decisions go in ADRs (`docs/adr/`), domain words in the glossary (`GLOSSARY.md`). Issue types, statuses and labels: as the repo's docs prescribe.

No personal data in tickets: no real names, addresses or other details of people the software is about.

Show every write to a ticket in full before sending; send only after the user's OK. Where `gh` is not allowed (the folder's or repo's `CLAUDE.md` says so) or not signed in to the repo's account, don't use it: ask the user to paste the issue, and give every write as ready-to-paste text with the issue's URL, for the user to post in the browser.

## Start (phase 0)

Unless the argument, the branch name or the conversation already names it, ask which topic or ticket this session works on.
- A ticket: read it in full, with every comment.
- Only a topic: a small technical fix runs without a ticket (see the note in [`WORKFLOW.md`](WORKFLOW.md)). Anything else: offer to draft an issue (title and description in the user's words); work starts once it exists.
- If the repo's docs ask to set an assignee or status on start, propose it; set it after the user's OK.

## Spec (phase 2)

Claude writes the spec from the decided points, in simple sentences and the words of the domain glossary. The sections go into the issue body, below the original description.

```
## Goal
## Decisions        (each with its reason; lasting ones link their ADR)
## Not in scope
## Done when        (checkable items)
## Open questions   (only if any are left)
```

Later spec changes update the issue body; the reason goes in a comment.

## Finish (phase 7)

The PR body says `Closes #<issue>` and lists what differs from the issue (see `/csf:pr`), so the merge closes the issue.

When there is a ticket, suggest marking it done once the PR is merged: draft the issue body updated to what was built, and, if the issue is still open or the tracker is not GitHub issues, its move to done. Post or close only after the user's OK. No ticket: nothing to do.
