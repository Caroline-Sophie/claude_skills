---
name: review-fix-loop-setup
description: First-time setup of review-fix-loop in a repo. Checks the install, then drafts the repo's profile file and settles it with the maintainer.
disable-model-invocation: true
---

Give this repo a profile file, so every review-fix-loop run starts from the same facts. `../review-fix-loop/profile.md`, relative to this skill's base directory, defines the profile, its sources, and the file's layout: read it in full first.

You build a **draft** through steps 2 and 3, the maintainer rules on it in step 4, and only then does it become the file. An existing profile file is the starting draft: keep what the maintainer already wrote.

## 1. Check the install

The loop runs on three agent types: `review-fix-loop-orchestrator`, `review-fix-loop-reviewer`, `review-fix-loop-fixer`.

Done when the Agent tool offers all three (installed from a plugin, each carries the plugin's prefix, `<plugin>:<name>`). Otherwise stop here and name the missing ones: they ship with the plugin that carries this skill, or as files in `.claude/agents/` (this repo) or `~/.claude/agents/` (every repo), and load at the next session start.

## 2. Survey

Draft Components, Gate, and Issue tracker from the environment, in `profile.md`'s order.

Done when:

- every top-level path that git tracks sits under a component;
- each component has its standards and each kind of check, found or searched for through the whole order;
- every command resolves: its target, script, or binary exists;
- the gate is one candidate, or the alternatives with what each one covers;
- the issue tracker has a fetch route and a key pattern, or `none found`.

## 3. Draft the house rules

House rules are what the survey cannot find by looking, so draft **candidates** for the maintainer to rule on. Each candidate names its reader and its source:

- this session's memory of the project, when it has one: corrections and conventions the maintainer already gave;
- the code, for Correctness: how it runs concurrently, what state it persists and who else reads that state, which external systems it drives;
- the code, for Security: the threat model in three lines (the privilege the code runs with, the input that reaches it from outside its trust boundary, how callers are authenticated);
- the tooling, for Fixer: where the commit rules live, and what a cold checkout or a linked worktree needs before the checks run.

Done when every reader in `profile.md` has candidates or `none found`, and Security has its threat model.

## 4. Settle with the maintainer

Print the whole draft in the file's layout, each candidate with its source. Then ask in the same message:

- whether Components, Gate, and Issue tracker are right, and which gate when there are alternatives. Say that step 5 runs the gate once;
- per reader, what a newcomer's change gets wrong here that no doc or linter catches.

The reply is the ruling. What it leaves untouched stands as drafted.

Done when the maintainer has replied and every correction is in the draft.

## 5. Write and verify

Write the draft to `.claude/review-fix-loop-profile.md` at the working tree root. In a linked worktree where git ignores `.claude/`, write it in the main checkout, so every worktree resolves it.

Done when:

- every path in the file exists;
- the gate ran once, on the current HEAD against the default branch, and is green, or its failing output is in front of the maintainer;
- the maintainer has the file's path, whether git tracks or ignores it (it is theirs to commit), and the next step: `/review-fix-loop [base]`.
