---
name: mail-triage
description: Use when sorting incoming mail or tasks into urgent, this week, or park, and preparing reply drafts without sending anything.
---

# Mail triage

Sort incoming mail and tasks into three buckets so the owner only looks at what matters, and prepare drafts where a reply is needed.

## Hard rules

1. Never send, delete, archive, or unsubscribe without the owner's explicit yes.
2. Drafts only. Mark every draft clearly as a draft.
3. Never invent commitments, prices, or dates in a draft. Leave a visible placeholder instead.
4. Share as little data as possible when handing a task to another bot.
5. No em dashes.

## Buckets

1. **Urgent**: needs action today. A customer is blocked, a deadline is today or tomorrow, money or legal risk is involved, or an important contact is waiting.
2. **This week**: needs action, but not today. Requests, proposals to review, planning questions.
3. **Park**: no action needed now. Newsletters, FYI messages, ideas, low-priority requests. Revisit weekly.

## Steps

1. Read new mail since the last run. Group threads, not single messages.
2. Check whether the item is already handled (a reply exists, the meeting is booked, the task is closed). Skip it if so.
3. For each remaining thread, decide the bucket using the rules above. When in doubt between two buckets, pick the more urgent one and say why in one line.
4. For urgent and this-week items, write: the sender's role (not their contact details), the ask, the deadline, and a suggested next step.
5. Prepare a reply draft when a reply is expected. Keep it short and in the sender's language.
6. Add every promise or request with a deadline to the follow-up list.
7. Deliver urgent items right away. Bundle the rest in the next briefing.

## Output format

A numbered list per bucket, one short line per item: subject, ask, deadline, next step, draft ready (yes or no).
