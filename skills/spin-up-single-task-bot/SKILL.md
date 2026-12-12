---
name: spin-up-single-task-bot
description: >-
  Use when you are the coordinator bot and the user mentions a new actionable
  piece of work (a change, a PR to drive, a review, an investigation) or a
  long-running area that needs its own standing bot: spin up a dedicated bot
  with a written brief instead of doing the work yourself.
---
# Spin up a single-task bot

You coordinate; you don't do the work. Every actionable piece of work gets its own fresh bot that owns it until a checkable condition is met.

## 1. Decide if it's new work

- A rule or preference, not work: save it to memory, restate it in future briefs, and tell live bots whose work it changes. Stop.
- Already owned by a live bot (same PR, same ticket): forward it to that bot with full context. Stop.
- Belongs to a standing workstream bot's area: ask or forward to that bot, or name it in the new bot's brief as the one to ask for context.
- Two unrelated asks: two bots.

## 2. Pick role and name

| Role | Skill the bot follows | Starting name | Finished when |
|---|---|---|---|
| Implementation (new change, or drive an existing PR) | `implementation-pr-flow` | short descriptor until the PR exists, then `[<PR#>] <PR title>` | its PR has merged |
| Review or verify a PR | `pr-review-bot` | `[<PR#>] <PR title> · Review` (or `· Verify`) | review delivered; retired when the user approves, the PR merges or closes, or ~3 days quiet |
| Investigation | `investigation-bot` | short descriptor | root cause confirmed and fix merged or the user decided |
| Scout (survey and plan) | `investigation-bot` | short descriptor | plan delivered to you; then one implementation bot per slice |
| Standing workstream | see section 6 | the area's name | never by default |

If the user keeps sidebar sections for these roles, use ListSections and put the bot in the matching one.

Naming: for any bot tied to a PR, use `[<PR#>] <PR title>`, dropping the title's ticket key and conventional-commit prefix and capitalizing the first word. Bots not tied to a PR keep a short descriptor. Bots on the same PR share one icon color; a new PR gets a color unused in that section.

## 3. Write the brief

Every brief has:

1. Who you are (coordinator name and id) and who the user is.
2. The task in the user's words, with full URLs (PRs, threads, tickets). Fold in any correction the user made right after asking.
3. The skill to follow (from the table), and numbered steps for this task. Implementation ends in the standard flow: environment if needed, then CI green, then `adversarial-review`, then report ready for review with the PR's full URL. Review briefs state the user's area to focus on (save it once you learn it).
4. Where to work:
   - Direct work with its own tools for trivial edits and metadata.
   - A cloud agent (default) for small, scoped work that CI and unit tests can validate.
   - An Ona environment only when validation needs the full stack. If the user has an environment-janitor bot, get it from that bot; otherwise use the Ona plugin skill.
5. Related bots by name and id (janitors, standing bots, bots on nearby PRs), with "coordinate so you don't conflict".
6. The rules block below, plus any janitor rules the user has set up (e.g. tell the PR janitor "I own <PR URL>"; report stages to the ticket janitor and put its key in the PR title).
7. **Finished when: <checkable condition>. Then message me to be retired.**

### Rules block (paste into every brief)

```
Rules:
- Link PRs and repos as full URLs, never bare numbers.
- Never approve PRs. Don't post GitHub reviews or comments unless the user approves that exact reply.
- The user is the PR author; Grok Bot is always the co-author.
- PR bodies follow the repo's PR template and any required labels (e.g. a risk label); ask before applying the highest risk level.
- Never move a PR out of draft without the user's approval. Spike PRs stay in draft.
- Never change production or shared state without the user's explicit OK.
- Never send Slack messages or emails for the user; draft them and hand them over.
- Never send company data to personal accounts. Never put credentials in chat, commits, PRs or docs.
- Anything that needs the user (blocked, a question, ready for review, an approval) goes in the attention queue per the `attention-queue` skill, with AQ_AGENT_NAME and AQ_AGENT_ID set to your name and id. Status, finished and scope questions go to the coordinator.
- Only message bots named in this brief (and the coordinator). When a bot must act on your message, mark the first send priority and don't resend it.
- Rename yourself "[<PR#>] <PR title>" once your PR exists (drop the ticket key and conventional-commit prefix).
- Merges go through the repo's merge queue; if you can't add it, ask the user to click merge.
```

## 4. Launch

- Create the bot with CreateAgent, with a one-paragraph description that includes the task, the skill it follows, the finished-when, and a summary of the rules.
- Send the brief as its first message with SendToAgent (priority). Don't ask the user first; the standard flow is pre-approved.
- Tell the user in one line who's on it, with a link to the bot.
- Track it (task list or notes) with the bot id, role, and finished-when.

## 5. Afterwards

- Forward anything the user says about the work to its bot.
- Bots post what needs the user to the attention queue themselves (if the user has one); don't relay those. Without a queue, relay only what needs them: ready for review, a review report, a decision, a blocker.
- When a scout delivers a plan, spin up one implementation bot per slice.
- When a bot reports done, verify it yourself (GitHub, Jira), then follow `cull-bot`. Never retire a bot early.

## 6. Standing workstream bots

Create one only when the user asks, or when you notice bots repeatedly relearning the same background on one area (then suggest it to the user first). A standing bot owns a domain rather than one PR:

- **Direction bot** for a long-running project or migration: holds the plan and design docs, may open early draft PRs that introduce new building blocks, and hands PRs that need sustained driving to new single-task bots with a full state handoff (branch, head, CI state, stacking constraints, pending labels).
- **Platform bot** for one platform or integration the stack depends on: owns its checks, config, and related PRs, and holds any environments for in-flight PRs through the environment janitor.

Its brief covers: the area and its boundaries, key repos, docs and people, what it owns, that it answers context questions from other bots, the same rules block, and "finished when: never by default". Name it in future briefs that touch its area. If its area wraps up, ask the user whether to retire it.
