# ui-skills

A Claude skill that finds and applies curated UI / design-engineering skills from [ui-skills.com](https://www.ui-skills.com/) instead of improvising design rules. It talks to the site's MCP server (`list_skills`, `get_skill`) and falls back to the `ui-skills` CLI or the public registry.

## Install

```bash
npx skills add FarooqProProgrammer/ui-skills
```

Or copy `SKILL.md` into `~/.claude/skills/ui-skills/`.

## Connect the MCP server

The server is streamable HTTP with no auth ([server card](https://www.ui-skills.com/.well-known/mcp/server-card.json)):

```bash
claude mcp add --scope user --transport http ui-skills https://www.ui-skills.com/mcp
```

or add `.mcp.json` to your project:

```json
{ "mcpServers": { "ui-skills": { "type": "http", "url": "https://www.ui-skills.com/mcp" } } }
```

Without the MCP server the skill falls back to `npx ui-skills list|get <name>` or `https://www.ui-skills.com/skills/registry.txt`.

## What it does

1. Matches your request (polish, audit, accessibility, motion, shadcn, ...) to the smallest useful skill from the catalog.
2. Fetches it with `get_skill` and follows it.
3. Tells you which skill(s) it used and what it applied.

Example: *"my landing page looks like AI slop"* -> pulls `baseline-ui` / `frontend-design`, fixes spacing, heading wrapping and hierarchy, and reports what it applied.

## Tests

`evals/` holds three test cases (landing-page polish, read-only motion audit, form accessibility) in the `claude plugin eval` layout.
