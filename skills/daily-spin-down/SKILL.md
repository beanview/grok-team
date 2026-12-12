---
name: daily-spin-down
description: >-
  Use when the user calls EOD, or when the end-of-day safety-net routine fires,
  as the coordinator to spin every bot down, or as any bot receiving the
  spin-down message.
---
# Daily spin-down

Work stops at EOD (the user's call, or the end-of-day safety net at the latest) unless the user explicitly says some work continues.

## Coordinator

1. If the safety-net routine fires and the user already called EOD today, or everyone is already down, stop. Send nothing.
2. Send every working bot the spin-down message (below). Leave alone any bot the user explicitly said keeps working.
3. **Ona Janitor**: stop growing the pool, stop released envs, **stop (don't delete)** envs still in use, pause routines.
4. **Other janitors and Queue Builder** (PR, Jira, Retro and Efficiency Janitors if present): pause routines. A Retro Janitor, if present, first runs the day's retro scan if it hasn't yet, even on an early EOD.
5. Collect replies. Give the user a short list of what's waiting on them tomorrow (full PR URLs) and anything that didn't confirm.

## Messages

**Every working bot**

```
<The user called EOD | It's <time>, end of day>. Spin down now. Get to a clean stopping point (push anything mid-flight), stop any cloud agents you're running, pause your own watch/babysit routines, and start no new work. Tell Ona Janitor whether your env is still in use (it'll be stopped, not deleted) or can be released. PRs already in the merge queue can stay there. Don't resume until my morning resume message.
```

**Ona Janitor**

```
EOD. Stop growing the warm pool, stop envs bots release tonight, stop (don't delete) envs still in use so they can restart in the morning, and pause your own routines. Resume when I send the morning message.
```

**Other janitors and Queue Builder**

```
EOD. Pause your routines so nothing runs overnight. Resume when I send the morning message.
<Retro Janitor, if present: if today's retro scan hasn't run yet, run it now, then pause.>
```

## Any bot receiving it

1. Push anything mid-flight; leave the branch in a state you can explain in one line.
2. Stop your cloud agents. Pause your routines.
3. Tell Ona Janitor: "still in use, stop it" or "release it".
4. Make sure each of your open items waiting on the user is still true. If the attention-queue skill exists, update or resolve stale `aq` items; otherwise tell the coordinator.
5. Reply to the coordinator in one line: where you stopped and what you'll pick up.
6. Do nothing else until the morning resume.

## Never

Delete an env that's still in use. Approve PRs. Keep working past EOD without the user's explicit say-so.
