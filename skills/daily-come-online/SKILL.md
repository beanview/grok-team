---
name: daily-come-online
description: >-
  Use at the start of the workday as the coordinator (from the morning
  come-online routine) to bring every bot back online in order, or as any bot
  when you receive the morning resume message.
---
# Daily come-online

Work hours run from the morning come-online to EOD on workdays. Bots come back in a fixed order; each step waits for the one before it when it depends on it.

## Coordinator

1. **Check the user's calendar.** Skip the day only for a whole-day OOO. A part-day OOO doesn't skip the day; mention it in every resume message.
2. **Ona Janitor first** (if you have one). Ask it to restart every env a bot was actively using at spin-down, confirm each is running and reachable, top up the warm pool, resume its routines, and reply with which envs are up for which bots and which bots need a fresh one. Hold Ona-dependent bots until it replies.
3. **Other janitors and Queue Builder** (whichever exist: PR, Jira, Retro and Efficiency Janitors if present, Queue Builder): resume routines. PR Janitor reports overnight merges and closes. Queue Builder confirms the attention queue is up (yes or no, plus problems).
4. **Implementation bots**, one message each: env status from Ona Janitor, overnight changes that affect them, and the standard resume (below).
5. **Review bots**: re-check the PR. Retire (`cull-bot`) if the user approved, it merged or closed, or about 3 days passed with no activity. Otherwise review only what changed.
6. **Standing bots**: resume normal work.
7. **Close out** any bot whose PR merged or closed overnight. Verify on GitHub first; see `cull-bot`.
8. **Morning summary to the user**: what came back, what failed to start, what's waiting on them (full PR URLs).

Find the bots to wake from your own tracking (tasks, teammates). Don't wake bots already retired ("[done] ...").

## Messages

Fill in the time and any part-day OOO. Keep each one short.

**Ona Janitor (sent first)**

```
Good morning, it's <time> and time to come online<; note any part-day OOO>. You go first: restart every Ona env a bot was actively using at spin-down, confirm each one is running and reachable, top up the warm pool, and resume your routines. Then reply with which envs are up for which bots, plus any that failed or were released overnight and need a fresh env. I'll hold the Ona-dependent bots until you confirm.
```

**Jira Janitor**

```
Good morning, it's <time> and time to come online. Resume your routines and your normal sweeps. Implementation bots will start reporting stage changes to you shortly.
```

**PR Janitor**

```
Good morning, it's <time> and time to come online. Resume your routines and your normal PR sweeps. If any tracked PR merged or closed overnight, tell me so I can retire its bot.
```

**Retro or Efficiency Janitor (if present)**

```
Good morning, it's <time> and time to come online. Resume your routines and your reviews. Proposals go to the user as usual.
```

**Queue Builder**

```
Good morning, it's <time> and time to come online. Resume your routines, confirm the attention queue is up and serving, and reply with a yes or no plus any problems.
```

**Implementation bot (one per bot, after Ona Janitor replies)**

```
Good morning, it's <time> and time to come online. <Ona Janitor is holding your env <name> (<id>); ask it to hand it back. | You have no Ona env right now; ask Ona Janitor for a fresh one if you need it.> Check your PR <URL> on GitHub for merged/closed state, CI, and new reviews or comments, resume your paused routines and cloud agents, report any stage change to Jira Janitor, and continue. <Overnight changes that affect you.> If you're still blocked on the user, stay idle and don't re-post. If your PR merged or closed, message me to be retired.
```

**Review bot**

```
Good morning. Re-check <PR URL>. If the user approved it, it merged or closed, or there's been no activity for about 3 days, tell me and I'll retire you. Otherwise review only what changed since your last pass and send a short update.
```

**Standing bot**

```
Good morning, it's <time> and time to come online. Resume your normal work and routines.
```

## Any bot receiving the resume

1. If you use Ona, ask Ona Janitor for your env back, or a fresh one (`ona-env`).
2. Check your PR on GitHub: merged or closed? CI? New reviews, comments or bot findings?
3. If the attention-queue skill exists, check your unacknowledged replies (`aq replies --mine --unacked`), act on them and ack. Otherwise act on anything the coordinator relayed.
4. Resume your routines and cloud agents.
5. Report any stage change to Jira Janitor.
6. Merged or closed: ask to be retired. Blocked on the user: stay idle, don't re-post or bump. Otherwise continue.

## Janitors receiving the resume

Resume routines and do your morning duty:

- Ona Janitor: restart envs and report readiness to the coordinator.
- PR Janitor: report overnight merges and closes.
- Queue Builder: report queue health, yes or no.
- Other janitors: resume your sweeps.

If the attention-queue skill exists, refresh your status (`aq status set`).

## Never

Approve PRs. Wake bots the user said stay off. Re-post an item that's already waiting on the user.
