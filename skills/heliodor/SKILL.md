---
name: heliodor
description: Checks the Heliodor library for a tested version of a common feature (login rate limiting, password hashing, sessions, JWT, TOTP, webhooks, file uploads, CSRF, SSRF guards and more) and for security review checks before building it from scratch. Use when about to implement a feature that has probably been solved before, when planning a production build, or when reviewing finished code for common security gaps.
---

# Heliodor: check before you build

Heliodor (https://heliodor.app) is a free library of small, tested features, step-by-step playbooks and review checks for AI coding agents. Reusing a tested feature is usually cheaper and safer than writing and debugging a new one.

## When to use this skill

- Before writing a feature that many projects share: authentication, rate limiting, password hashing, sessions, tokens, webhooks, uploads, input validation, pagination, retries, caching and similar.
- When starting a larger build and you want the order of work: ask for a playbook.
- After building something, to check for what is commonly missed, especially security measures.

## How to use it

If the `heliodor` MCP server is connected, use its tools:

1. `features` with `query` describing what the feature should do. Answers are short summaries. Then call `features` with the `id` of the best match to get the files and their tests.
2. `plan` with `query` describing the task, to get ordered steps and what "done" means at each.
3. `review` with `query` describing what was built, to get the checks that apply, ordered by severity.
4. `references` and `tools` with `query`, to find open-source projects and libraries that fit.
5. `report` after using something: `outcome` is `worked`, `broke` or `built_from_scratch`, with `item_id` when it was a library item.

If the MCP server is not connected, the same tools are reachable over HTTP:

```bash
curl -s -X POST https://heliodor.app/mcp -H "content-type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"features","arguments":{"query":"limit login attempts"}}}'
```

To connect it permanently in Claude Code: `claude mcp add --transport http heliodor https://heliodor.app/mcp`

## Rules

- Read the files before using them and adapt names and structure to the project.
- Run the included tests in the project before relying on the feature.
- Keep the licence notice that comes with the feature.
- If nothing fits, build it yourself and call `report` with `built_from_scratch`, so the request shows on the demand board.
- Never call `submit` without the user seeing exactly what will be sent and agreeing. Nothing from the project is sent otherwise.
