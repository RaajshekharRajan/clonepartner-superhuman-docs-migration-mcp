# Installing the Superhuman Docs migration MCP server

Instructions for an agent (Cline, Claude Code, Cursor) setting this up for someone. This is a **remote** MCP server hosted by ClonePartner. There is nothing to clone, build, install or run locally, and there is no API key to paste.

- Name: `superhuman-docs-migration`
- Address: `https://superhuman.clonepartner.com/mcp`
- Transport: Streamable HTTP
- Sign-in: OAuth 2.1 with PKCE and dynamic client registration, scope `mcp`. The person signs in with their ClonePartner Express account in a browser window.

This server moves data into Superhuman Docs. If the person is moving to a different platform, use that platform's server instead. All 15 are listed in https://github.com/RaajshekharRajan/clonepartner-express-mcp.

## Cline

Cline does **not** read MCP servers from VS Code's `settings.json`. Do not add a `cline.mcpServers` key there.

**Cline CLI:**

```bash
cline mcp add superhuman-docs-migration https://superhuman.clonepartner.com/mcp --transport streamableHttp --yes
```

**Cline in VS Code:** use **MCP Servers**, then **Remote Servers**, transport **Streamable HTTP**. Or add this inside `mcpServers` in the file that **Configure MCP Servers** opens (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "superhuman-docs-migration": {
      "type": "streamableHttp",
      "url": "https://superhuman.clonepartner.com/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Leave `autoApprove` empty. A full run is charged, so the person should see each call before it runs.

## Claude Code

```bash
claude mcp add --transport http superhuman-docs-migration https://superhuman.clonepartner.com/mcp
```

Then run `/mcp` to sign in.

## Cursor

Add `{"url": "https://superhuman.clonepartner.com/mcp"}` as `superhuman-docs-migration` under `mcpServers` in `~/.cursor/mcp.json`, then select **Authenticate**.

## After it connects

Every migration starts with a free sample in the person's real Superhuman Docs account (10 pages or documents free, then $249 for the first 250). Start with `kbm_list_pairs`, and follow the instructions the server sends when it connects. Accounts connect through a link from `kbm_get_connect_url`, so never ask the person for a key or password in the chat. Run the sample (`kbm_start_sample`), check it with the person, and start the full run only when they say yes.

## If it does not work

- **The browser window never opens.** The client is treating this as a local server. Check the transport is Streamable HTTP and the address ends in `/mcp`.
- **A 401 response.** That is expected before sign-in.
