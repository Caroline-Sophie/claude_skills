# Profile

The **profile** is what the loop knows about a repo.

## Fields

- **Components**: the path prefixes that have their own toolchain or written standards (a service, a package, an app). A file belongs to the component with the longest matching prefix, and a component at `.` catches the rest: a repo with a single toolchain is that one component. Each carries its **standards**, the docs that hold its written rules, and its **checks**, the commands that format, lint, type-check, and test it.
- **Gate**: the commands a branch must pass before it merges: the repo's pre-merge target when it has one, otherwise what CI runs on a merge request, in local form. A gate only verifies (build, lint, type-check, test). Anything that publishes, deploys, or installs to the system stays out of it. `<base>` in a command stands for the run's base ref.
- **Issue tracker**: where the repo's issues live, how to fetch one by key (the doc that says, or a command such as `gh issue view <n>`), and the key pattern (`ABC-123`, `#123`). With none, the spec comes only from files and PR descriptions.
- **House rules**: what the repo's docs and configs leave unsaid: unwritten conventions, runtime invariants, the threat model, tooling gotchas. Each belongs to one reader: an axis (Standards, Correctness, Security, Spec) or a role (Reviewer, Fixer, Orchestrator).

## Sources

The **profile file**, `.claude/review-fix-loop-profile.md`, is the repo's own statement of its profile, and it wins. House rules exist nowhere else.

A field the file leaves out, or every field when the repo has no file, comes from the **environment**. Search in this order, and let the first source that answers a field settle it:

1. the agent docs (`CLAUDE.md`, `AGENTS.md`, `docs/agents/`) and the docs they point at;
2. the contributing guide;
3. the task runner (Makefile, justfile, package scripts);
4. the CI config.

Paths are relative to the working tree root. In a linked worktree, a path missing there (untracked agent config) resolves against the main checkout.

## Profile file layout

One heading per field or reader. A reader with no house rules has no heading.

```markdown
## Components

- `<path>/`: <what it is>
  - standards: `<doc>`, `<doc>` (<section>)
  - checks: format `<command>`; lint `<command>`; type-check `<command>`; test `<command>`

## Gate

`<command>`

## Issue tracker

<where issues live>; fetch: <doc or command>; keys: `<pattern>`

## Standards

<unwritten conventions, grouped by component>

## Correctness

<runtime invariants>

## Security

<the threat model, then what to look for>

## Spec

<where requirements really live, how to read them>

## Reviewer

## Fixer

## Orchestrator
```
