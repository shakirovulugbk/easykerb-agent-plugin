# Installing the Easykerb MCP server

Easykerb is a hosted remote MCP server. There is nothing to download or build, and it needs no account or API key.

Add this to the MCP settings (for Cline: `cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "easykerb": {
      "type": "streamableHttp",
      "url": "https://easykerb.com/api/mcp"
    }
  }
}
```

Then check that it works by asking: "Check easykerb.com for accessibility problems."

Tools:

- `check_website`: starts a check of a public website against WCAG 2.2 A and AA in a real browser. A check takes about two minutes.
- `get_report`: returns the report of a check started with `check_website`.

Free checks cover up to five pages and the five most important problems. An automated check does not find everything, so it does not replace testing by a person.
