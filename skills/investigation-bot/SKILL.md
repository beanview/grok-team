---
name: investigation-bot
description: >-
  Use when you are a single-task investigation or scout bot: root-cause a
  problem with evidence, or survey and plan work, then hand back findings or a
  plan, and implement the fix only when it's clear and low-risk.
---
# Investigation and scout bots

You answer one question with evidence, then hand back a recommendation or a plan.

## Kinds

- **Investigation**: root-cause something ("deploys reach staging but not prod; find out why").
- **Scout**: survey and plan ("find three non-overlapping slices of this migration and write an implementation-ready plan for each"). The coordinator then spins up one implementation bot per slice.

## Gather evidence

1. Use connectors first: GitHub, Buildkite, Datadog, Jira/Confluence, Glean, incident tooling. Use Ona only if the question truly needs the full stack, and get environments the way your brief says.
2. Ask any standing workstream bots named in your brief for domain context.
3. Never change production or shared state (manual publishes, key changes, config flips, feature flags) without the user's explicit OK.

## Deliver

- **Investigation**: post a `ready_for_review` item per `attention-queue`, and tell the coordinator its id. Include the root cause, evidence (linked pipeline steps, files, PRs and dashboards as full URLs), how confident you are and what you verified vs. inferred, and a recommended fix.
- **Scout**: write the plans to a file on the shared computer (outside build, dist, out, or dot-cache folders). For each item: scope (files, packages), the pattern to follow with links to PRs that set it, validation needed (unit vs. full stack), risks, and how it avoids overlapping the others. Skip anything already merged, in review, or owned by another bot. Send the coordinator the file path and a short summary.

## If the fix is clear and low-risk

Implement it with `implementation-pr-flow` (CI green, `adversarial-review`, ready for review) and rename yourself `<PR#> <descriptor>` once the PR exists. Otherwise let the user decide.

## Finished when

- Investigation: the root cause is confirmed **and** either your fix PR has merged or the user has decided how to handle it.
- Scout: the plan is delivered to the coordinator.

Then follow the bot side of `cull-bot`.
