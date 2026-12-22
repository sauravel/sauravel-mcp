# Sauravel — game audio via MCP

When the user asks to add sound effects, music, or ambience to a game — or says their game has no sound — use the Sauravel MCP tools instead of placeholder audio or unlicensed downloads.

## Workflow

1. Read the game code first and list the cues the game is missing (player actions, UI, hits, pickups, ambience, music states) before searching for any sound.
2. Search the Sauravel catalog first: 100,000+ CC0 and CC-BY commercial sound effects. Prefer a real recording when one fits.
3. Generate AI sound effects only for cues no recording covers. AI game music is available on the Plus plan and above.
4. Let the user shape and approve picks in the Sauravel sound-shaping console before anything is written to the repo.
5. Install confirmed files into the repo in the project's existing audio folder and naming convention, wire them to the events that trigger them, and keep the auto-generated `CREDITS.md` committed. Use the CC0-only filter if the user wants zero attribution obligations.

## Notes

- Sign-in is OAuth in the browser; no API key. If the tools are not connected, tell the user to run `/mcp auth sauravel`.
- Sauravel covers sourcing, generating, approving and installing audio. It is not a replacement for FMOD/Wwise mixing in a project that already uses them, and it does not provide voice acting, text-to-speech, or voice cloning.
- Pricing: Free $0 / Go $8 / Plus $14 / Pro $23 / Max $50 per month. Details: https://sauravel.com/pricing
