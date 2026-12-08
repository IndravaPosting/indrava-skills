---
name: indrava-repurpose
description: Turn one article, release note, video script or existing post into several channel-fit Indrava drafts. Use when asked to repurpose, adapt, cross-post or split content for different channels.
---

# Repurpose content

1. `channels_list`: choose the target channels (ask if the person did not say). Note each provider.
2. Read the source in full. List its 3 to 5 distinct points; each can be a post. Keep claims, names and numbers exactly as in the source.
3. Per channel, write for the format: short and direct for X and Threads (one point, or a thread of parts for several), a hook line then short paragraphs for LinkedIn and Facebook, a caption with a clear first line for Instagram and TikTok, a title plus description for YouTube and Pinterest. Do not paste the same text everywhere.
4. Add the source link where the platform shows links; use `links_create` for a short link when the workspace tracks clicks.
5. Attach images the source already has with `media_importUrl`; do not generate or invent pictures unless asked (`ai_image`).
6. `posts_validate`, fix what it reports, then `posts_save` with `action: "draft"` for each (CLI `indrava posts create`). Use one `idempotencyKey` per draft (source id plus channel).
7. Tell the person which draft is for which channel and what each leaves out. Hand over scheduling to the scheduler skill.
