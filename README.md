# APIFor MCP server

Public data for every country, behind one API key.

This is the remote MCP server for [APIFor](https://apifor.dev). It lets your agent look up holidays, postal codes, airports, universities and more for any country. Sign in with OAuth or use an API key.

Some datasets cover one country today. The [catalog](https://api.apifor.dev/v1/catalog) shows what each one covers.

## Server URL

```
https://mcp.apifor.dev/mcp
```

Streamable HTTP. Your client will open an OAuth sign-in the first time. If it can't do OAuth, send an API key from [app.apifor.dev](https://app.apifor.dev) as `Authorization: Bearer <key>`.

## Connect

**Claude (web and desktop):** Settings > Connectors > Add custom connector, then paste the URL above.

**Claude Code:**

```
claude mcp add --transport http apifor https://mcp.apifor.dev/mcp
```

**Cursor** (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "apifor": { "url": "https://mcp.apifor.dev/mcp" }
  }
}
```

**ChatGPT:** Settings > Connectors, add a custom connector with the URL above (needs developer mode).

**With an API key instead of OAuth:**

```json
{
  "mcpServers": {
    "apifor": {
      "url": "https://mcp.apifor.dev/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

## Pricing

1,000 free requests after email verification. Packs from $5 for 5,000 requests. Credits never expire.

## Links

Docs: https://apifor.dev/docs/mcp/ · REST API: https://api.apifor.dev/v1 · OpenAPI: https://api.apifor.dev/v1/openapi.json · Support: support@apifor.dev

MIT licensed. Run by Khaisa Studio.
