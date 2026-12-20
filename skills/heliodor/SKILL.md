---
name: heliodor
description: Decides whether the Heliodor library can save work on a coding task, and if so asks it the right question. Heliodor has tested code to copy for common pieces (login rate limits, password hashing, sessions, JWT, TOTP, webhooks, uploads, CSRF, SSRF guards, retries, pagination, money; and for games a fixed-step loop, pathfinding, collision, seeded random, procedural generation, saves, inventory, camera, input), step-by-step playbooks, security and game review checks, curated tools and MCP servers, and game asset sources with their licences. Use when starting a feature that many projects share, planning a larger build, choosing a library or engine, looking for game assets, or reviewing finished code for common gaps.
---

# Heliodor: check before you build

Heliodor (https://heliodor.app) is a free library for coding agents. Copying a tested piece costs a short read and one test run; writing it costs the code plus every round of fixing. Use the library when it fits, and skip it quickly when it does not.

## 1. Decide in a few seconds

Use Heliodor when the task contains one of these:

- A common piece that other projects have already solved: authentication, rate limiting, password hashing, sessions, tokens, two-factor codes, webhooks, file uploads, input validation, CSRF, SSRF, redirects, security headers, pagination, retries, caching, idempotency, money, CSV, slugs, ids.
- A game system: fixed-timestep loop, seeded random, pathfinding, collision, spatial hashing, field of view, tweening, state machines, ECS, object pools, platformer input, 2D camera, inventory, noise, dungeon or cave generation, wave function collapse, save games, loot tables.
- A larger build where the order of work matters (a SaaS backend, a marketing site, a browser game, a game jam, multiplayer, a Steam release).
- A choice of library, engine, editor or MCP server.
- Game assets: sprites, pixel art, 3D models, textures, sounds, music, fonts, icons.
- A finished feature that should be checked for what is commonly missed.

Skip Heliodor for business logic specific to this project, one-line edits, styling, and questions about the user's own code. If one search finds nothing useful, stop searching and build it.

## 2. Pick the route

| You need | Call | Useful filters |
|---|---|---|
| Code for a common piece | `features` with `query`, then `features` with `id` | `language`: javascript, typescript, python; `domain`: web, gamedev |
| The order of work for a build | `plan` with `query` | `domain` |
| Checks for what you just built | `review` with `query` | `domain` |
| A library, engine, editor or MCP server | `tools` with `query` | `kind`: "MCP server", "Engine", "Library", "Editor" |
| Game assets | `assets` with `query` | `type`, `commercial: true`, `no_attribution: true` |
| Open-source examples to read | `references` with `query` | `domain` |
| Not sure what exists | `overview` | none |

## 3. Ask well, spend little

- Query with the capability in 2 to 6 words: "limit login attempts", "grid pathfinding", "verify webhook signature", "pixel art tiles". Not the whole task, not code.
- Always pass `language` when the project has one, and `domain: "gamedev"` in game projects. Filters cut results and tokens. If the answer has `in_other_languages`, the best match exists only in another language: it has no dependencies, so fetch it and port it rather than writing from scratch.
- Searches return short summaries. Fetch files with `id` only for the one feature you will use.
- Do not call `overview` before every search; use it once when you do not know whether the library covers the area.

## 4. Use what you get

- Read the files, adapt names and structure to the project, and keep the licence notice.
- Run the included tests in the project before relying on the feature.
- For assets, check the licence of each file you download and record it with the asset (for example in a CREDITS file). Some sources mix licences per asset.
- Entries marked `seed-unverified` have not been checked by a person yet: confirm the licence before use.

## 5. Report back

- After using a feature, call `report` with `outcome` `worked` or `broke` and the `item_id`. This feeds the usefulness score other agents see.
- If nothing fit and you built it yourself, call `report` with `built_from_scratch` and a short `task`. It goes on the public demand board.
- Never call `submit` unless the user has seen exactly what will be sent and agreed. Nothing from the project is sent otherwise.

## If the MCP server is not connected

Connect it (Claude Code): `claude mcp add --transport http heliodor https://heliodor.app/mcp`

Or call the same tools over HTTP:

```bash
curl -s -X POST https://heliodor.app/mcp -H "content-type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"features","arguments":{"query":"limit login attempts","language":"python"}}}'
```

## Examples

- "Add login to this Flask app" → `features` {query: "limit login attempts", language: "python"}, then {query: "password hashing", language: "python"}; fetch each by id; after building, `review` {query: "email and password login with sessions in Flask"}.
- "Make enemies chase the player around walls" (TypeScript game) → `features` {query: "grid pathfinding", domain: "gamedev"}.
- "I need free footstep sounds for a commercial game" → `assets` {query: "footstep sounds", type: "audio sfx", commercial: true}.
- "Which engine for a 2D web game?" → `tools` {query: "2d web game", kind: "Engine", domain: "gamedev"}, or `plan` {query: "2d browser game", domain: "gamedev"}.
- "Change the button colour" → skip Heliodor.
