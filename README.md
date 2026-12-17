# claude_skills

My own Claude Code skills, for every project, as a plugin marketplace. Origins and licenses: [`plugins/csf/PROVENANCE.md`](plugins/csf/PROVENANCE.md).

## Install

In Claude Code:

```
/plugin marketplace add Caroline-Sophie/claude_skills
/plugin install csf@claude-skills
```

Skills then show up as `/csf:<name>`. To use them in a project, commit a `.claude/settings.json` there like the one in this repo: it turns `csf` on for that project. Plugins to turn off only for yourself go in `.claude/settings.local.json`, which is not committed.

## Update

```
/plugin marketplace update claude-skills
```

## Skills

| Phase | Skill | What it does |
|---|---|---|
| Overview | `ticket-flow` | Where a ticket stands in the workflow, and the next step |
| Decide | `grilling`, `grill-with-docs` | Stress-test a plan until every decision is made |
| | `domain-terms-modeling` | Sharpen the glossary and record decisions as ADRs |
| | `codebase-design` | Vocabulary and tests for deep modules |
| Spec | `to-adr`, `to-tickets`, `wayfinder` | Write ADRs, split work into tickets, map large foggy work |
| Build | `lean` | Smallest complete change, then the checks |
| | `prototype`, `ui-variants` | Throwaway prototypes; compare UI variants |
| | `ui-design-eng`, `ui-break` | UI craft; break a UI with worst-case data |
| Prove | `verify` | See the change working in the running app |
| Review | `review-fix-loop`, `review-fix-loop-setup` | Reviewer and fixer rounds on a branch |
| PR | `pr-ready`, `pr` | Get the branch ready; write the PR body |
| Finish | `finish-ticket` | Update the spec and write the closing comment |
| Any time | `research`, `teach`, `handoff`, `wait-what` | Research to a file, learn a concept, hand off a session, clear up a misunderstanding |
| After a session | `retro`, `writing-for-agents` | Find what to improve in the agent's setup; how to write skills and CLAUDE.md |
