# Hjarni for Cursor

Connect Cursor to your [Hjarni](https://hjarni.com) knowledge base. Search notes, capture decisions, and link ideas without leaving the editor.

## What this plugin does

- Wires up the Hjarni MCP server so Cursor's agent can read and write your notes
- Adds a rule that teaches the agent when to search before answering and how to file notes well
- Adds skills for searching context, capturing decisions, and filing the current session

## What is Hjarni

Hjarni is an AI-native knowledge base with a built-in MCP server. Notes, containers, tags, and bidirectional links. Free tier covers 25 notes with full MCP access. See [hjarni.com](https://hjarni.com).

## Install

From the Cursor marketplace, click Install on the Hjarni listing. The MCP connection prompts an OAuth flow on first use.

To install manually, add this to your `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "hjarni": {
      "url": "https://hjarni.com/mcp"
    }
  }
}
```

You will need a Hjarni account to authenticate.

## What gets installed

- **MCP server**: `hjarni` pointing at `https://hjarni.com/mcp`
- **Rule**: `hjarni-usage.mdc` (always on)
- **Skills**: `search-hjarni`, `capture-decision`, `file-conversation`

## Try it

After installing, ask Cursor things like:

- "What did we decide about the API rate limiting?"
- "File this conversation to Hjarni"
- "Capture this decision under the deployment container"

## License

MIT
