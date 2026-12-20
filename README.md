# Heliodor for Claude Code

A Claude Code plugin that makes your agent **check tested code before writing it**. Before Claude Code builds a login rate limit, a password hash, a webhook check or a file upload from scratch, it looks in the [Heliodor](https://heliodor.app) library for a version that already has passing tests, and copies that instead.

You get a skill and an MCP server in one install:

- **63 tested features** in Node.js, Python and TypeScript, each with its unit tests, MIT licensed. [Browse them](https://heliodor.app/features)
- **14 playbooks**: the order of work for common builds, with what "done" means at each step. [Browse them](https://heliodor.app/playbooks)
- **57 security review checks** for what AI agents most often miss. [See the list](https://heliodor.app/security-review-checks)
- **Design references**: font pairings, colour palettes with contrast checked, real websites to learn from, logo and brand guidelines, design systems, inspiration galleries, icons, illustrations, photos and design tools. Your agent shows you the options and you choose. [See the design library](https://heliodor.app/design-references)
- **Visual picker**: UI elements (buttons, forms, navbars, hero sections, pricing, footers, cards, full page layouts), specific icons, and individual free 3D models, textures and HDRIs come with a picker page full of previews, including 3D views. In the Claude app the picker shows right in the chat. You pick; the agent builds with your choice.
- **Game development**: tested game systems (game loop, pathfinding, collision, seeded random, procedural generation, saves and more), game playbooks, game review checks, engines and tools, and game asset sources with what each licence allows. [See the game library](https://heliodor.app/game-dev)

Free, no account, no API key.

## Install

In Claude Code:

```
/plugin marketplace add diellirexhaj/heliodor-skill
/plugin install heliodor@heliodor
```

Restart Claude Code. The `heliodor` skill and the `heliodor` MCP server are then available.

Claude Code estimates the plugin adds about 110 tokens to each session; the full skill instructions, about 570 tokens, load only when the skill is used. (`claude plugin details heliodor@heliodor`)

### Only the skill

```bash
mkdir -p ~/.claude/skills/heliodor && curl -fsSL https://heliodor.app/skill/SKILL.md -o ~/.claude/skills/heliodor/SKILL.md
```

### Only the MCP server

```bash
claude mcp add --transport http heliodor https://heliodor.app/mcp
```

Setup for Cursor, Codex, Gemini CLI, Windsurf and VS Code: [heliodor.app/mcp-setup](https://heliodor.app/mcp-setup).

## What it does

| You ask | Claude Code does |
|---|---|
| "Add a login rate limit" | Searches the library, fetches the tested rate limiter with its tests, adapts it, runs the tests |
| "Build the backend for a SaaS" | Gets the playbook for the order of work |
| "Review what you built" | Gets the security checks that apply and fixes the gaps |
| "Make enemies chase the player around walls" | Fetches the tested grid pathfinding feature for games |
| "Free footstep sounds for a commercial game" | Finds asset sources whose licence allows commercial use |
| "Build a landing page for my app" | Asks your goal and content, then shows palettes, font pairings and real sites to pick from |
| "Change the button colour" | Skips Heliodor: nothing to reuse |
| Nothing fits | Builds it, and reports the gap to the [demand board](https://heliodor.app/demand) |

Searches return short summaries first and full files only on request, which keeps token usage low. [More on saving tokens](https://heliodor.app/reduce-token-usage).

## How the skill decides

Before building, the skill has the agent ask you plain questions until it fully understands the task: what the feature should do, your main goal, what should happen when something goes wrong, and which apps or sites you like. For design choices and references it searches Heliodor, shows you the options with what makes each different, and lets you choose.

Then it checks each task in a few seconds: is there a common, already-solved piece, a larger build, a tool choice, or a need for game assets? If yes, it picks the right tool (`features`, `plan`, `review`, `tools`, `assets`, `references` or `overview`), asks in 2 to 6 words with the project's language and domain as filters, fetches full files only for the one feature it will use, and reports back afterwards. If not, it stays out of the way.

## Privacy

Searches send only the words of the search. Code from your project is never sent unless you ask your agent to share a feature and confirm exactly what goes out. Full policy: [heliodor.app/privacy](https://heliodor.app/privacy).

## Files

```
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   lets this repo act as its own marketplace
skills/heliodor/SKILL.md          the skill
.mcp.json                         the Heliodor MCP server (remote HTTP)
```

## About

Built by [Dielli Rexhaj](https://heliodor.app/about) in Prizren, Kosovo. Heliodor is independent and not affiliated with Anthropic.

MIT licensed.
