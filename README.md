# Superhuman Docs migration MCP server (ClonePartner Express)

Move pages into Superhuman Docs from Notion or Slab. Free sample first.

This is the hosted MCP server for moving pages into **Superhuman Docs** with [ClonePartner Express](https://clonepartner.com/express), a self-serve data migration tool. Add it to Claude, ChatGPT, Cursor or any MCP client, sign in, and ask your assistant to run the migration.

The server is hosted by ClonePartner. There is nothing to install or run on your machine, and no API key.

| | |
|---|---|
| MCP address | `https://superhuman.clonepartner.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 with PKCE (S256) and dynamic client registration, scope `mcp` |
| Moves in | Pages |
| Moves from | Notion, Slab |
| Pricing | 10 pages or documents free, then $249 for the first 250 |
| Portal | [superhuman.clonepartner.com](https://superhuman.clonepartner.com) |
| Official MCP Registry | `com.clonepartner/superhuman-docs-migration` |

## How a migration works

1. Add this server to your AI client and sign in to ClonePartner Express.
2. Connect your current platform and your Superhuman Docs account.
3. Run a free sample. It goes into your real Superhuman Docs account, so you check it where you will use it.
4. If the sample looks right, move the rest.
5. Re-run before cutover if you need to. Items already paid for are not charged again.

Express only reads from your source. It is hosted in the EU. You can also run the same migration in the browser at the [portal](https://superhuman.clonepartner.com).

## Add it to your client

**Claude Code**

```bash
claude mcp add --transport http superhuman-docs-migration https://superhuman.clonepartner.com/mcp
```

Then run `/mcp` to sign in.

**Claude (web and Desktop).** Open **Customize**, then **Connectors**, then **Add custom connector**. Paste the address and select **Connect**.

**Cursor.** Add this to `~/.cursor/mcp.json`, then select **Authenticate** next to the server:

```json
{
  "mcpServers": {
    "superhuman-docs-migration": {
      "url": "https://superhuman.clonepartner.com/mcp"
    }
  }
}
```

**Cline.** Run `cline mcp add superhuman-docs-migration https://superhuman.clonepartner.com/mcp --transport streamableHttp --yes`, or add it under **MCP Servers**, then **Remote Servers**, with transport **Streamable HTTP**. See [llms-install.md](llms-install.md).

**Any other client.** Add a remote MCP server with the address above and transport Streamable HTTP. Setup steps for ChatGPT, VS Code, Windsurf, Codex and others are in [clonepartner-express-mcp](https://github.com/RaajshekharRajan/clonepartner-express-mcp/tree/main/clients).

Do not add an `Authorization` header. Your client registers itself and opens a browser window to sign in. If you do not have an account, sign up at [superhuman.clonepartner.com/signup](https://superhuman.clonepartner.com/signup).

## Try it

> Move our Notion pages to Superhuman Docs. Run the free sample first.

## The other ClonePartner Express servers

Express has one server per destination, 15 in all. The full list, with ready-made config files, is in [clonepartner-express-mcp](https://github.com/RaajshekharRajan/clonepartner-express-mcp). Agent skills and a Claude Code plugin are in [clonepartner-express-skills](https://github.com/RaajshekharRajan/clonepartner-express-skills).

## Links

- ClonePartner Express: [clonepartner.com/express](https://clonepartner.com/express)
- FAQ: [superhuman.clonepartner.com/faq](https://superhuman.clonepartner.com/faq)
- Support: support@clonepartner.com

## License

[MIT](LICENSE)
