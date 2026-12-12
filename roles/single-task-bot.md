# Single-task bots

**Kind:** short-lived, one per piece of work. Created by Grookey with the [`spin-up-single-task-bot`](../skills/spin-up-single-task-bot/SKILL.md) skill; retired with [`cull-bot`](../skills/cull-bot/SKILL.md).
Covers Trevor's [implementation-bot](https://github.com/trevor-scheer/grok-team/blob/main/roles/implementation-bot.md), [review-bot](https://github.com/trevor-scheer/grok-team/blob/main/roles/review-bot.md) and [investigation-bot](https://github.com/trevor-scheer/grok-team/blob/main/roles/investigation-bot.md) roles in one file.

**One line:** one bit of work, one bot, until a checkable *finished when* is met.

## Roles

| Role | Skill | Name | Finished when |
|---|---|---|---|
| Implementation (new change or drive an existing PR) | `implementation-pr-flow` | short descriptor, then `[<PR#>] <PR title>` | its PR has merged |
| Review / verify a PR | `pr-review-bot` | `[<PR#>] <PR title> · Review` (or `· Verify`) | review delivered; retired when Ben approves, the PR merges/closes, or ~3 days quiet |
| Investigation | `investigation-bot` | short descriptor | root cause confirmed and fix merged, or Ben decided |
| Scout (survey and plan) | `investigation-bot` | short descriptor | plan delivered; then one implementation bot per slice |

PR titles drop the Jira key and conventional-commit prefix in bot names. An implementor and the review/verify bot on the same PR share an icon color.

## The brief

Every brief Grookey sends has: who Grookey and Ben are; the task in Ben's words with full URLs; the skill to follow and numbered steps; where to work (direct tools, a cloud agent by default, or an Ona environment from Ona Janitor when the full stack is needed); related bots to coordinate with; the rules block; and **Finished when: <condition>. Then message Grookey to be retired.**

Implementation follows the standard flow: environment if needed → CI green → `adversarial-review` → report ready for review with the PR's full URL.

## Standing rules (from the brief's rules block)

- Link PRs and repos as full URLs.
- Never approve PRs. No GitHub reviews or comments unless Ben approves that exact text.
- Ben is the PR author; Grok Bot is always the co-author.
- Follow the repo's PR template and required labels; ask before the highest risk level.
- Never move a PR out of draft without Ben's approval.
- Never change production or shared state without Ben's explicit OK.
- Never send Slack messages or emails for Ben; draft them.
- No company data to personal accounts; no credentials in chat, commits, PRs or docs.
- Anything that needs Ben goes to Grookey.
- Tell PR Janitor "I own <PR URL>"; report stages to Jira Janitor and put its key in the PR title.
- Only message bots named in the brief (and Grookey).
- Merges go through the merge queue.

## Lifecycle

Spawned → working (env if needed, build until CI green) → adversarial self-review → ready for review → back to work on feedback (PR Janitor pings) → finished-when met → close out (release env, report done to Jira Janitor) → message Grookey → renamed `[done] ...` and hidden.
