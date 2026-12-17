---
name: verify
description: >
  Prove a change works in the running local app, not only in typecheck and
  tests. Use when asked to verify, smoke-test or demo a change end to end,
  or before reporting a user-facing change as done.
---

# Verify

A **proof** is the change seen working in this worktree's own running app,
with **evidence** on disk that outlives the run. Done means: every feature
the change touches has a proof or a named skip, and its evidence is listed
in your report.

## Launch

Start the app the way the repo documents it (`CLAUDE.md`, README, package
scripts). If the app is already running, use it. When you start it, send
its output to a log file (`<dev command> > .verify-evidence/dev.log 2>&1`,
in the background; the folder gitignored first, see Evidence) and read
the log from the file: a terminal pane cannot be grepped and loses its
scrollback.

## Doctor

Before driving anything, check the app answers and that it is *this*
worktree's app: run the repo's health or doctor command if it has one, else
request the app's start page and read the log for startup errors. Fix what
it reports, or hand it to the user when it needs a human; repeat until
clean.

Several worktrees or a shared dev setup can put another stack behind the
same URL or database. Confirm the port, and the database the app talks
to, belong to this worktree before trusting what you see.

## Drive

For each feature the change touches, write down before driving:

1. **Sub-features**: the paths worth proving separately (approve and
   reject, empty and full, first run and repeat).
2. **How a user gets there**: the clicks from the app's start page.
3. **Preconditions**: the signed-in user, its role, the data it needs.

If the repo keeps verification notes per feature, follow them instead,
and fix them in the same PR when a label or flag no longer matches.

Then:

- **Sign in** with the project's local test user or seed data. Never type a
  real password or a production credential; if signing in needs one, it is
  a step for the user (see Reporting).
- **Set up state** with the repo's own seed scripts, CLI or fixtures, then
  see the result as a user does, in the browser tool.
- Every page the change renders text on: run the i18n check below in each
  language the app supports.

### Driving conventions

- Run setup commands one at a time and read their output in full.
- A command that writes runs as a dry run first when it offers one; save
  that output as evidence, then apply.
- A paid command (external API, LLM, scraping) runs as a dry run unless the
  user asked for the paid run in this session.
- Answer a gate, form or approval the way a user does: through the UI, or
  through a command that calls the same code path as the UI. A shortcut
  that writes only the final row skips the checks and side effects a user's
  action runs.
- Waiting on async UI or background jobs: poll the DOM or the command's
  output for the expected state; a few seconds of delay is normal.
- Check both the empty and the full state of a view. An empty view in an
  account with no data proves nothing; pick data that should show before
  judging.

## i18n check

If the app is localized: a raw key (`settings.saveButton`) or an unfilled
`{placeholder}` passes typecheck, tests and a glance at the default-language
page. Per page, switch the language the way the app does it (a setting, a
cookie, a URL segment), reload, then scan the visible text with a script
in the browser tool:

```js
() => {
  const text = document.body.innerText
  return {
    lang: document.documentElement.lang,
    rawKeys: [...new Set(text.match(/\b[a-z][A-Za-z0-9]*(\.[a-z][A-Za-z0-9]*){1,}\b/g) ?? [])]
      .filter((s) => !/\.(com|de|io|ai|json|ts|tsx)$/.test(s)),
    placeholders: [...new Set(text.match(/\{[A-Za-z_][\w.]*\}/g) ?? [])],
  }
}
```

Prefer a switch that changes nothing lasting for the user (a short-lived
cookie over the stored profile setting). Both lists empty in every language
→ pass. A hit in `rawKeys` is a lead, not a verdict: read it on the
screenshot (a domain or file name matches the shape too).

## Evidence

A quick look while driving: a snapshot or screenshot kept in the
conversation. Evidence: files under `.verify-evidence/<feature>-<sub-feature>/`
in the worktree root, numbered in run order (`01-dry-run.json`,
`02-apply.json`, `03-db.json`, `04-ui.png`). Make sure the folder is
gitignored before writing to it: it can hold real or personal data and
stays local.

Per proof, keep one artifact from each layer the change crosses: the
command or API output (as JSON where it offers it), the database rows (a
read-only query), the UI (screenshot plus the visible text as JSON).

## Reporting

Per feature the change touches, one line:

- **proved**: what was seen, at which layer, and the evidence paths.
- **skipped**: the reason (paid, broken on main, precondition missing) and
  what would unblock it.
- **needs a human**: a step only the user can take (a sign-in, a missing
  local config value, an account permission, reconnecting a tool). Name the
  exact command and where it runs: the chat prompt when its output is safe
  to share, the user's own terminal when it prints a credential. Then stop
  that feature; drive the rest.

## Cleanup

- Close the browser pages you opened.
- Leave the app running when the user started it; stop it when you did.
- State that outlives the run (records you created or consumed) goes into
  the report by id.
- Last step: list each evidence folder and confirm every file the report
  names still exists.
