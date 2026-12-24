# Sauravel MCP

The complete game-audio solution for vibe coding in Godot and Unity — a remote MCP server covering SFX, ambience, and game music from search and generation to shaping, installation, and credits. Connect your AI coding agent (Claude Code, Cursor, VS Code, Codex, Antigravity) to Sauravel and add sound to your game without leaving your editor.

Describe what your game needs and Sauravel breaks it down into a cue list — SFX, ambience, and music — then searches the catalog first and generates only the gaps.

- 100,000+ commercial-safe SFX (CC0 / CC-BY real recordings)
- AI-generated SFX and ambience from an SA3 model fine-tuned on 10,000+ game SFX
- AI music powered by Lyria 4 (Plus plans and above)
- Shape and compare candidates in the sound-shaping console
- Audio files and auto-generated CREDITS.md auto-installed into your repo
- Pricing: Free $0 · Go $8 · Plus $14 · Pro $23 · Max $50

## Why Sauravel

- **100,000+ curated SFX** across every category, annotated and post-processed (loudness-normalized, loop-ready, dry/wet reverb variants)
- **SA3 AI SFX model fine-tuned on 10,000+ game SFX**, with prompt structures refined over 100+ experiments per sound category
- **All-in-one**: SFX, ambience, and game music in one subscription — no need to stack separate AI audio tools
- **Auto-installed into your repo**: audio files and auto-generated CREDITS.md written straight into your repo
- **Sound-shaping console**: compare candidates and variants side by side and shape the final sound, keep creative control over every sound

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

## Agent skill

Install the game-audio skill so your coding agent knows when and how to use Sauravel:

    npx skills add sauravel/sauravel-mcp --skill game-audio

The skill walks your agent through listing missing cues, searching the 100,000+ CC0/CC-BY catalog first, generating only the gaps, shaping picks in the sound-shaping console, and auto-installing confirmed SFX, ambience, and music into your repo with CREDITS.md. It uses the Sauravel remote MCP server (OAuth sign-in, no API key). Source: https://github.com/sauravel/sauravel-mcp — instructions only, no bundled scripts.

## Roadmap

- **Voice (planned)**: AI voice is on the roadmap and not yet available. Today Sauravel covers SFX, ambience, and game music.

## Links

- Website: https://sauravel.com
- Connect guide: https://sauravel.com/connect
- Pricing: https://sauravel.com/pricing
- Discord: https://discord.gg/UGCZcWGyq
