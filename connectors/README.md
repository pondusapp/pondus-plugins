# Connecting an agent to Pondus

Pondus is one remote MCP server with sign-in through the browser (OAuth):

```
https://mcp.pondusapp.com/mcp
```

The first time the agent calls a Pondus tool it opens your browser to sign in and approve the
connection. You can revoke it in Pondus under Settings > AI assistants.

## Claude

- **Claude Code:** install a plugin from this marketplace (see the README); it adds the connector.
- **Claude Desktop and claude.ai:** Customize > Plugins > Add > Add marketplace, enter
  `pondusapp/pondus-plugins` and add the Pondus plugin; then, on the plugin's Connectors tab, add
  Pondus and connect it. The plugin brings the skills too, and reaches Claude Code at its next
  session.

## ChatGPT

Settings > Plugins > Add > Add marketplace, enter `pondusapp/pondus-plugins` and install the `pondus`
plugin: it brings the connector and the skills. The first time it uses Pondus, ChatGPT opens it
for you to approve the connection.

## Codex

`codex plugin marketplace add pondusapp/pondus-plugins`, then type `/plugins` in Codex and install
`pondus`: it brings the connector and the skills, and asks you to sign in.

## VS Code

Run **MCP: Add Server** from the Command Palette, choose HTTP and enter the address, or add it to
`mcp.json`:

```json
{ "servers": { "pondus": { "type": "http", "url": "https://mcp.pondusapp.com/mcp" } } }
```

## Cursor

In `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{ "mcpServers": { "pondus": { "url": "https://mcp.pondusapp.com/mcp" } } }
```

## Gemini CLI

In `~/.gemini/settings.json`:

```json
{ "mcpServers": { "pondus": { "httpUrl": "https://mcp.pondusapp.com/mcp" } } }
```

## Skills

Copy the folder from `skills/` (for example `skills/pondus-import`) into the folder your
agent reads skills from:

| Agent | Folder |
| --- | --- |
| Claude Code | `~/.claude/skills/` (or install the plugin) |
| VS Code | `~/.agents/skills/`, or `~/.copilot/skills/` |
| Codex, Cursor, Gemini CLI | `~/.agents/skills/`, or the agent's own: `~/.cursor/skills/`, `~/.gemini/skills/` |

These settings follow each agent's documentation as of December 2026; if one does not pick the
connector or the skill up, check that agent's docs, since the locations still move.
