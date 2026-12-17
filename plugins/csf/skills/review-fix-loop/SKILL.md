---
name: review-fix-loop
description: Review and auto-fix a branch, PR, or commit over up to 5 rounds of reviewer and fixer subagents, escalating only the calls outside the branch's intent, then walking the declined findings with the maintainer.
disable-model-invocation: true
argument-hint: "[base ref | PR number | commit SHA | A..HEAD], default: the default branch"
---

The loop runs inside a `review-fix-loop-orchestrator` subagent, so its rounds stay out of this session's context. Your whole job: launch it, carry the maintainer's decisions to it, and print what it hands back. Every message after the launch goes to that same orchestrator by SendMessage: its context holds the ledger, and a new Agent call would start the run over.

Installed from a plugin, each agent type carries the plugin's prefix (`<plugin>:review-fix-loop-orchestrator`): use the name the Agent tool lists.

## 1. Launch

Launch one `review-fix-loop-orchestrator`. Its prompt carries:

- the target, `$ARGUMENTS` verbatim, when that is non-empty. Leave it out otherwise: the orchestrator takes the default branch as base;
- this skill's directory as an absolute path (the briefs are in its `axes/`);
- the branch's intent in a sentence or two, when this session knows it (the issue, the goal). Leave it out otherwise: the orchestrator reads it from the commits;
- the spec source, when this session knows it: an issue key, a spec path, or a PR number. Leave it out otherwise: the orchestrator looks for one.

Done when the orchestrator hands back. Its first line says what came back.

## 2. Ask

Skip unless the first line is `ESCALATIONS`: findings the loop could not decide on its own.

Print every escalated finding in full, as handed back. Then ask one question per finding, up to 4 per AskUserQuestion call: the recommended fix (marked Recommended), each alternative fix, Skip, Defer. Collect every answer, then send all dispositions in one SendMessage.

Done when the orchestrator hands back its report.

## 3. Report

Print the report as it came: opening with `READY` or `NOT READY`, or the reason the target could not be pinned. When the report says `no profile file`, add one line: `/review-fix-loop-setup` writes one.

## 4. Walk the declined findings

Skip when the report lists no `declined` findings.

The report carries each declined finding in full: these are the judgment calls the loop chose to leave. Ask one question per finding, up to 4 per AskUserQuestion call, headed by its id and title: Apply (the recommended fix), each alternative fix, Skip. Each option's description says what that fix changes. "Other" lets the maintainer redirect a fix; carry their words as the chosen fix. Collect every answer, then send all choices in one SendMessage.

Done when every answer is Skip, or the orchestrator hands back its updated report and you have printed it.

## 5. Offer another pass

Skip when step 4 applied nothing.

Ask with AskUserQuestion: **Review again** (fixes from the walk can bring new findings, and a declined judgment call can turn out to be a bug) or **Done**. On Review again, SendMessage `REVIEW AGAIN` and go back to step 2 with what comes back.

Done when the maintainer picks Done.
