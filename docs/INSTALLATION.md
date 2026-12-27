[Download the cumulative BPS](https://github.com/cmillbuilds/FireRed386-Public/raw/refs/heads/main/releases/v1.5.0/FireRed386-v1.5.0-Cumulative.bps)

# FireRed386 v1.5.0 Definitive Edition

Cmill Builds · December 26, 2026 · Game Boy Advance

## Install from FireRed USA v1.0

1. Back up your game and battery save. Extract your own unmodified US revision 0 game file. Check the source below. Revision 1 and modified games need a different source.
2. In a BPS patcher such as Floating IPS, choose Apply Patch, select `FireRed386-v1.5.0-Cumulative.bps`, then select your clean game. Save the output with a new filename. This one patch includes the previous updates.
3. Verify the output, start a new game in a separate save slot or folder and use in-game saves. Enable the emulator clock for time-based evolutions. Keep old save states separate. Stop if any checksum differs.

| File | Bytes | CRC32 | SHA-256 |
| --- | ---: | --- | --- |
| FireRed USA v1.0 | 16,777,216 | DD88761C | `3d0c79f1627022e18765766f6cb5ea067f6b5bf7dca115552189ad65a5c3a8ac` |
| Cumulative BPS | 1,848,788 | See BPS footer | `e7a59c5c3a523d0da5c4b9d2e95fb72e7b1745e5bb8faa63dfb5137691805a00` |
| Patched game | 33,554,432 | 9C3BED68 | `eeb062caaceb767e26664a6dac4ef0c56390bd59a3c881bb130902b9badc84a1` |

## Starting out

- Pick a lab starter or try the Pallet Research Preserve. The first catch becomes your partner. The expanded Pokédex has 415 entries, including seven babies and 22 evolutions.
- Read the Pallet sign for controls. Choose Rename in the party menu. Press SELECT in the party action menu for HM information or during a regular wild battle to open Balls.
- In southern Viridian Forest, speak to the boy by the tree to teach Headbutt. Interact with the tree beside him with a partner that knows the move. Each attempt has a 70% miss chance. Level 5 encounters are Caterpie (15%), Hoothoot (10%), Aipom (3%) and Heracross (2%).
- Visit Cerulean for vitamins and Celadon for evolution supplies. Indigo Plateau sells a Bottle Cap for ₽5,000 and a Gold Bottle Cap for ₽25,000. A regular cap raises the first imperfect IV to 31 in HP, Attack, Defense, Speed, Special Attack, Special Defense order. Gold raises all six.
- Rare Candy limits by badge count from zero through eight are 16, 28, 36, 42, 48, 48, 54, 60 and 100. Fresh shiny odds stay at 1/512 and 1/128 with the Shiny Charm.
- Visit Cinnabar to unlock the two-way ferry with Vermilion. Talk to the sailor to travel.
- Gary keeps his Electivire progression. Giovanni brings Rhyperior to Viridian Gym. Later teams include adaptive variants and competitive rematches.

## Evolution supplies

Each of these items is sold in Celadon and has one hidden pickup. For held items, level up at the indicated time.

| Item | Hidden location | Price | Method |
| --- | --- | ---: | --- |
| DUBIOUS DISC | Silph Co. | 4,900 | Use |
| ELECTIRIZER | Power Plant | 4,900 | Use |
| MAGMARIZER | Mt. Ember | 4,900 | Use |
| PROTECTOR | Victory Road | 4,900 | Use |
| REAPER CLOTH | Pokémon Tower | 4,900 | Use |
| RAZOR CLAW | Icefall Cave | 4,900 | Hold at night |
| RAZOR FANG | Sevault Canyon | 4,900 | Hold at night |
| SHINY STONE | Five Island | 2,100 | Use |
| DUSK STONE | Pokémon Tower | 2,100 | Use |
| DAWN STONE | Rock Tunnel | 2,100 | Use |
| OVAL STONE | Safari Zone | 2,100 | Hold by day |

## Additional evolution paths

| From | To | Trigger | Requirements |
| --- | --- | --- | --- |
| BUDEW | ROSELIA | Level | Friendship 220+ / Day |
| CHINGLING | CHIMECHO | Level | Friendship 220+ / Night |
| BONSLY | SUDOWOODO | Level | Know MIMIC |
| MIME JR. | MR. MIME | Level | Know MIMIC |
| HAPPINY | CHANSEY | Level | Hold OVAL STONE / Day |
| MUNCHLAX | SNORLAX | Level | Friendship 220+ |
| MANTYKE | MANTINE | Level | Remoraid in party |
| PORYGON2 | PORYGON-Z | Use | Use DUBIOUS DISC |
| ELECTABUZZ | ELECTIVIRE | Use | Use ELECTIRIZER |
| MAGMAR | MAGMORTAR | Use | Use MAGMARIZER |
| RHYDON | RHYPERIOR | Use | Use PROTECTOR |
| DUSCLOPS | DUSKNOIR | Use | Use REAPER CLOTH |
| ROSELIA | ROSERADE | Use | Use SHINY STONE |
| TOGETIC | TOGEKISS | Use | Use SHINY STONE |
| MURKROW | HONCHKROW | Use | Use DUSK STONE |
| MISDREAVUS | MISMAGIUS | Use | Use DUSK STONE |
| KIRLIA | GALLADE | Use | Use DAWN STONE / Male |
| SNORUNT | FROSLASS | Use | Use DAWN STONE / Female |
| SNEASEL | WEAVILE | Level | Hold RAZOR CLAW / Night |
| GLIGAR | GLISCOR | Level | Hold RAZOR FANG / Night |
| EEVEE | LEAFEON | Level | Viridian Forest |
| EEVEE | GLACEON | Level | Icefall Cave (map 1.110) |
| MAGNETON | MAGNEZONE | Level | Power Plant |
| NOSEPASS | PROBOPASS | Level | Power Plant |
| LICKITUNG | LICKILICKY | Level | Know ROLLOUT |
| TANGELA | TANGROWTH | Level | Know ANCIENTPOWER |
| YANMA | YANMEGA | Level | Know ANCIENTPOWER |
| PILOSWINE | MAMOSWINE | Level | Know ANCIENTPOWER |
| AIPOM | AMBIPOM | Level | Know Double Hit |

## Test coverage and limits

The clean patch rebuilt the verified 32 MiB game. GBA.js checks covered the title, party Rename, a Rare Candy evolution followed by reuse, nine badge states, the Indigo purchases and Gold Cap application, all 11 pickups, and ferry travel before and after saving. Tests used a disposable save, staged positions and inventory as needed.

The native party builder matched species and levels for 619 lineups across 593 linked trainer IDs. Other table entries include placeholders and unplaced records. All 29 additional evolution rules passed direct engine checks with controlled conditions, including time, resulting species writes, stat recalculation and PC deposits. These checks do not play every battle or evolution animation.

A full campaign, every visual transition and encounter, all 415 catches on one save, long-term saves, older-save migration, Delta and AYN Thor remain unverified. Start fresh and keep your backups.

Unofficial fan project. No game image, BIOS or save is included. See CREDITS.md for artwork acknowledgments.


## Bringing an older save

Back up the battery save separately and preserve your original ROM. Migration remains unverified. Use a fresh game for this release.
