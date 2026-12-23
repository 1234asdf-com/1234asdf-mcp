# 1234asdf MCP server

Ask Claude or ChatGPT about the articles you saved. [1234asdf](https://1234asdf.com/en/) is a read-later app, and this is the documentation for its remote MCP server.

The server is hosted, so there's nothing to install or run. The code isn't open source. This repository holds the docs and is the place to report problems with the connection.

## Try it without an account

The demo has 10 sample public articles and needs no sign-in.

```
https://mcp.1234asdf.com/demo/mcp
```

Claude Code:

```
claude mcp add --transport http 1234asdf-demo https://mcp.1234asdf.com/demo/mcp
```

Then ask: "Look in the 1234asdf demo. What goes in an emergency kit, and which line says so?"

## Connect your own library

```
https://mcp.1234asdf.com/mcp
```

- **Claude**: connector settings, add a custom connector, paste the address, sign in. [Guide](https://1234asdf.com/en/blog/claude-with-saved-knowledge/)
- **ChatGPT**: on chatgpt.com on a computer, add a custom MCP server. The menu depends on your plan and workspace. [Guide](https://1234asdf.com/en/blog/chatgpt-with-saved-knowledge/)
- **Claude Code**: `claude mcp add --transport http 1234asdf https://mcp.1234asdf.com/mcp`, then `/mcp` to sign in

You need a 1234asdf account, and you should sign in to the app once before connecting.

## Tools

All three only read. Nothing here can save, edit or delete.

| Tool | What it does |
|---|---|
| `search` | Finds saved items with one to three keywords and returns the part that matched |
| `fetch` | Reads one item, the source quotes behind a point, or the contents of a space |
| `list_spaces` | Lists the spaces the connection may read |

## What it won't return

- A whole original article on request. You get key points, notes and quotes. A short article can end up quoted in full.
- Anything in Sensitive spaces or the Trash.
- The original photo or PDF file.

What the assistant reads is handled under that company's privacy policy. Ours is [here](https://1234asdf.com/en/privacy/).

## Technical notes

- Transport: Streamable HTTP
- Auth: OAuth 2.1 with PKCE. The demo has no auth.
- More detail: [developer page](https://1234asdf.com/en/blog/developers/)

## Problems

Open an issue, or write to help@1234asdf.com. Please don't paste private articles into an issue.
