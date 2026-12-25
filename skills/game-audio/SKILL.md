---
name: game-audio
description: Complete game-audio SFX/ambience/music (voice roadmap) - add sound effects, music, or ambience to a game, with Stable Audio 3 fine-tuned on 10,000+ game SFX. Use when the user says their game has no sound, asks to add SFX, music, ambience, footsteps, or UI sounds to a game project, or needs commercially licensed game audio with credits handled. Uses the Sauravel remote MCP server.
metadata:
  author: sauravel
  version: "1.0.0"
---

# Game audio with Sauravel

Sauravel is a game-audio workbench connected over remote MCP
(`https://api.sauravel.com/mcp`, Streamable HTTP, OAuth sign-in in the
browser, no API key). If the Sauravel tools are not connected yet, tell
the user to add that URL to their MCP client and sign in once — do not
fall back to unlicensed downloads or placeholder beeps.

## Workflow

1. **List the missing cues from the code.** Read the game code first and
   list what is silent: player actions, UI, hits, pickups, ambience,
   music states. One cue = one player-facing event. Confirm the list
   with the user before searching.
2. **Search the catalog first.** Sauravel has 100,000+ CC0 and CC-BY
   commercial sound effects. Prefer a real recording when one fits the
   game's style; real recordings carry the detail players notice.
3. **Generate only what the catalog misses.** AI sound-effect generation
   is for cues no recording covers — a specific creature call, a
   signature weapon, a matched set in one style. Brief it like a sound
   designer: source, material, action, space, duration ("short wooden
   crate breaking, dry, close mic, under one second"). Match music
   states to states the code actually has (menu, exploration, combat);
   if music generation is not available on the user's account, say so
   plainly and point to the Sauravel website for account settings.
4. **Approval gate.** Let the user shape and approve picks in the
   Sauravel sound-shaping console before anything is written to the
   repo. Present candidates per cue; rejected cues get re-searched or
   re-generated, not installed anyway.
5. **Install and wire.** Install confirmed files into the repo in the
   project's existing audio folder and naming convention, wire each file
   to the event that triggers it, and verify the trigger in code — a
   file sitting in the repo is not sound in the game.
6. **Keep the credits.** Sauravel auto-generates `CREDITS.md` for
   CC-BY picks; keep it committed and current whenever picks change.
   If the user wants zero attribution obligations, apply the CC0-only
   filter before searching and say so in the summary.

## Example prompts this skill serves

- "Add jump, coin and explosion sound effects to my game"
- "My game has no sound, add SFX and background music"
- "I need footsteps and UI click sounds, commercially licensed"

## Limits, stated plainly

- Sauravel covers sourcing, generating, approving and installing audio.
  It is not a replacement for FMOD/Wwise mixing in a project that
  already uses them — in that case, deliver files into the existing
  audio pipeline and let the middleware do the mixing.
- Docs: https://sauravel.com/connect · Support: support@sauravel.com
