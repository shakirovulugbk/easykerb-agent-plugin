# Easykerb plugin for coding agents

Ask your agent to check a website for accessibility problems and fix them in your code. The check opens the pages in a real browser and tests them against WCAG 2.2, levels A and AA. It is free and needs no account or API key.

The plugin contains:

- the Easykerb MCP server, `https://easykerb.com/api/mcp`, with two tools: `check_website` and `get_report`
- a skill that tells the agent how to find the source of a problem and fix it without breaking the design

## Install

**Claude Code**

```
/plugin marketplace add shakirovulugbk/easykerb-agent-plugin
/plugin install easykerb@easykerb
```

**Gemini CLI**

```
gemini extensions install https://github.com/shakirovulugbk/easykerb-agent-plugin
```

**Only the MCP server**

```
claude mcp add --transport http easykerb https://easykerb.com/api/mcp
codex mcp add easykerb --url https://easykerb.com/api/mcp
```

For Cursor, add this to `.cursor/mcp.json`:

```json
{ "mcpServers": { "easykerb": { "url": "https://easykerb.com/api/mcp" } } }
```

## Use

> Check my-store.com with Easykerb and fix the problems you find in this project.

## Limits

- Up to 5 pages and the 5 most important problems in one check, 3 checks of one site a day.
- Public addresses only. For a local project, use a preview address.
- An automated check does not find everything and does not prove compliance with any law. [What we check and what we miss](https://easykerb.com/methodology/)

## Privacy

The server receives the address you ask it to check, never your source code. [Privacy policy](https://easykerb.com/privacy/)

## License

MIT, for the files in this repository.
