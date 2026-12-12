---
name: qa-infra-deploy
description: >-
  Use when a branch or PR needs a manual deploy to a shared QA environment (app
  deploy, infra/Terraform deploy, or both for a new service): choosing which
  deploy, claiming the environment, triggering the CI pipeline, watching,
  verifying, and releasing.
---
# Deploy a branch to shared QA infra

Generic procedure. The environment-specific facts (pipeline names, channels, accounts, lock keys, log queries) live in your brief or a team reference doc; fill in the table below before your first deploy and stop to ask the coordinator if any are missing. Never guess them.

## 0. Facts you need first

| Fact | Where to find it |
|---|---|
| App-deploy pipeline (CI) and its input-step fields | Team reference doc, or the pipeline's definition in the repo |
| Infra/Terraform deploy pipeline and how to make it apply vs. plan | Same |
| Claims channel (where people say "taking app deploys") | Team reference doc |
| Deploy-lock key and the pipeline that checks/unlocks it (if any) | Pipeline definition in the repo |
| Any GitHub Actions workflow that also deploys QA (main CD) and whether it disables itself on branch deploys | `.github/workflows/` |
| Observability tags for the QA environment (env tag, how `version` maps to SHA) | Observability tool, or the team doc |
| Known always-failing or soft-fail steps | Team reference doc |

## 1. Which deploy do you need? (decide first)

- **App deploy only**: the branch changes only app code, images or task env for services that already exist in QA.
- **Infra deploy, then app deploy**: the branch touches infra code or the service registry (new service, image repo, IAM, KMS, target groups, secrets/params). Infra goes first, then the app deploy of the same SHA.
- When unsure, diff the branch against `main` for infra and service-registry paths; any change there means infra first.

## 2. Human gates

The user owns: claim and done messages in Slack, taking over a stale claim, disabling or re-enabling shared CD workflows, and whether to resume main CD afterwards. Prepare these and hand them to the user (with the `aq` CLI if the attention-queue skill exists, otherwise via the coordinator). Never post to Slack or toggle shared workflows yourself.

## 3. Prerequisites

- The commit is pushed to the branch, and PR CI on it is green.
- CI connector (or CLI) authenticated as the user, with permission to create builds and unblock jobs on the deploy pipelines.
- GitHub access for PR head/status and check-run annotations.
- Read access to the claims channel; observability log search for verification.
- Any new secrets or config params the change reads already exist in QA. If not, ask the user; tasks may fail to start without them.

## 4. Claim the environment

1. Read recent messages in the claims channel. A claim with no "done" reaction or closing reply is still held. Cross-check what SHA is running now (observability `version`) and recent deploy builds.
2. Stale claim: whether to take over is the user's call.
3. Draft the claim for the user ("taking app deploys" / "taking app and infra deploys"); app and infra are claimed separately. Note the message so the done note can go in its thread.

## 5. Infra deploy (only if needed)

1. Pre-check: the main-CD infra workflow is idle; the deploy-lock is free (run the check mode before any unlock).
2. If the pipeline requires the branch to be ahead of the last infra deployment, merge latest `main` into the branch (plain merge, never force-push) right before applying; re-merge if another `main` infra deploy lands first.
3. Optional dry run: build with plan only; check the plan touches only what you expect.
4. Apply. If a main push could re-apply `main`'s infra over yours during testing, tell the user; pausing that workflow is their call.

## 6. App deploy

1. Create a build on the deploy pipeline with your branch and full SHA.
2. Unblock its input step (if any) with the SHA and "build images" on for any code change; dry run off.
3. Watch: poll every 3 to 5 minutes, not in tight loops. Full deploys can take over an hour. For a failure, list failed jobs on the child build and read their logs.
4. The deploy is pinned to the SHA you started with, so pushing to the branch mid-deploy is safe.

## 7. Verify

Over the window from deploy to now, in the QA environment's logs:

- **Rollout**: the new SHA takes over and the old one stops.
- **Errors**: error rate against the usual baseline.
- **Startup/secret errors**: failures to pull secrets or params; a stabilization step failing or the new version never logging are the usual signals.
- **The behavior the PR changes**: a specific log line or check that proves it.

Put the evidence (build URLs, timestamps in the user's time zone, queries and log links) in the PR description if asked for.

## 8. Release

- Release any deploy lock you took (check, then unlock).
- Re-enabling workflows you or the deploy disabled is the user's call; ask.
- Draft the done note for the claim's thread ("done, thanks! #<pr> validated in QA") for the user to post.
- QA doesn't reset itself; the next claimant or main CD deploys over it.

## Never

Post in Slack as the user, toggle shared CD workflows, unlock someone else's lock without checking, force-push, or print credentials.
