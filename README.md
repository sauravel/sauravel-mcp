# Sauravel MCP

Remote MCP server for game audio. Connect your AI coding agent (Claude Code, Cursor, VS Code, Codex, Antigravity) to Sauravel and add sound to your game without leaving your editor.

- 100,000+ commercial-safe SFX (CC0 / CC-BY real recordings)
- AI-generated SFX and game music
- Audition and decide in the Sound Decision Console
- Audio files and auto-generated CREDITS.md written into your repo

## Connect

Endpoint: https://api.sauravel.com/mcp (Streamable HTTP, OAuth 2.1, no API key needed)

Claude Code:

    claude mcp add --transport http sauravel https://api.sauravel.com/mcp

Cursor / VS Code: add to your MCP config:

    {
      "mcpServers": {
        "sauravel": {
          "url": "https://api.sauravel.com/mcp"
        }
      }
    }

Then ask your agent: "Add sound effects and music to my game."

## Links

- Website: https://sauravel.com
- Connect guide: https://sauravel.com/connect
- Pricing: https://sauravel.com/pricing
- Discord: https://discord.gg/UGCZcWGyq
