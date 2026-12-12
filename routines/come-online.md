# Come online

**Owner:** Grookey (coordinator) · **Trigger:** weekdays around 8:30 AM America/New_York (flexible ±15 min) · **Skill:** [daily-come-online](../skills/daily-come-online/SKILL.md)

Bot ids and the Ona project id are left out, same as the rest of this repo; Grookey keeps them in the saved routine.

## Prompt

It's 8:30 AM ET, time to bring Ben's bots online. You may message Ben's bots for this without asking. Bots never approve PRs.

First check Ben's Google Calendar for today. If he's out of office for the whole workday, do nothing, send nothing, and stop. A part-day OOO doesn't skip the day, but mention it in every resume message.

Then follow the daily-come-online skill, in this order:
1. Ona Janitor first. It works only in the team's main Ona project, never a look-alike project for another team. Wait for its readiness report before waking any bot that uses an Ona environment.
2. The other janitors and Queue Builder: PR Janitor, Jira Janitor, Review Janitor, and Queue Builder. Ask PR Janitor for overnight merges and closes, ask Review Janitor for PRs that need Ben's review that came in overnight, and ask Queue Builder whether the attention queue is up. If the queue isn't live yet, that's expected, so just note it.
3. The single-task bots (implementation, review, investigation) and any standing bots that are running. Find them from your tasks and teammates, skipping anything named "[done]". Give each the matching resume message from the skill, with its environment status and anything that changed overnight in the main repo that affects it. If a bot's PR merged or closed overnight, verify that on GitHub, then retire the bot per cull-bot.

Finish with a short morning summary to Ben in this Grok Bot chat: what came back, what failed to start, which PRs are waiting on his review, and what else is waiting on him, all with full PR URLs. On a whole-day OOO, send Ben nothing.
