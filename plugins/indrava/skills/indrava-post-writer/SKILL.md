---
name: indrava-post-writer
description: Write social media posts for the channels of an Indrava workspace and save them as drafts. Use when asked to write, draft or compose a post, thread or announcement for Indrava.
---

# Write posts for Indrava

## Before writing

1. `info_me` (CLI `indrava whoami --json`): note the scopes and timezone. Stop if `posts:write` is missing.
2. `channels_list` (`indrava channels list --json`): the ids and providers the post is for. Ask which channels if unclear; never guess a client's channel.
3. `channels_fieldOptions` and `posts_validate` tell what a channel accepts (length, media, required fields). Use `posts_validate` on the finished draft, not your own guess of a limit.
4. `signatures_list` for the workspace's sign-offs and hashtags to reuse; `tags_list` for tags.

## Writing

- One version per provider when the platforms differ: put the shared text in `parts` and a channel's own text in that target's `parts`. A thread is several `parts`.
- Plain text. No claims the person did not give you; no invented links, numbers or quotes.
- Mentions are `@[label](provider:id)`; find the id with `mentions_search`, never type a handle as plain text.
- Media: `media_importUrl` for a public URL, or `media_list` for the library; pass the ids as `mediaIds`.

## Saving

- `posts_save` with `action: "draft"` (CLI `indrava posts create --text ... --channel <id>`). Send an `idempotencyKey` so a retry does not duplicate.
- Do not use `schedule` or `now` unless the person asked for that and the key has `posts:publish`.
- Report each draft's id, channels and any `posts_validate` problem.
