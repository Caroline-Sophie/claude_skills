---
name: grilling
description: Asks you about a plan or idea, one decision at a time with a recommended answer, until every decision is made. Use when the user wants a plan challenged, says "grill me", "hinterfrag meinen Plan" or "lass uns das durchgehen".
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask **one question at a time**, always from the frontier: the one most other decisions hang off first. Then wait for the user's answer.

Format a question like so:

```
❓ **<question title>** (<n> open after this)

<context in two or three sentences: why this matters now>

<the options in plain words, using the domain glossary's terms; a flow, state change or data path gets a small diagram>

➡️ <your recommended answer, and why>
```

Word each question so "yes" accepts your recommended answer.

Each answer reshapes the tree: a settled decision pushes the frontier outward and unblocks questions that depended on it. Recompute the frontier before the next question.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so ask another frontier question while it runs. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Then show every decision in one list, each with its reason in one line, and ask whether this is the shared understanding. Do not act on it until the user confirms.
