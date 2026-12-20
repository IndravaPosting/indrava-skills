---
name: indrava-discord-promotions
description: Run Discord partner promotions in Indrava, from partners and groups to a test send, the live send, edits, live values, follow-ups and unsends, with the broadcast kept as one YAML file. Use when asked to announce, promote, run a giveaway or sale, post to partner Discord servers, build a Discord card, or edit or take back a broadcast.
---

# Discord promotion manager

A partner broadcast sends one message to many partner Discord servers through each partner's own
webhook. Each partner gets its own name, roles, variables and language. Keep the whole broadcast
in one file and drive it with the `indrava` CLI (0.3.2 or newer: `npm i -g @indrava/cli`). Every
step also exists as an MCP tool (`broadcasts_*`, `posts_*`).

## Rules

- **Never send live without the person's go-ahead.** Run `plan`, show the result, run a test send,
  then ask. `send` without `--test` reaches real servers, and an unsend cannot bring back pings.
- **Test sends go to a test group only.** A group must be marked as a test group. `testMode` on a
  post only labels it and limits nobody.
- **Never print a webhook address.** Partners' addresses are secrets. Lists show a masked hint.
- **Change no partner's data without asking.** That covers keys, names, enabled state, invites
  and `externalEmoji`.
- `plan` exits 1 when anything is wrong. Fix the file until it passes; do not skip a reported problem.

## 1. Know the audience

    indrava broadcasts groups list --json
    indrava broadcasts partners list --json            # key, name, enabled, hasInvite, externalEmoji
    indrava broadcasts placeholders list --json         # every {placeholder} and where it works

Partners are Discord servers. Groups are lists of partners, and a group acts as a channel.
Variables are filled per partner. The levels, lowest first, are built-ins, workspace, campaign,
group, partner and post. Use `{name|fallback}` where a partner may have no value.

## 2. Write the file

```yaml
name: winter-giveaway
group: partners                 # live group
testGroup: partner-tests        # must be marked as a test group
parts:
  - id: card
    accentColor: "#0064D2"
    blocks:                      # a card, in the order written
      - gallery: [./media/tour.mp4]
      - text: ["# Winter giveaway", "Ends {ends|t:R}"]
        accessory: { thumbnail: "{partner.logoUrl}" }
      - separator: true
      - buttons: [{ emoji: "{emoji:gift|🎁}", label: Enter, url: "https://example.com/g?p={partner.key}" }]
  - id: vote
    delay: 5s
    poll: { question: Which prize next?, answers: [{ emoji: 🎧, text: Headphones }, Gift card], duration: 24h }
edits:
  - { at: "{ends}", part: card, patch: { blocks: [{ text: "This giveaway has ended" }] } }
replies:
  - { part: card, text: "Winners: {value.winners|soon}", link: { button: View the giveaway } }
vars:
  ends: "2026-12-24T18:00:00Z"   # a time with an offset
```

- **Blocks** are keyed by their kind, never `{ type: text }`; `indrava broadcast schema` prints every
  key. `text` (with `accessory: { thumbnail | button }`), `gallery` (1 to 10), `separator`,
  `file`, `buttons`, `collapsible` and `container`. A number is the part's file, counted from 0;
  a path is uploaded for you; a media id also works. Blocks, embeds and buttons under `settings` are
  every part's unless a part has its own. Or use classic `embed`/`embeds` plus `buttons`, with `layout: card`
  to frame them.
- **Per part:** `silent`, `suppressEmbeds`, `senderName`, `senderAvatarUrl`, `tts`, `delay`, `poll`.
- **Pings:** each partner's roles go on the first part. A part that writes `{partner.roles}`
  pings there instead. `settings: { partnerPings: false }` sends without them. A typed `<@id>`
  notifies only when listed in `settings.mentions.users`.
- **Custom emoji:** add the emoji once (`indrava broadcasts emoji set`), then write
  `{emoji:name|fallback}`. Partners whose channels hide other servers' emoji get the fallback.
- **Live numbers:** `{value.entries}` with `liveValues` as the start. Change them later with
  `indrava broadcasts live values set`, and every message is edited again (at most once a minute).
- Discord's limits are checked by `plan`: 40 components and 4000 characters a card, 10 embeds and
  6000 characters in them, 25 buttons, and a 512-character button link.

## 3. Check, preview, test, send

    indrava broadcast plan -f promo.yaml              # who gets what, every problem; exit 1 on any
    indrava broadcast preview -f promo.yaml --out preview.html   # the group's only partner, or --partner <key> (plan lists keys)
    indrava broadcast send -f promo.yaml --test       # every part, test group only
    indrava broadcast send -f promo.yaml --yes        # live, only after the person says so

Running the same file again returns the same post, and `--again` makes a new one, even when the same
content went out within 24 hours (or put `allowDuplicate: true` at the top of the file). The send waits
for every part, reports per part how many partners got it and why any failed, then schedules the
file's timed edits and replies.

## 4. After sending

    indrava broadcasts sends list --post-id <id> --json   # per partner and part: status, messageId, jumpUrl
    indrava broadcasts posts retry-failed <id>            # only partners that failed
    indrava broadcast diff -f promo.yaml <id>             # then: apply --yes edits every server
    indrava broadcast edit|reply -f promo.yaml <id> [--id <edit or reply id>]
    indrava broadcast export <id> > promo.yaml            # any sent post as a file
    indrava posts unsend <id> [--partner <key>] [--part 2] --yes   # deletes from Discord

An edit never pings anyone. It can change text, blocks, embeds, buttons, files and link previews.
Discord never turns a sent card back into a plain message, so `apply` refuses that change: unsend
and send again. Pings, polls, the sender and `silent` cannot change after a send.

## Report back

Say plainly what went out, to how many partners, and which failed with their reasons. Give the post id and the
jump links the person needs. If you ran only a plan, a preview or a test send, say that nothing
went live.
