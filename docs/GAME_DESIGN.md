# Note Pilot — Game Design Document

## Concept

Note Pilot is a Flappy Bird-style obstacle runner controlled by your voice. Hum, whistle, or sing a pitch and your ship rises or falls to match — low notes dive, high notes soar. The ship holds its altitude until you give it a new note, so you steer one held tone at a time rather than continuously.

The game is part of the Face For Games collection: accessible browser games with novel inputs (face, hands, voice, single switch). Tracking runs locally in the browser and no audio leaves the device.

## Target audience

- Accessibility-focused players who cannot use a mouse or keyboard quickly
- Musicians and vocalists looking for a novel input challenge
- Casual gamers who enjoyed Flappy Bird-style mechanics
- Anyone curious about voice-controlled gameplay

## Core loop

1. **Calibrate** — before the first run, hum or whistle across six or more notes so the game learns your vocal range (approximately 180–520 Hz by default).
2. **Launch a level** — the ship begins moving forward automatically.
3. **Steer with pitch** — the game maps your detected pitch to a vertical lane (C through C, one octave). Hold a note to stay at that height.
4. **Thread the gaps** — gates approach; each has one, two, or three holes labelled by note name. Fly through a hole to clear the gate.
5. **Collect notes** — optional gold pickups in far holes restore lost harmony notes and boost score.
6. **Survive to the finish** — reach the level length without losing all twelve harmony notes.

Scoring:
- Clearing a gate on the beat earns PERFECT / GREAT / GOOD bonuses.
- Holding the same MIDI note continuously builds a multiplier (up to ×8).
- Front-hitting an obstacle costs one to four harmony notes depending on distance from the nearest hole.

## Controls and accessibility

| Input | Action |
|-------|--------|
| Microphone | Pitch → vertical position |
| Arrow Up / W | Move up (fallback) |
| Arrow Down / S | Move down (fallback) |
| Spacebar | Skip calibration |

Privacy: the microphone stream is processed entirely in-browser using the Web Audio API's `AnalyserNode`. No audio is sent anywhere.

Fallback: arrow/WASD keys let players who cannot use their voice still play. The experience is intentionally different — voice is the primary design.

## Mechanics

### Pitch detection
- Autocorrelation on a 2048-sample buffer at ~44 kHz.
- RMS gate of 0.012 filters silence.
- Self-tone suppression prevents the game's own synth beeps from moving the ship.

### Calibration
- Player hums six or more distinct notes.
- `rangeLow` and `rangeHigh` are set from the observed frequencies.
- If the range is too narrow (<40 Hz), sensible defaults are used.

### Level structure
- 40 hand-designed levels grouped into four tiers.
- Each tier has a colour palette and lore name.

| Tier | Levels | Theme name | Crystal colour |
|------|--------|------------|----------------|
| Easy | 1–10 | Dawn Staff | Teal |
| Medium | 11–20 | Violet Hall | Purple |
| Hard | 21–30 | Amber Pit | Orange |
| Expert | 31–40 | Crimson Finale | Red |

### Level parameters
Each level defines: `len` (finish distance), `speed`, `gap` (hole size), `multi` (chance of double/triple holes), `col` (collectible chance), `bpm` (beat for PERFECT grading), and starting `lives`.

### Gates
- Generated procedurally within level constraints.
- One, two, or three holes per gate.
- Slabs fill the remaining vertical space.

### Harmony notes (lives)
- Twelve notes displayed as a vertical staff on the left.
- Losing all twelve ends the run.
- Collecting a gold pickup restores one note (max 12).

### Star rating
| Stars | Requirement |
|-------|-------------|
| 1 ★ | Finish the level |
| 2 ★★ | Finish with zero front-hits |
| 3 ★★★ | Finish with zero front-hits AND ≥45% PERFECT clears |

Best star count per level is saved in `localStorage`.

### Bounce mechanic
When the ship hits the floor or ceiling it bounces elastically. Some levels (e.g. "Bounce Lesson", "Rubber Hall") encourage deliberate bouncing.

## Content today vs intended design

### What the prototype implements now
- Full 40-level campaign with progression unlock (1 star unlocks next level).
- Pitch-to-height mapping with real-time Web Audio analyser.
- Calibration flow for personal vocal range.
- Keyboard fallback.
- Local save of progress and stars.
- Beat-sync grading (PERFECT / GREAT / GOOD / off-beat).
- Hold-note multiplier.
- Simple synth tones for feedback.

### What was shown in earlier concepts but is not in the code
- 3D canyon/staff aesthetic — the August 2026 clip described "pitch = height on 3D staff" with teal hoops and green blocks. The current code renders a 2D canvas with flat gates.
- Distinct "BOING" and "NEAR" sound effects — the code plays generic triangle-wave beeps.
- Endless runner mode — the original brief mentioned endless play; the shipped version is level-based only.

### Known gaps
- No pause menu or mute toggle.
- No touch controls for mobile.
- No multiplayer or leaderboard.
- No persistent cloud save (localStorage only).

## Visual direction

The current build uses a minimal dark canvas with coloured note labels and a glowing ship. Each tier shifts the fog colour and crystal accent to mark progression.

The Face For Games site shows AI-generated concept art of a sleek canyon with 3D terrain — that look is aspirational, not yet implemented.

## Where the game is aiming

Based on site copy and the original brief:
- Voice-controlled Flappy Bird with musical theming.
- 40 curated levels progressing from gentle to demanding.
- Accessibility first: local audio processing, keyboard fallback.

The site notes that games "will be developed further over time" and that "multiplayer will be added where it fits". No specific roadmap for Note Pilot has been stated.

## Open questions for Mal

1. Should the prototype move towards the 3D canyon look shown on the site, or stay 2D?
2. Is an endless mode wanted alongside the 40-level campaign?
3. Are mobile / touch controls a priority?
4. Any plan for sound-effect polish (distinct BOING, NEAR, threading-gap combo sounds)?
5. What accessibility features beyond keyboard fallback should be added (e.g. visual-only pitch indicator, colour-blind palettes)?
6. Should progress sync across devices via Lovable Cloud or another backend?
7. Any interest in multiplayer (e.g. ghost runs, leaderboards, co-op duets)?
