<img src="assets/logo.png" alt="Odown" width="80">

# Odown MCP server

Connect your AI assistant to [Odown](https://odown.com), the uptime monitoring and status page service. Ask "what's down right now?", "what was the uptime of the checkout API last week?" or "pause the shop monitors while I deploy", and the assistant answers from your live Odown data.

Odown hosts the server, so there is nothing to install or run. This repository holds the setup guide and plugin files. The server itself is part of Odown and isn't open source.

- **URL:** `https://api.odown.com/mcp`
- **Transport:** Streamable HTTP
- **Sign-in:** your Odown account, or an API key
- **Registry name:** `com.odown/odown`

## What you need

- An Odown workspace on the Pro or Advanced plan, or on a trial. [Start here](https://odown.com).
- To be the workspace's owner or an admin.
- For Cursor, VS Code and Cline: an API key from **Settings > API** in Odown. Pick **read only** if the assistant should only look. Keep the key out of files you commit.

## Set it up

### Claude

Open [Odown in Claude's directory](https://claude.ai/directory/odown), press **Connect**, sign in, and choose a workspace and what Claude can do.

### Claude Code

```bash
claude mcp add --transport http odown https://api.odown.com/mcp
```

Then run `/mcp` and sign in. Where nobody can sign in, such as CI, add your key instead:

```bash
claude mcp add --transport http odown https://api.odown.com/mcp \
  --header "Authorization: Bearer YOUR_ODOWN_API_KEY"
```

### ChatGPT

Open **Plugins**, click **Add** and choose **Add custom MCP server**. Enter `https://api.odown.com/mcp` and sign in.

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "odown": {
      "url": "https://api.odown.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_ODOWN_API_KEY" }
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`. VS Code asks for the key once and stores it for you:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "odown-api-key",
      "description": "Odown API key",
      "password": true
    }
  ],
  "servers": {
    "odown": {
      "type": "http",
      "url": "https://api.odown.com/mcp",
      "headers": { "Authorization": "Bearer ${input:odown-api-key}" }
    }
  }
}
```

### Cline

See [llms-install.md](llms-install.md).

### Other clients

Any client that supports remote MCP servers over Streamable HTTP and can send an `Authorization` header works with the URL and key above.

## Tools

| Tool | What it does | Needs write access |
|---|---|---|
| `get_status_overview` | How many monitors are up, down and paused, which are down, open incidents and maintenance in progress | |
| `list_monitors` | Find monitors by name, URL, status, type, group or tag | |
| `get_monitor` | One monitor's settings and current state | |
| `get_uptime` | Uptime, outages and downtime over 24 hours, 7, 30 or 90 days, or your own dates | |
| `get_response_times` | Recent checks with the average, fastest and slowest response time per region | |
| `list_alerts` | Down, up, degraded and SSL alerts | |
| `list_incidents` | Status page incidents, or one incident with all its updates | |
| `list_maintenance` | Maintenance windows | |
| `list_status_pages` | Status pages with their current status | |
| `get_workspace` | Your plan and limits, check regions and alert channels | |
| `create_monitor` | Add a monitor for a URL | yes |
| `update_monitor` | Change a monitor's settings | yes |
| `pause_monitor` | Pause up to 50 monitors | yes |
| `resume_monitor` | Resume up to 50 monitors | yes |

No tool deletes anything.

## Security and privacy

- With read-only access, the assistant only gets the read tools.
- Each connection or key reaches one workspace.
- Changes are recorded in Odown.
- Disconnect an app or revoke a key at any time in **Settings > API**.
- [Privacy policy](https://odown.com/privacy/) and [terms](https://odown.com/terms/)

Found a security problem? Email support@odown.io instead of opening an issue.

## Help

- [Full guide](https://odown.com/docs/api/mcp-server/)
- [API reference](https://odown.com/docs/api/)
- [Contact us](https://odown.com/contact/) or email support@odown.io

## License

The files in this repository are under the [MIT License](LICENSE). The Odown name and logo, and the Odown service, are not covered by it.
