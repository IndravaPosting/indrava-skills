# indrava-skills

Agent skills and a Claude Code plugin for [Indrava](https://indrava.net), the social media
scheduler. The skills write, grade, repurpose and schedule posts through the Indrava MCP server
(`https://api.indrava.net/mcp`) or the `indrava` command line.

| Skill                    | Does                                                                                 |
| ------------------------ | ------------------------------------------------------------------------------------ |
| `indrava-post-writer`    | writes a post per channel within its limits and saves it as a draft                  |
| `indrava-post-grader`    | grades a draft against the channel's rules and past performance, without changing it |
| `indrava-repurpose`      | turns one article, release or post into a set of channel-fit drafts                  |
| `indrava-scheduler`      | picks times, fills the queue, reschedules and retries                                |
| `indrava-cli`            | drives the `indrava` command line (every API operation is a command)                 |
| `indrava-discord-promotions` | runs Discord partner promotions: one file, plan, test send, live send, edits, unsend |

An MCP tool is the operation id with the dot written as an underscore: `posts.save` is `posts_save`.

## Install in Claude Code (plugin marketplace)

    export INDRAVA_API_KEY=<an API key from Developers in the app>

    /plugin marketplace add IndravaPosting/indrava-skills
    /plugin install indrava@indrava

The plugin bundles the six skills and registers the remote MCP server, authenticated with
`INDRAVA_API_KEY` (set it before starting Claude Code).

## Install without the plugin

Copy a folder from `plugins/indrava/skills/` to `.claude/skills/` (project) or `~/.claude/skills/`
(all projects), or paste the `SKILL.md` into the rules of any client that reads such files. Then
connect the MCP server, for example:

    claude mcp add --transport http indrava https://api.indrava.net/mcp \
      --header "Authorization: Bearer $INDRAVA_API_KEY"

## Keys and safety

Make an API key under Developers in the app. A key without the `posts:publish` scope can only
save drafts: give the agent such a key unless it should publish. Never paste a key into a file
in a project.

## Layout

    .claude-plugin/marketplace.json     the marketplace
    plugins/indrava/.claude-plugin/     plugin manifest
    plugins/indrava/.mcp.json           the MCP server
    plugins/indrava/skills/*/SKILL.md   the skills

Docs: https://indrava.forumulate.com. Related: the REST API, SDKs and CLI in the
[IndravaPosting](https://github.com/IndravaPosting) organization.

## License

MIT
