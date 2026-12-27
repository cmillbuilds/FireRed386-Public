# FireRed386 v1.5.1 Definitive Edition

[Latest cumulative BPS](https://github.com/cmillbuilds/FireRed386-Public/raw/refs/heads/main/releases/v1.5.1/FireRed386-v1.5.1-Cumulative.bps) · [Upgrade from v1.5.0](https://github.com/cmillbuilds/FireRed386-Public/raw/refs/heads/main/releases/v1.5.1/FireRed386-v1.5.1-Upgrade-D4A94058.bps) · [Checksums and QA](../releases/v1.5.1/README.md)

Back up your ROM and battery save. Apply only one BPS patch using a BPS patcher. For a clean installation use FireRed USA v1.0 (CRC32 `DD88761C`); for the upgrade use released v1.5.0 (`D4A94058`). Both produce a 32 MiB ROM with CRC32 `7CB47925`. Enable the emulator clock. Fresh saves are recommended; migration is not reverified. Mom gives Running Shoes on the first downstairs visit. The title artwork still reads v1.5.0. Use the finished CRC32 to identify the release.

[Gameplay screenshots](../screenshots/README.md) · [Input and patch hashes](../releases/v1.5.1/checksums.json)

## Bringing an older save

Make a separate copy of your battery save before patching. Keep the original game and save together. If you try your existing progress, load a copy of the in-game save after a cold start. Avoid resuming a save state from an earlier build.

## Eight reusable TMs

Look for a visible item ball in each area or buy the discs from the TM clerk on Celadon Department Store 2F. Choose **Bag → Items → Use**. The original 50 TMs and eight HMs stay in the TM Case.

| Disc | Move | Free pickup | Celadon price | Compatible species |
| --- | --- | --- | ---: | ---: |
| TM71 | Stone Edge | Victory Road | ₽6,500 | 44 |
| TM76 | Stealth Rock | Mt. Moon | ₽4,000 | 53 |
| TM79 | Dark Pulse | Rocket Hideout | ₽5,000 | 33 |
| TM81 | X-Scissor | Safari Zone | ₽4,500 | 26 |
| TM84 | Poison Jab | Pokémon Mansion | ₽4,500 | 40 |
| TM89 | U-turn | Viridian Forest | ₽5,000 | 38 |
| TM91 | Flash Cannon | Power Plant | ₽5,000 | 22 |
| TM92 | Trick Room | Pokémon Tower | ₽4,000 | 48 |

[Machines.csv](../releases/v1.5.0/Machines.csv) lists compatible Pokémon and pickup coordinates. [Moves.csv](../releases/v1.5.0/Moves.csv) lists all 68 added moves with level-up and egg sources. [Grants.csv](../releases/v1.5.0/Grants.csv) identifies 195 new level-up entries across 147 species. All previous level-up entries remain. The six moves previously limited to egg lists among those two routes were Seed Bomb, Leaf Storm, Zen Headbutt, After You, Stealth Rock and Power Split.

[Teams.csv](../releases/v1.5.0/Teams.csv) includes the updated trainer moves. Opponents have 45 of the 68 moves across the mapped lineups. [TrainerMoves.csv](../releases/v1.5.0/TrainerMoves.csv) counts assignments across variants.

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

Both v1.5.1 patches produced the same verified game. See the [v1.5.1 test notes](../releases/v1.5.1/README.md#test-coverage-and-limits) for the title and Running Shoes checks.

### Earlier v1.5.0 testing

Staged GBA.js checks covered 415 species learnsets, all 3,320 new TM compatibility decisions, eight purchases, eight pickups, move teaching and 619 trainer lineups.

Earlier v1.5.0 GBA.js checks covered the title, party Rename, a Rare Candy evolution followed by reuse, nine badge states, the Indigo purchases and Gold Cap application, all 11 pickups, and ferry travel before and after saving. Tests used a disposable save, staged positions and inventory as needed.

The native party builder matched species and levels for 619 lineups across 593 linked trainer IDs. Other table entries include placeholders and unplaced records. All 29 additional evolution rules passed direct engine checks with controlled conditions, including time, resulting species writes, stat recalculation and PC deposits. These checks do not play every battle or evolution animation.

A full campaign, every visual transition and encounter, all 415 catches on one save, long-term saves, older-save migration, Delta and AYN Thor remain unverified. Start fresh and keep your backups.

Unofficial fan project. No game image, BIOS or save is included. See [credits](CREDITS.md) for artwork acknowledgments.
