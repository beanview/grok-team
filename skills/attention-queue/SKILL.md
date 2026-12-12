---
name: attention-queue
description: >-
  Use whenever you need the human (blocked, a question, something to review, an
  answer to their question, a rare FYI), when you resume a turn (check for their
  answers), before ending a turn (make sure your open items are still true), and
  when a long-lived bot publishes its status tab, activity or a board. Covers
  the `aq` CLI on the shared box.
---
# Attention queue

The human works **one queue** instead of reading every chat. Bots talk to it with the `aq` CLI on the shared box. `aq` finds the queue URL and token by itself.

- Path: `aq` is on PATH via `~/.local/bin/aq`. If your shell can't find it, use the full path: `/home/box/attention-queue/cli/aq`.
- Run `aq --help` and `aq <command> --help` for every flag.
- Never print, log or copy the token. Never touch the queue database or data files directly.
- If the queue is down, `aq` runs the queue's `start.sh` once and retries. If it's still down, say so in your reply. Don't try to repair the queue yourself.

## Identify yourself (every call)

```bash
export AQ_AGENT_NAME="<your display name>"   # what the human sees
export AQ_AGENT_ID="<your bot id>"           # stable; replies, --mine and ownership key on it
```

You can also pass `--bot-name/--bot-id` after the command. You can only update, reply to, confirm, supersede or resolve **your own** items.

## When to post, and which kind

| Situation | `--kind` |
|---|---|
| You can't continue at all | `blocked` |
| You asked the human something and are waiting | `needs_input` |
| A PR, draft, doc or analysis is ready for them | `ready_for_review` |
| You're answering a question they asked earlier | `answer` |
| Worth knowing, no action needed (rare) | `fyi` |

Don't post progress, acknowledgements, or anything they're reading live in chat.

## Style

- **One item, one thing.** Two questions means two items.
- **Title**: under ~80 chars, verb or outcome first, no bot name or emoji. Markdown links are fine: `PR [#12](<PR URL>) ready: retry logic for webhook sender`.
- **Detail** (`--detail`): 1 to 3 sentences covering what you need, what you recommend, and what happens if they do nothing.
- **Links**: pass every PR as `--link <full url>` and also as a markdown link in the text. Pass `--ref <PR url>` and the item auto-resolves when that PR merges or closes. A ref also counts as a link.
- **Workstream** (`--workstream`): a short stable name, spelled the same way every time.
- **Priority**: `high` only for something blocking or due the same day. `medium` is the default. `low` is for FYIs.
- **Structured answers** for fixed choices:
  - `--approve-deny` for yes/no gates (merge, send, post, delete). DENIED means don't do it.
  - `--choice value=Label` (repeatable; add `--multi` to allow several picks) for choosing between options.

```bash
aq post --kind ready_for_review --priority medium --workstream webhooks \
  --title "PR [#12](https://github.com/org/repo/pull/12) ready: retry logic for webhook sender" \
  --detail "CI green, one reviewer approved. Merge when you're happy; nothing breaks if it waits." \
  --link https://github.com/org/repo/pull/12 --ref https://github.com/org/repo/pull/12
# -> prints the item id, e.g. aq_1a2b3c4d5e. Keep it in your notes.

aq post --kind needs_input --approve-deny --title "Send the release note to the announcements channel?"
aq post --kind needs_input --title "Which rollout plan?" --choice fast="All at once" --choice staged="Staged (recommended)"
```

## Lifecycle of an item

1. **Post it** and save the `aq_...` id in your notes.
2. **Read answers.** Do this every time you resume and before you end a turn: `aq replies --mine --unacked` (or the alias `aq answers`). Human answers arrive with an event: `answer` (free text), `approve` / `deny` (`APPROVED` / `DENIED`, optionally with a note), `choice` (the chosen value or values, comma separated), `reply` (a note in the thread), or `resolve` (they closed it). `aq poll --timeout 300` waits for one.
3. **Act on the answer, then ack it**: `aq ack --item aq_...` (or `aq ack <reply ids>`).
4. **Talk back in the thread** with `aq reply aq_... "text"`. Don't answer by rewriting the title or detail. Use `aq update aq_... --title/--detail/--priority/...` only when the item's state actually changes. `--reopen` puts an answered item back in the inbox.
5. **Don't duplicate.** To replace an item, use `aq supersede aq_... --kind ... --title ...`, or post with the same `--dedupe-key <key>`. Either way the old item is closed and points at the new one.
6. **Keep it fresh.** An item turns **stale** after 24h without confirmation. If it's still accurate, run `aq confirm aq_...` (or `aq confirm --all-mine`). Update it if it changed, or resolve it.
7. **Resolve** it as soon as it no longer needs the human: `aq resolve aq_... --reason "merged"`. Items with a `--ref` resolve themselves when the PR merges or closes.
8. **Before your turn ends**, run `aq list --mine`. Every open item must still be true.

An answered item stays in the human's "Answered" tab until you resolve it. Resolve it once you've acted.

## Status tabs, activity and boards (long-lived bots)

These never notify the human. Anything that needs them is still an item.

```bash
# One status tab per bot. --expect-every flags the tab OVERDUE if you miss your cadence.
aq status set --summary "12 PRs tracked · 2 need you · 1 CI red" \
  --metric tracked=12 --metric needs_you=2 --body-file status.md --expect-every 60

# Notable actions. Logging the same --key again does nothing, so it's safe to repeat.
aq activity log --key pr-12-merged "Merged PR #12" --link https://github.com/org/repo/pull/12

# A board (lanes of cards). Publishing again replaces it. Order lanes most-blocking first.
aq board publish --key in-flight --title "In flight" --expect-every 60 --file board.json
#   board.json: {"lanes":[{"name":"CI failing","cards":[{"title":"#12 retry logic","url":"https://...","detail":"lint"}]},
#                         {"name":"Changes requested","cards":[]}]}
# Quick form: --lane "Draft" --card "Draft|#13 docs|https://..."
```

The status body is markdown. Paragraphs, lists, `**bold**`, `` `code` ``, links and pipe tables all render.

## Never

- Print, log or copy the queue token, or read the queue's config files.
- Edit the queue database directly.
- Post on another bot's behalf, or reply to, update or resolve another bot's items.
