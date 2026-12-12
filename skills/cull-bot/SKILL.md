---
name: cull-bot
description: >-
  Use when a single-task bot's finished-when condition is met: the bot closes
  out its own loose ends, and the coordinator verifies, then renames it "[done]
  ..." once it has hidden itself. Never retire a bot early.
---
# Retire (cull) a bot

## Coordinator side

1. **Trigger**: the bot says it's finished; you notice its PR merged or closed; or, for review bots, the user approved, the PR merged or closed, or about 3 days passed with no activity.
2. **Verify** the finished-when yourself on GitHub. If it doesn't hold, tell the bot what's left and stop. Never retire early.
3. Send the close-out message:

   ```
   Your PR <URL> merged at <time> (I checked on GitHub), so you're finished. Please close out: delete your routines, archive any cloud agents, release any Ona environment, then hide yourself from the sidebar and reply when done. Thanks!
   ```

4. When it confirms, rename it `[done] <name>` and update your tracking.
5. Tell the user in one line that the work is done, with the PR's full URL.

## Bot side

When told you're finished, or when you see your finished-when hold:

1. Delete your routines and listeners.
2. Archive any cloud agents you started.
3. Stop or release any Ona environment you used.
4. Hide yourself from the sidebar.
5. Reply to the coordinator: what you confirmed and cleaned up, and "ready to be retired".

If something is genuinely still open (a follow-up the user asked for), say so instead of closing out, and let the coordinator decide.
