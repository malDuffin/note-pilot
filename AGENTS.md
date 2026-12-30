# AGENTS.md — Note Pilot

Instructions for any AI coding agent (Cursor, Grok, Claude, Codex, etc.) working on this repository.

## Project purpose

Note Pilot is a voice-controlled obstacle runner in the style of Flappy Bird. It is part of the Face For Games collection — accessible browser games with novel inputs.

**Required reading before making changes:** `docs/GAME_DESIGN.md`

## Quick start

```bash
# No build step — open the HTML file directly
open note-pilot.html   # macOS
xdg-open note-pilot.html   # Linux
start note-pilot.html   # Windows
# Or use a local server:
npx serve .
```

Chrome is recommended for best Web Audio support.

### Manual verification

1. Open `note-pilot.html` in a browser.
2. Allow microphone access and hum six notes to calibrate.
3. Launch level 1; hum low to dive, high to soar.
4. Confirm the ship moves vertically in response to pitch.
5. Keyboard fallback: press Arrow Up / W to rise, Arrow Down / S to dive.

## Architecture

The entire game lives in a single self-contained HTML file:

```
note-pilot.html
├─ <style>        — CSS variables, glassmorphic UI, responsive layout
├─ <canvas id="c"> — 2D game rendering
├─ <div class="ui"> — HUD, menus, overlays (calibration, results, level select)
└─ <script>
     ├─ LEVELS[]      — 40 level definitions (speed, gap, BPM, etc.)
     ├─ THEMES{}      — colour palettes per tier
     ├─ Pitch detection (autocorrelation on Float32 buffer)
     ├─ Gate generation (procedural slabs + holes)
     ├─ Game loop: update() → physics, collision, scoring
     │            draw()   → canvas rendering
     ├─ Mic handling via Web Audio AnalyserNode
     └─ Save/load via localStorage
```

There is no build tooling, no dependencies, no backend.

## Conventions

- **Single-file simplicity** — keep everything in `note-pilot.html` unless a feature genuinely needs separation.
- **British English** — comments, UI copy, docs.
- **Privacy first** — microphone data stays on-device. Never send audio to a server.
- **Accessibility fallback** — always keep keyboard controls working.
- **No heavy frameworks** — vanilla JS, no React/Vue/Svelte unless Mal requests it.

## Key constants

| Variable | Purpose |
|----------|---------|
| `LEVELS` | Array of 40 level configs |
| `THEMES` | Palette per difficulty tier |
| `MIN` / `MAX` | Vertical play bounds (−6 to +6) |
| `SAVE` | localStorage key for progress |

## Making changes

1. Read `docs/GAME_DESIGN.md` to understand mechanics and intent.
2. Keep changes small and focused.
3. Test by opening `note-pilot.html` in Chrome and playing at least one level.
4. After significant feature work, update `docs/GAME_DESIGN.md` and `roadmap.md`.

## Accessibility and privacy rules

- Camera and microphone data must stay on the device. No network calls for media.
- Always maintain a non-voice fallback (currently keyboard).
- Avoid flashing effects that could trigger photosensitivity.

## Hosting

The game is currently a static HTML file. It can be hosted anywhere that serves static files:
- GitHub Pages
- Netlify / Vercel
- Lovable (potential future option, not configured now)

No server-side code is required.

## Keeping docs up to date

After adding features or changing mechanics:
1. Update `docs/GAME_DESIGN.md` with new behaviour.
2. Update `roadmap.md` — move items from Next to Done, add new Later items.
3. Commit docs alongside code changes.

## Source of truth

GitHub is the canonical repository. Do not reference vendor-specific internal tools or private file paths in code comments.
