---
name: indrava-post-grader
description: Grade a draft or scheduled Indrava post against its channels' rules and the workspace's past results, and suggest edits. Use when asked to review, score, check or improve a post. Changes nothing.
---

# Grade a post

Read only: use no write tool unless the person then asks for the edits.

1. `posts_get` (`indrava posts get <id> --json`) for the post, or take the text given.
2. `posts_validate` with the same targets: every blocking problem it returns is a failure, quote it.
3. `analytics_topPosts` (`indrava analytics top-posts --json`) and `analytics_bestTime` for the channels: compare length, media, hashtags and timing with what worked there. Say "not enough history" when a channel has little data; do not invent a benchmark.
4. Grade each channel 1 to 5 on: fits the platform's limits (from step 2), a clear first line, one call to action, media present where the channel rewards it, a good time (from step 3).
5. Answer with a table of channel, grade, the single most valuable change, and a rewritten version only when it is clearly better. Keep the author's voice and facts.

To apply a rewrite the person approved: `posts_patch` (`indrava posts patch`), leaving the post's status alone.
