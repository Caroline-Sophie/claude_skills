---
name: pr-ready
description: >
  PR readiness checklist for the current branch. Use when the user says
  "pr-ready", "make this PR-ready", "review for PR", "PR checklist",
  or asks to prepare a branch for pull request submission.
---

# PR Readiness Review

Run against all commits on the current branch not on the base branch
(typically `origin/main`).

## 1. Identify scope

```bash
git log --oneline origin/main..HEAD
git diff --stat origin/main...HEAD
```

Three dots for `diff` (from the merge-base), two for `log`: a two-dot
diff on a branch behind main shows main's newer work as deletions.

List changed files. This is the review scope for all steps below.

## 2. Build checks

Run the checks the repo defines: the commands its `CLAUDE.md`, README,
package scripts (`package.json`, `Makefile`, `pyproject.toml`, …) and CI
workflow name. Typically:

- **Typecheck / compile**
- **Lint with autofix** on the changed paths
- **Lint as CI runs it**: read-only, whole repo, the exact command of the CI
  gate
- **Every custom check** CI runs (check scripts, fences, codegen-up-to-date)

When the local command differs from CI's, run CI's: a branch that passes
locally and fails the gate is not ready. Fix errors before continuing.

## 3. Code review

Read the repo's coding standards first (`CODING_STANDARDS.md`,
`CONTRIBUTING.md`, the root `CLAUDE.md`, or wherever the repo keeps them),
then check every changed file against every rule in them. Then the rules
of each touched package's own `CLAUDE.md`.

For every comment the diff adds, ask: could a type, a name, a check
script or a test carry this instead? Run any comment check the repo has;
it catches only the mechanical part.

For every symbol whose behaviour, signature or nullability the diff
changes, grep its name in comments and update the hits, also in files
the diff does not touch.

Also, for each changed file:

- **Clean code**: no dead code, no TODO/FIXME left behind
- **Dev-only features**: test/developer features gated behind the
  project's dev flag or role, not shipped to every user

## 4. Architecture review

Unless explicitly intended to change architecture:

- No new cross-package or cross-module imports violating dependency rules
  (see each package's `CLAUDE.md` or the repo's architecture docs)
- No new packages/modules without intent
- No existing constraints violated or weakened

## 5. i18n

If the project is localized:

- All user-facing strings go through the project's translation library,
  never hardcoded
- Keys present in every locale file
- Translations that interpolate a label read right for every value it
  can take (grammatical gender, case, plural)
- Numbers, currency, dates formatted for the locale
- LLM calls producing user-facing output respect the user's language
  setting

## 6. Navigation + Search

If the project declares its navigation in one place (a route registry
feeding the sidebar, search, shortcuts), never add a destination to one
surface directly.

Find new routes in scope with `git diff --name-only --diff-filter=A
origin/main...HEAD` over the project's route files.

For each new **static** route (no parameter segment), exactly one of:

- **Registry entry** with everything the registry asks for: URL, icon,
  label key in every locale, group, the role it requires if gated, and the
  search keywords a user would type beyond the label.
- **An explicit exemption** where the project keeps them, with a reason:
  only for sub-views, creation flows, redirects. "Forgot" is not a reason;
  a page someone navigates *to* belongs in the registry.

Also check:

- Removed/renamed route → registry entry updated, stale exemption removed
- The role on the entry matches the route's access gate: a mismatch shows
  an entry that 403s, or hides a page the user may open
- Any registry check the repo has passes (step 2); it rarely catches
  missing or poor keywords, so read those by eye

## 7. Loading states / skeletons

New pages or data-fetching components: do slow async loads show skeleton
UI? Check for missing `<Suspense>` boundaries or loading states.

## 8. LLM model selection

If LLM calls added/changed: was model choice deliberate?
(small=classification, mid=generation, largest=complex reasoning)
Latest model family constants used?

## 9. Design system compliance

For UI changes, verify against the project's design system doc or
component library conventions:

- No hardcoded color classes or values where the design system defines
  semantic tokens
- Cards, buttons, radius, shadows and font weights as the design system
  specifies
- Press feedback lives in the button primitives, not per call site; no
  `scale()` on `:hover`
- Numbers in tables/KPIs use `tabular-nums`

### Motion

Run the repo's motion check if it has one. Typical rules: no
`transition-all`, no `ease-in` on UI, no `transition-*` without a
`duration-*`, no `duration-*` without an `ease-*`; `ease-linear` only for
constant motion that maps a value rather than a state change (progress
bars, spinners).

A check that greps can miss files git or grep classify as binary (a stray
NUL byte); a check that reads every source file does not.

No grep finds these, so read them by eye on UI diffs:

- A `hover:` state with no `transition-*` at all. The defect is the absence
  of the token, which no grep for motion can surface.
- `transition-colors` next to a `ring-*` or a `shadow-*`. Tailwind implements
  both as `box-shadow`, which `transition-colors` does not cover: the border
  fades while the ring snaps in one frame.
- An animation moved onto a `::before` / `::after`. A
  `prefers-reduced-motion` block that names selectors, not elements, stops
  matching, and the animation keeps running.

## 10. Background job and event payloads

Find every new/changed:

- event send or job enqueue callsite
- event or job payload contract
- persisted step or job return value

and check each against the repo's rules on personal data in payloads and
logs. If the repo keeps an allowlist of fields next to the contract, it
must change deliberately in the same PR as the contract.

## 11. Report

Present checklist summary:

```
## PR Readiness

- [x] Typecheck passes
- [x] Lint passes
- [x] Job/event payloads and step outputs free of personal data
- [ ] i18n: missing key "foo" in de.json
- ...
```

Flag issues with file, line, and fix suggestion. Offer to fix
automatically where possible.
