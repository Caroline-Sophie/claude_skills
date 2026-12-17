---
name: ticket-flow
description: Shows which step a ticket or topic is at (decide, spec, build, prove, review, PR, finish) and which skill to run next.
disable-model-invocation: true
argument-hint: "[issue number | topic]"
---

# Ticket flow

Read [`WORKFLOW.md`](WORKFLOW.md) in full. It is the single source for the phases. Where tickets live and how to read and write them: [`TRACKER.md`](TRACKER.md).

1. **Find the ticket.** Use the argument; else the issue number in the branch name or the conversation; else ask which topic or ticket. Only a topic: place it anyway, using the guide's rule for work without a ticket.
2. **Gather the state**, read-only:
   - Ticket: open or closed, and whether its body has the spec sections.
   - Work: the branch, its commits since the default branch, an open or merged PR and its review state.
   - This session: whether grilling, verify or review already ran.
3. **Place it**: the first phase whose "Done when" is not met.

Answer in at most six lines: the ticket and its title, the phase it is in with the evidence, the next step as name + exact command + why, and any on-demand skill from the guide that fits now. Run nothing.
