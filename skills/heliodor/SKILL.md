---
name: heliodor
description: Use at the start of any coding, design or game task. First asks the user plain questions until the request is fully understood (what the feature should do, the main goal, design choices, references they like), then decides whether the Heliodor library can save work and asks it the right question. Heliodor has tested code to copy for common pieces (login rate limits, password hashing, sessions, JWT, TOTP, webhooks, uploads, CSRF, SSRF guards, retries, pagination, money; and for games a fixed-step loop, pathfinding, collision, seeded random, procedural generation, saves, inventory, camera, input), step-by-step playbooks, security and game review checks, curated tools and MCP servers, and game asset sources with their licences. Use when starting a feature that many projects share, planning a larger build, choosing a library or engine, looking for game assets, or reviewing finished code for common gaps.
---

# Heliodor: check before you build

Heliodor (https://heliodor.app) is a free library for coding agents. Copying a tested piece costs a short read and one test run; writing it costs the code plus every round of fixing. Use the library when it fits, and skip it quickly when it does not.

## 1. Understand the request first: ask the user

Before you write code or pick a design, ask the user questions until you understand completely what they want. Do this for every task, not only design. Ask every question whose answer could change what you build, and keep asking rounds until nothing important is open. A wrong guess costs far more than a question.

**How to ask**

- Use plain words a non-programmer understands. No jargon: say "Should people stay logged in after closing the browser?", not "Do you want persistent sessions?".
- Use your ask-the-user tool if you have one (in Claude Code: AskUserQuestion), up to four questions per round, each with clear options and room for their own answer. Otherwise ask in a short numbered list.
- Put your recommended option first and say why in one line, but let the user choose.
- Don't ask what the code or the conversation already answers. Read the project first, then ask about what is still unclear.
- When you have the answers, sum up what you will build in a few lines and ask "Is this right?" before you start.
- If the user says "you decide" or "just do it", stop asking: choose sensible defaults and list them so they can change any.
- If no one can answer (a non-interactive run), write your assumptions at the top of your reply instead.

**Questions for coding tasks** (ask the ones that apply)

- What do you want this feature to do? Walk me through it step by step.
- What is your main goal with it? What problem does it solve?
- Who will use it, and how often?
- What should happen when something goes wrong (wrong input, no internet, a payment fails)?
- What must it never do?
- Is there an app or website that already does this the way you like?
- Does it need to work on phones? Offline? In other languages?
- Is there anything it must work with: existing accounts, a database, a service you already pay for?
- How will you know it works? What would you try first?
- Is this a quick try-out or something real people will use soon?

**Questions for games** (in addition)

- What is the game about, and what does the player do most of the time?
- Which games feel closest to what you want?
- Keyboard, mouse, controller or touch?
- Is it for a game jam, for fun, or to sell? (This decides which asset licences are allowed.)
- Which engine or language, or should I suggest one?

**Let the user see before they pick**

Answers from `elements`, `icons`, `models`, `assets` and design `references` carry a `preview_url`: a picker page with pictures (3D views for models, live previews for UI elements, swatches for palettes, samples for fonts). Always give the user that link and ask them to pick; they can copy their picks back to you. In apps that support MCP Apps (the Claude app), the picker already shows inside the chat and their picks arrive as a message. Wait for the pick, then fetch the chosen element by `id` or download the chosen asset.

**Design choices and references**

Never choose the look, the feel or a reference for the user on your own. Still search Heliodor (`references`, `assets` and `tools` with `domain: "design"`, and `plan`), then show the user what you found: the name, what makes each option different in one line, and its link. Ask which they prefer, what they like or dislike about each, and whether they have a reference of their own. Ask about colours, mood, layout, fonts and art style the same way, offering two to four concrete options.

## 2. Decide in a few seconds

Use Heliodor when the task contains one of these:

- A common piece that other projects have already solved: authentication, rate limiting, password hashing, sessions, tokens, two-factor codes, webhooks, file uploads, input validation, CSRF, SSRF, redirects, security headers, pagination, retries, caching, idempotency, money, CSV, slugs, ids.
- A game system: fixed-timestep loop, seeded random, pathfinding, collision, spatial hashing, field of view, tweening, state machines, ECS, object pools, platformer input, 2D camera, inventory, noise, dungeon or cave generation, wave function collapse, save games, loot tables.
- A larger build where the order of work matters (a SaaS backend, a marketing site, a browser game, a game jam, multiplayer, a Steam release).
- A choice of library, engine, editor or MCP server.
- Game assets: sprites, pixel art, 3D models, textures, sounds, music, fonts, icons.
- Design choices: font pairings, colour palettes, real websites to learn from, logos and brand guidelines, design systems, component libraries, icons, illustrations, photos.
- A finished feature that should be checked for what is commonly missed.

Skip searching Heliodor for business logic specific to this project, one-line edits, styling, and questions about the user's own code (but still ask the user about anything unclear). If one search finds nothing useful, stop searching and build it.

## 3. Pick the route

| You need | Call | Useful filters |
|---|---|---|
| Code for a common piece | `features` with `query`, then `features` with `id` | `language`: javascript, typescript, python; `domain`: web, gamedev |
| The order of work for a build | `plan` with `query` | `domain` |
| Checks for what you just built | `review` with `query` | `domain` |
| A library, engine, editor or MCP server | `tools` with `query` | `kind`: "MCP server", "Engine", "Library", "Editor" |
| Game assets | `assets` with `query` | `type`, `commercial: true`, `no_attribution: true` |
| Fonts, colours, icons, illustrations, photos | `assets` with `query` and `domain: "design"` | `type`: "font pairing", "colour palette", "icons", "illustrations", "photos" |
| Real websites, logos, brand guidelines, design systems | `references` with `query` and `domain: "design"` | none |
| Component libraries, design tools, Figma MCP | `tools` with `query` and `domain: "design"` | `kind` |
| Specific UI pieces: buttons, forms, navbars, hero sections, pricing, footers, cards, page layouts | `elements` with `query`, then `elements` with the picked `id` | `category`, `style` |
| Specific icons | `icons` with `query` | `set` (lucide, tabler, ph...), `no_attribution` |
| Individual free 3D models, textures, HDRI skies, materials | `models` with `query` | `kind`: model, texture, hdri, material |
| Open-source examples to read | `references` with `query` | `domain` |
| Not sure what exists | `overview` | none |

## 4. Ask Heliodor well, spend little

- Query with the capability in 2 to 6 words: "limit login attempts", "grid pathfinding", "verify webhook signature", "pixel art tiles". Not the whole task, not code.
- Always pass `language` when the project has one, and `domain: "gamedev"` in game projects. Filters cut results and tokens. If the answer has `in_other_languages`, the best match exists only in another language: it has no dependencies, so fetch it and port it rather than writing from scratch.
- Searches return short summaries. Fetch files with `id` only for the one feature you will use.
- Do not call `overview` before every search; use it once when you do not know whether the library covers the area.

## 5. Use what you get

- Read the files, adapt names and structure to the project, and keep the licence notice.
- Run the included tests in the project before relying on the feature.
- For assets, check the licence of each file you download and record it with the asset (for example in a CREDITS file). Some sources mix licences per asset.
- Entries marked `seed-unverified` have not been checked by a person yet: confirm the licence before use.

## 6. Report back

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

- "Add login to this Flask app" → first ask: "How should people sign in: email and password, Google, or a link sent by email?", "Should they stay signed in after closing the browser?", "What should happen after five wrong passwords?", "Do you need a 'forgot password' option?". Then `features` {query: "limit login attempts", language: "python"}, then {query: "password hashing", language: "python"}; fetch each by id; after building, `review` {query: "email and password login with sessions in Flask"}.
- "Make enemies chase the player around walls" (TypeScript game) → first ask: "Should enemies always know where the player is, or only chase once they see them?", "Should they give up after a while?", "How many enemies at once?". Then `features` {query: "grid pathfinding", domain: "gamedev"}.
- "I need free footstep sounds for a commercial game" → `assets` {query: "footstep sounds", type: "audio sfx", commercial: true}, then show the user the sources with their licences and ask which style fits (realistic, cartoony, retro) and whether giving credit is fine.
- "I need a chair and a table for my 3D café scene" → `models` {query: "wooden chair", kind: "model"} and {query: "cafe table", kind: "model"}; give the user the `preview_url` links to look and turn the models in 3D; download only what they pick.
- "Add a pricing section" → ask how many plans and what changes between them; `elements` {query: "pricing", category: "Pricing"}; share the `preview_url` so they can compare the styles in their palette; fetch the picked one by `id`.
- "Make a landing page for my app" → ask the main goal (sign-ups, sales, downloads), who it is for, and which sites they like; then `references` {query: "saas landing page", domain: "design"}, `assets` {query: "friendly modern", type: "font pairing", domain: "design"} and `assets` {query: "calm light", type: "colour palette", domain: "design"}. Show two to four of each with what makes them different and ask the user to pick before building.
- "Which engine for a 2D web game?" → `tools` {query: "2d web game", kind: "Engine", domain: "gamedev"}, or `plan` {query: "2d browser game", domain: "gamedev"}.
- "Change the button colour" → skip Heliodor; ask which colour and whether other buttons should match, if that isn't clear.
