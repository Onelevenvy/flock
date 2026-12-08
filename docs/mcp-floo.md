# Example: Connect Floo as a Remote MCP Server

Floo is a platform that runs agents' web apps in production: hosting, Postgres, sign-in for people and agents, scheduled jobs, file storage, secrets, and logs. Its MCP server is remote and live, so there is nothing to install or run locally. Connect it once in Flock and every assistant and workflow inherits Floo's tools (40 tools, including `list_orgs`, `list_apps`, `create_app`, `plan_deploy`, `list_deploys`, `get_logs`, and `set_env_var`), so an assistant can create an app, deploy it, and read its logs without leaving Flock.

- Server URL: `https://api.getfloo.com/mcp`
- Transport: Streamable HTTP
- Auth: OAuth, or an `Authorization: Bearer` header with your Floo API key
- Floo MCP docs: https://getfloo.com/docs/guides/mcp

## Add Floo in the app

1. Open **Skills > MCP** and open the **Add MCP Server** form.
2. Fill in the form:
   - **Name:** `floo`
   - **Transport:** Streamable HTTP
   - **URL:** `https://api.getfloo.com/mcp`
   - **Headers:** `{"Authorization": "Bearer <your Floo API key>"}`
3. Save and enable the server. Flock connects, discovers Floo's tools, and registers them for all assistants and workflows.

To use OAuth instead, leave the `Authorization` header out and complete the OAuth sign-in for the server when prompted.

## Equivalent server config

The same connection as an `McpServerConfig` entry (transport is the kebab-case `streamable-http` value used by `flock-core`):

```json
{
  "floo": {
    "transport": "streamable-http",
    "url": "https://api.getfloo.com/mcp",
    "headers": {
      "Authorization": "Bearer $FLOO_KEY"
    }
  }
}
```

Replace `$FLOO_KEY` with your Floo API key. Keep the key in the server's headers only; do not commit it to a shared workflow or config file.

## Try it

Once connected, ask an assistant to use the new tools, for example:

> List my Floo apps, create a new app called `status-page`, plan a deploy for it, and show me the deploy logs when it finishes.

Tool calls from MCP servers go through Flock's normal tool approval flow, so you can inspect and approve each Floo action before it runs.
