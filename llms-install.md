# Installing the Odown MCP server

Odown is a remote MCP server. Don't clone, build or run anything.

1. Ask the user for an Odown API key. They create it in Odown under **Settings > API** (Pro or Advanced plan, or a trial; workspace owner or admin). A read-only key is enough to look things up. Creating, editing, pausing and resuming monitors needs a read and write key.
2. Add this to the MCP settings, with the user's key in place of `YOUR_ODOWN_API_KEY`:

```json
{
  "mcpServers": {
    "odown": {
      "type": "streamableHttp",
      "url": "https://api.odown.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_ODOWN_API_KEY" }
    }
  }
}
```

3. Check it works by calling `get_status_overview`.

If the server answers 401, the key is wrong or was revoked. Don't write the key into a file that gets committed.
