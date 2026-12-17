---
name: ticket-flow
description: Find where a ticket stands in the user's workflow and name the next skill with its exact command.
disable-model-invocation: true
argument-hint: "[ticket key | issue number]"
---

# Ticket flow

Read [`WORKFLOW.md`](WORKFLOW.md) in full. It is the single source for the phases. Where tickets and specs live: [`../finish-ticket/TRACKER.md`](../finish-ticket/TRACKER.md).

1. **Find the ticket.** Use the argument; else the ticket key or issue number in the branch name or the conversation; else ask. No ticket: apply the guide's rule for small technical fixes.
2. **Gather the state**, read-only:
   - Ticket: its status and assignee.
   - Spec location: the spec issue (with a separate product tracker, the one that says `Refs <ticket key>`), the branch, its commits since the default branch, an open or merged PR and its review state.
   - This session: whether grilling, verify or review already ran.
3. **Place it**: the first phase whose "Done when" is not met.

Answer in at most six lines: the ticket and its title, the phase it is in with the evidence, the next step as name + exact command + why, and any on-demand skill from the guide that fits now. Run nothing.
