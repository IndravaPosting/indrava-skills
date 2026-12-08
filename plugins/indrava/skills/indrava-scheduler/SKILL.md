---
name: indrava-scheduler
description: Choose times for Indrava drafts, fill the queue, reschedule or retry posts. Use when asked to schedule, queue, space out, move or retry posts.
---

# Schedule posts

Scheduling is visible to the public once it runs: confirm with the person before any `schedule`/`now`, and stop if the key lacks `posts:publish` (`info_me` shows `mayPublish`). Without it, `approvals_submit` sends a draft for approval instead.

- **Best time.** `analytics_bestTime` per channel. Say when there is not enough history and use the workspace's slots instead.
- **Queue.** `slots_list` shows each channel's posting slots; `slots_preview` the next free ones; `slots_enqueue` (`indrava posts enqueue <id>`) puts a draft at the next free slot. Prefer it to inventing times.
- **Fixed time.** `posts_save` with `id`, `action: "schedule"` and `scheduledAt` (ISO 8601 with an offset, the workspace's timezone from `info_me`); or `posts_reschedule` to move one.
- **Spacing.** Do not put two posts on one channel within the same hour unless asked; check `posts_list` (`status: ["scheduled"]`, the channel) for what is already there.
- **Failures.** `posts_list` with `status: ["failed"]`, read the cause with `posts_get`; `posts_retry` only when the cause is temporary (rate limit, network). A rejected token needs the person to reconnect the channel (`connections_status`); say so, do not retry.
- Finish with a list of post id, channel, time, and anything left unscheduled and why.
