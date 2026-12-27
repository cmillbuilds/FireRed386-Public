# FireRed386 v1.5.1 | title and early Running Shoes update

A narrowly scoped follow-up to v1.5.0 Definitive Edition. No new species, moves, trainer teams, encounters, music, or battle mechanics were added.

## Changes

- The title screen uses Cmill's supplied 240 × 160 artwork, converted to the GBA's RGB555 palette. It is static and retains the artwork's original v1.5.0 label.
- Press Start once to proceed through the normal start flow.
- Mom gives the Running Shoes on the first downstairs visit. Existing shoe ownership is respected; the gift does not repeat.
- The Pewter aide is removed. The original route progression trigger remains as a silent compatibility fallback.

## Installation

Apply ONE patch to a copy of your own matching game. Back up battery saves. No game ROM is included.

| Starting game | CRC32 | BPS |
|---|---|---|
| Clean FireRed USA v1.0 | DD88761C | FireRed386-v1.5.1-Cumulative.bps |
| Released FireRed386 v1.5.0 | D4A94058 | FireRed386-v1.5.1-Upgrade-D4A94058.bps |

Both independently reconstruct the same 32 MiB target:
- CRC32: 7CB47925
- SHA-256: 91e5f2e0039d7ad997618e604f6292ccf03ccd5dfc1faa84bcc03629d3f9607c

Patch SHA-256:
- Cumulative: 1faf3f565c74d3fb7cf018450f92cbc99f10c9b5a770322b47143a98553f46a1
- Upgrade: 68792d47f0c6eedecb47ae045139dc38947c2883abc3526b228cf88cf72bd5d6

Targeted headless GBA.js testing: static title rendering, one-press start, actual new game, downstairs gift, house exit, B-button running (four tiles vs two in 32 frames), and no repeated gift on revisiting the house. Pewter's former aide trigger was tested after a debug warp and staged progression variable: walking across it advanced the variable silently. Both patches were independently decoded and compared byte for byte. Full campaign, actual hardware, Delta/Thor and existing save migration have not been reverified for this revision. Keep your original save and v1.5.0 ROM as backups.
