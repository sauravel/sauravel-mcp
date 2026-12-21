# Sauravel MCP

Remote MCP server for game audio. Connect your AI coding agent (Claude Code, Cursor, VS Code, Codex, Antigravity) to Sauravel and add sound to your game without leaving your editor.

- 100,000+ commercial-safe SFX (CC0 / CC-BY real recordings)
- AI-generated SFX and game music
- Audition and decide in the Sound Decision Console
- Audio files and auto-generated CREDITS.md written into your repo

## Why Sauravel

- **100,000+ curated SFX** across every category, annotated and post-processed (loudness-normalized, loop-ready, dry/wet reverb variants)
- **Fine-tuned AI SFX model** post-trained on 10,000+ quality game sound effects, with prompt structures refined over hundreds of experiments per sound category
- **All-in-one**: SFX, ambience, and game music in one subscription — no need to stack separate AI audio tools
- **One-click install**: audio files and auto-generated CREDITS.md written straight into your repo
- **Audition console**: compare candidates and variants by ear, keep creative control over every sound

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
