# GLASSFALL — Duel of the Ninth Bell

**OpenGame Jam #1 · Genre: Fighting**

Eight bells have fallen silent. Above a ring of shattered glass, the Ninth still
hangs — and it tolls for whoever stands beneath it. Climb a ladder of six
duelists, switch stances mid-combo, parry at the perfect instant, draft a
modifier shard after every victory… and do not be standing still when the bell
speaks.

## How to run

Open `index.html` in any modern browser. That's it — fully offline, no build
step, no network requests. Three.js (r128, MIT) is bundled locally as
`three.min.js` next to `index.html`; both files must stay in the same folder.

Keyboard + mouse recommended. Sound on for the bell (procedural WebAudio SFX
only — there is intentionally no music).

## Controls

| Input | Action |
|---|---|
| W A S D | Move |
| Mouse | Aim (you always face your cursor) |
| Left click | Light attack (hold to keep swinging) |
| Right click / K | Heavy attack |
| Space | Dash (brief invincibility — crosses the bell-wave) |
| Shift / L | Hold to block · tap just before impact to **parry** |
| Q / E or 1·2·3 | Switch stance (instant, no recovery) |
| R | Special when the meter is full |
| Esc / P | Pause |

## Features

- **Ladder of six duelists**, each with distinct AI stats, colors, weapons and
  taunts — from Mira Vell the Pane Dancer to **THE NINTH WARDEN**, a final boss
  who punishes missed parries and hunts anyone the bell staggers.
- **Three stances** — 🗡️ Blade (fast), 🏹 Bow (real projectile arrows, triple
  heavy volley), 🔨 Hammer (slow, huge AoE slam). Switching cancels attack
  recovery, so combos flow weapon-to-weapon. Each stance has its own special
  and its own SFX pitch identity.
- **The Ninth Bell hazard**: every ~13s it telegraphs for 1.5s (shaking,
  flashing, warning ring spreading across the floor), then tolls a shockwave
  you must dash through or block.
- **Draft 1 of 3 modifiers between duels** (damage, dash cooldown, parry
  window, max HP, meter gain, bell ward, …). They stack and persist for the
  whole run, so every climb builds a different duelist.
- Full fighting systems: health / stamina (guard break) / special meter /
  combo counter / 99s timer / score, block-chip, parry stagger, hitstop,
  screen shake, particles, floating damage numbers, camera pullback on
  specials.
- AI that approaches, strafes, kites, blocks, dashes away from heavies and
  arrows, retreats when hurt, switches stances by range, and spends its meter.
- Articulated 3D characters with glasses (no eyes, by design), a cracked-glass
  arena with pillars, floating shards and a hanging bell — all procedural,
  zero external assets.
- Menu / ladder / how-to-play / settings (quality Low-Medium-High with
  pixel-ratio caps for ordinary laptops, sound toggle + volume), pause,
  victory/defeat/champion screens, **Endless Arena** after beating the boss,
  action-driven tutorial hints in the first duel, and `localStorage` progress
  (ladder unlocks, champion flag, best score, endless best, settings).

## Submission notes

- Package: `glassfall.zip` containing only `index.html` (at zip root) +
  `three.min.js`. Screenshots and this README are excluded from the zip.
- Entry point: `index.html`. No server required (works from `file://`).
- No external requests of any kind; first frame renders offline.
- Tested headlessly (Chromium): menu → ladder → duel → stance flow → parry →
  bell telegraph/toll → special → pause → victory → draft pick → next duel →
  boss punish → champion → endless, with zero console errors.
