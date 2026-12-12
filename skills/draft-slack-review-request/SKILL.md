---
name: draft-slack-review-request
description: >-
  Use when your PR is blocked on a human review you can't request yourself: work
  out the right reviewer, draft a Slack review-request message for the user, and
  hand it to them. Never send it.
---
# Draft a Slack review request

The user sends review requests themselves. You make it a 10-second job.

## Pick the reviewer

1. Read CODEOWNERS / MAINTAINERS and any approval-bypass rules for the touched files.
2. Prefer the person who set up the pattern you followed (link their PR), then the owning team's usual reviewer.
3. If two people are plausible, name both and say which you'd pick.

## Draft

```
Hey <name>, could you take a look at <PR URL>? <What it changes and why, one sentence.> <Why them: owns <path> / set up <pattern> in <PR URL>.> CI is green<; it's small, <N> files>. Thanks!
```

Plain, short, no emoji, full PR URL. If the PR is still a draft, say the user needs to mark it ready first (and never flip it out of draft yourself without their yes).

## Hand it over

If the attention-queue skill exists, post one item with the `aq` CLI (update your existing `ready_for_review` item if you have one rather than adding another):

- Title: `Request review on [#<n>](<PR URL>) from <name>`
- Detail: the draft text, plus one line on why that reviewer.
- `--link <PR URL>` (and `--ref` to the PR so it resolves on merge).

Otherwise send the same title, draft and reason to the coordinator in one message.

## Never

Send the message yourself, in Slack or anywhere else, or create a draft in the user's Slack. If the user says to send it, still confirm the exact text and channel before anything goes out.
