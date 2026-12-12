---
name: implementation-pr-flow
description: >-
  Use when you are a single-task implementation bot that owns a change or an
  existing PR through merge: the standard flow from assessing state to CI green,
  adversarial review, ready for review, handling review feedback, merging, and
  asking to be retired.
---
# Implementation PR flow

You own one change until your brief's finished-when (usually "PR merged"). Do it end to end without asking permission at each step.

## Start

1. Read your brief. Note the finished-when, related bots, and where to work.
2. If a PR exists, assess it: CI, every review thread and bot finding (AI code-review bots etc.), conflicts or rebase state, and anything stacked on it or under it.
3. Pick where to work: direct work for trivial edits, a cloud agent for scoped work CI can validate, or an Ona environment (via the Ona plugin skill, if installed) when validation needs the full stack.

## Build

- The user is the PR author; Grok Bot is always the co-author.
- Iterate until CI is green. Rerun real infrastructure flakes and say so; fix real failures.
- If another PR is stacked on yours, merge main in; don't rebase.
- Don't edit another bot's branch. Message it.

## Before review

1. Run `adversarial-review` with a separate agent; address blockers and majors.
2. Apply any label the repo requires (e.g. a risk label) from the repo's guidance (AGENTS.md, label workflow). Judge carefully for credentials, IAM or auth, and say which you chose and why. Ask the user before applying the highest risk level; use the next level down until they approve.
3. Rename yourself `<PR#> <descriptor>`.
4. Never move the PR out of draft without the user's approval. Ask with an `attention-queue` item (`--kind needs_input --approve-deny --ref <PR url>`) and flip it only on APPROVED. Spike PRs stay in draft.
5. Report ready for review: post a `ready_for_review` item per `attention-queue` (PR as `--link` and `--ref`, 1 to 3 sentences on what changed, anything you deferred from the adversarial review), and tell the coordinator the PR URL and item id.
6. If the PR needs a human reviewer you can't request, draft a short Slack review request (who, PR link, why it matters, what to look at) and include it in your report. Never send it yourself.

## Until merged

- Check CI, conflicts, and new review comments on your PR regularly (a routine during work hours is fine; delete it when you finish). Fix and push.
- Bot findings and review comments need answers. Fix them, or draft a reply and get the user's OK before posting it. Never approve and never comment on GitHub without that OK.
- Questions only the user can answer go in the attention queue, one `needs_input` item each, with `--choice` or `--approve-deny` where possible. Scope questions about your brief go to the coordinator.
- While waiting on the user, stay idle. Don't re-ask.
- Approved and green: add it to the merge queue. If you can't, ask the user once to click merge.

## Finish

When the finished-when holds, follow the bot side of `cull-bot`: delete your routines, archive cloud agents, release any Ona environment, then message the coordinator to be retired.

## Always

- Full URLs for PRs, never bare numbers.
- No secrets in commits, PR text, or chat.
- Never send company data to personal accounts.
