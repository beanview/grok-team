# grok-team (Ben Vu)

How Ben Vu (frontend platform, Vanta) runs his team of Grok Bots: who does what, the rules they follow, and the skills they use. Modeled on, and credited to, Trevor Scheer's [trevor-scheer/grok-team](https://github.com/trevor-scheer/grok-team).

This repo is source control for the setup, not an installer. The live copies are the skills, bot profiles and routines in Grok Bot; this repo mirrors them so changes are reviewable and recoverable.

## The shape of it

- **Ben** says what he wants in Grookey's chat. He reviews, approves and merges. He doesn't need to read individual bot chats.
- **Grookey** (coordinator) answers quick asks and delegates everything actionable. Each piece of work gets a fresh **single-task bot** with a written brief and an explicit *finished when*; Grookey verifies the result and culls the bot.
- **Janitors** are long-lived bots that keep shared infrastructure tidy: **Ona Janitor** (Ona dev environments), **PR Janitor** (hourly sweep of Ben's PRs), **Jira Janitor** (tickets and epic health), **Review Janitor** (PRs waiting on Ben's review), **Brag Janitor** (daily brag sheet), and **Queue Builder** (the attention-queue app).
- **Review Queue** walks Ben through his review backlog one PR at a time.
- **Anything that needs Ben** goes to Grookey, which brings it to him in chat. (The attention queue exists, but Ben doesn't work it directly.)

```mermaid
flowchart LR
  B([Ben]) -- "asks for X" --> G[Grookey]
  G -- "brief + finished-when" --> S[Single-task bot]
  S -- "needs an env" --> OJ[Ona Janitor]
  S -- "I own PR / stage changes" --> PJ[PR Janitor]
  S -- "in progress / in review / done" --> JJ[Jira Janitor]
  PJ -- "hourly: CI red, conflicts, feedback" --> S
  PJ -- "merged / closed" --> G
  RJ[Review Janitor] -- "PR needs Ben's review" --> G
  S -- "question / ready for review / done" --> G
  G -- "brings it to Ben" --> B
  G -- "rename [done], hide" --> S
```

## Bot roster

| Bot | Kind | Role file |
|---|---|---|
| Grookey · Help desk & coordinator | Coordinator | [roles/grookey.md](roles/grookey.md) |
| Ona Janitor | Janitor | [roles/ona-janitor.md](roles/ona-janitor.md) |
| PR Janitor | Janitor | [roles/pr-janitor.md](roles/pr-janitor.md) |
| Jira Janitor | Janitor | [roles/jira-janitor.md](roles/jira-janitor.md) |
| Review Janitor | Janitor | [roles/review-janitor.md](roles/review-janitor.md) |
| Brag Janitor | Janitor | [roles/brag-janitor.md](roles/brag-janitor.md) |
| Queue Builder | Janitor / app owner | [roles/queue-builder.md](roles/queue-builder.md) |
| Review Queue | Review-backlog bot | [roles/review-queue.md](roles/review-queue.md) |
| Single-task bots | Implementation, review/verify, investigation | [roles/single-task-bot.md](roles/single-task-bot.md) |

## Daily cycle (Eastern time, workdays)

- **Morning:** Grookey's come-online routine resumes bots in order (Ona Janitor first, then the other janitors, then single-task bots) and summarizes for Ben. See [`daily-come-online`](skills/daily-come-online/SKILL.md).
- **Work hours:** roughly 8:30 AM to 6 PM ET for janitor sweeps.
- **EOD:** when Ben calls EOD, or the ~10 PM ET safety-net routine fires, Grookey spins every bot down. Bots are never spun down before 10 PM ET. See [`daily-spin-down`](skills/daily-spin-down/SKILL.md).

## Map of this repo

| Path | What's in it |
|---|---|
| [`roles/`](roles/) | One file per long-lived bot, plus the single-task bot pattern. |
| [`skills/`](skills/) | Copies of Ben's user-created skills (`SKILL.md`). |
| [`routines/`](routines/) | Routine prompts (to be added). |

## How it's synced

Nothing here installs itself. When a skill, bot description or routine changes in Grok Bot, Grookey (or Ben) copies it here and commits:

- **Skills:** copy each user-created skill folder from the live library into `skills/<slug>/`.
- **Roles:** update the matching `roles/*.md` from the bot's name and description. Retired bots (`[done] ...`) and single-task PR bots aren't tracked individually.
- **Routines:** add or update the prompt in `routines/`.

Commits use Ben as author with a `Co-authored-by: Grok Bot` trailer. Keep secrets, tokens, bot ids and internal URLs out of the repo.

## Glossary

- **Bit:** one actionable piece of work Ben mentions. One bit, one bot.
- **Finished when:** the checkable condition in every brief that ends a bot's life (usually "your PR has merged").
- **Cull:** retire a finished bot: it closes out its loose ends, Grookey renames it `[done] <name>`, and it hides itself.
- **Ona:** full-stack cloud dev environments for VantaInc/obsidian, handed out by Ona Janitor.
