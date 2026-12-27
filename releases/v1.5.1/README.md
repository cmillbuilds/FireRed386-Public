# FireRed386 v1.5.1 · Definitive Edition

[Gameplay screenshots](../../screenshots/README.md) · [Gameplay data from v1.5.0](../v1.5.0/README.md) · [Checksums](checksums.json)

Mom gives you the Running Shoes the first time you come downstairs. The new title artwork still reads **v1.5.0**. Check the patched game’s CRC32 to confirm you’re on **v1.5.1** (`7CB47925`).

## Screenshot update

| At Oak’s lab | First throw | Back in the lab |
| :---: | :---: | :---: |
| [![Prompt to catch a first partner in the Lab Sanctuary](../../screenshots/pallet-research-preserve/lab-sanctuary.png)](../../screenshots/pallet-research-preserve/lab-sanctuary.png) | [![The Sanctuary menu offers Ball or Run with 30 Safari Balls left](../../screenshots/pallet-research-preserve/safari-balls.png)](../../screenshots/pallet-research-preserve/safari-balls.png) | [![Lv. 5 Spheal is the only Pokémon in the party](../../screenshots/pallet-research-preserve/spheal-party.png)](../../screenshots/pallet-research-preserve/spheal-party.png) |

[Explore the Lab Sanctuary](../../screenshots/pallet-research-preserve/README.md) with all 36 habitats, optional encounter lists and the Spheal catch. [Cmill’s playthrough screenshots](../../screenshots/README.md) show IVs and EVs, party renaming, and the Physical, Special and Status icons. This gallery update leaves both patches unchanged.

## Installation

[Player ZIP](https://github.com/cmillbuilds/FireRed386-Public/raw/refs/heads/main/releases/v1.5.1/FireRed386-v1.5.1-Definitive-Edition.zip) · Includes both patches, instructions and reference tables. SHA-256 `b4b05cf6043777eea247331c08c3205eaac91cca9ea3969fa47a32e91b056fbf`.

Back up your game and battery save. Apply **one** BPS patch to a copy of the matching game. If neither input matches, start with your own unmodified FireRed USA v1.0. No ROM is included.

| Your starting game | Input CRC32 | Download |
| --- | --- | --- |
| FireRed USA v1.0 | `DD88761C` | [Cumulative BPS](https://github.com/cmillbuilds/FireRed386-Public/raw/refs/heads/main/releases/v1.5.1/FireRed386-v1.5.1-Cumulative.bps) |
| FireRed386 v1.5.0 | `D4A94058` | [Upgrade BPS](https://github.com/cmillbuilds/FireRed386-Public/raw/refs/heads/main/releases/v1.5.1/FireRed386-v1.5.1-Upgrade-D4A94058.bps) |

Both patches produce a 32 MiB game with CRC32 **`7CB47925`** and SHA-256 `91e5f2e0039d7ad997618e604f6292ccf03ccd5dfc1faa84bcc03629d3f9607c`.

[Download the two patch hashes](SHA256SUMS.txt) · [Check input, patch and output hashes](checksums.json)

## What changed in v1.5.1

- Press **Start** once on the new title screen. The original 240 × 160 artwork was converted to the GBA’s RGB555 palette.
- The gift from Mom skips players who already have the shoes. The Pewter aide is gone, and the route trigger still advances progression silently.
- Species, moves, encounters, teams, music and battle mechanics are unchanged. The [IV/EV viewer, party renaming and move icons](../../screenshots/README.md) were already available in v1.5.0.

## Test coverage and limits

We independently decoded both BPS files and compared the results byte for byte with the v1.5.1 build. The input, output and patch checksums matched.

Earlier headless GBA.js tests covered static title rendering, one-press start, actual new game, downstairs gift, house exit, B-button running (four tiles vs two in 32 frames), and no repeated gift on revisiting the house. Pewter's former aide trigger was tested with a debug warp and a staged progression variable. Crossing it advanced the variable silently. Full campaign, actual hardware, Delta/Thor and existing save migration have not been reverified for this revision. Keep your original save and v1.5.0 ROM as backups.
