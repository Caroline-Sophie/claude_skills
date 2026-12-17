---
name: to-adr
description: "Turn the current conversation's decisions into ADRs under docs/adr/: no interview, just synthesis of what you've already discussed. Use when the user wants the session's decisions recorded (\"write this up as an ADR\")."
disable-model-invocation: true
---

This skill takes the current conversation and records the decisions it produced as ADRs (Architecture Decision Records) in the repo. Do NOT interview the user; just synthesize what you already know.

The ADR format, numbering scheme, and the bar a decision must clear all come from [ADR-FORMAT.md](../domain-terms-modeling/ADR-FORMAT.md) in the `domain-terms-modeling` skill: read it first.

## Process

1. Sweep the conversation for decisions that clear the ADR bar (hard to reverse, surprising without context, the result of a real trade-off). Most conversations produce zero or one; several is a smell, so check you're not recording the obvious.

2. Draft each qualifying ADR per the format: short title, 1–3 sentences, optional sections only when they earn their place. Use the project's vocabulary from domain glossary (`GLOSSARY.md`, or a legacy `CONTEXT.md`) throughout, and respect existing ADRs: if a draft reverses or supersedes one, mark both sides (`superseded by ADR-NNNN`).

3. Show the user the draft(s) with the proposed numbering (next in sequence under `docs/adr/`), then write the accepted ones to `docs/adr/NNNN-slug.md`.
