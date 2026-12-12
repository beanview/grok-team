# Spin-down safety net

**Owner:** Grookey (coordinator) · **Trigger:** weekdays around 10:00 PM America/New_York (up to 15 min late) · **Skill:** [daily-spin-down](../skills/daily-spin-down/SKILL.md)

Ben's rule: no bot spins down before 10 PM ET. Bot ids are left out of this repo.

## Prompt

It's the end-of-day safety net. You may message Ben's bots for this without asking. Bots never approve PRs.

If Ben already called EOD today, or every bot is already spun down, do nothing and send nothing.

Otherwise follow the daily-spin-down skill. Send the spin-down message to every working bot that's running, except any Ben explicitly said should keep working tonight. Tell Ona Janitor to stop growing the pool, stop released environments, stop (but not delete) environments still in use, leave Ben's own environments alone, and pause its routines. Tell PR Janitor, Jira Janitor, Review Janitor, Brag Janitor and Queue Builder to pause their routines.

Collect the replies, then send Ben a short summary in this Grok Bot chat: who spun down, anyone who didn't confirm, and what's waiting on him tomorrow, with full PR URLs. If nothing needed spinning down, send nothing.

> Note: this routine's isolated run can't message other bots, so in practice it hands the spin-down back to Grookey's main chat, which sends the messages.
