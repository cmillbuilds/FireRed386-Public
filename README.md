# FireRed386 · v1.5.1 Definitive Edition

**[Download the latest cumulative BPS](https://github.com/cmillbuilds/FireRed386-Public/raw/refs/heads/main/releases/v1.5.1/FireRed386-v1.5.1-Cumulative.bps)** · [Player ZIP](https://github.com/cmillbuilds/FireRed386-Public/raw/refs/heads/main/releases/v1.5.1/FireRed386-v1.5.1-Definitive-Edition.zip) · [Installation and checksums](docs/INSTALLATION.md) · [Screenshots](screenshots/README.md) · [Player guides](#player-guides)

**You can catch your own starter in FireRed386.** Take Bulbasaur, Charmander or Squirtle from Oak, or head into the **Pallet Research Preserve** with 30 Safari Balls. Explore 36 habitats and run from any encounter you want to pass up. The first Pokémon you catch becomes your partner for the trip through Kanto.

| At Oak’s lab | First throw | Back in the lab |
| :---: | :---: | :---: |
| [![Prompt to catch a first partner in the Lab Sanctuary](screenshots/pallet-research-preserve/lab-sanctuary.png)](screenshots/pallet-research-preserve/lab-sanctuary.png) | [![The Sanctuary menu offers Ball or Run with 30 Safari Balls left](screenshots/pallet-research-preserve/safari-balls.png)](screenshots/pallet-research-preserve/safari-balls.png) | [![Lv. 5 Spheal is the only Pokémon in the party](screenshots/pallet-research-preserve/spheal-party.png)](screenshots/pallet-research-preserve/spheal-party.png) |

[Browse all 36 Sanctuary habitats](screenshots/pallet-research-preserve/README.md) · [See Cmill’s IVs, EVs, Rename option and move categories](screenshots/README.md)

FireRed386 is a single-player Pokémon FireRed hack for Game Boy Advance. You still take on Kanto’s eight Gyms, chase Team Rocket and head for the Indigo Plateau. What changes is who you can bring with you, how you train them and what’s waiting after the League.

I started with a simple goal. I wanted to catch all **386 Pokémon from the first three generations** in one game, without trading. The name stuck. Definitive Edition brings the Pokédex to **415** with seven baby Pokémon and 22 later evolutions from those same families.

## Which patch do I use?

Mom gives you the Running Shoes the first time you come downstairs. The new title artwork still reads **v1.5.0**. Check the patched game’s CRC32 to confirm you’re on **v1.5.1** (`7CB47925`). [Release notes](releases/v1.5.1/README.md)

The latest release provides two BPS patches. **Apply only one patch** to a copy of your game.

| Your starting game | CRC32 | Patch |
| --- | --- | --- |
| Original FireRed USA v1.0 | `DD88761C` | [Cumulative BPS](https://github.com/cmillbuilds/FireRed386-Public/raw/refs/heads/main/releases/v1.5.1/FireRed386-v1.5.1-Cumulative.bps) |
| Released FireRed386 v1.5.0 | `D4A94058` | [Upgrade BPS](https://github.com/cmillbuilds/FireRed386-Public/raw/refs/heads/main/releases/v1.5.1/FireRed386-v1.5.1-Upgrade-D4A94058.bps) |

The finished game is 32 MiB with CRC32 **`7CB47925`**. If you’re coming from v1.4.0, start with your original FireRed USA v1.0 file. Back up your battery save, start a fresh game and enable the emulator clock for time-based evolutions. No ROM is included.

## Known issues in v1.5.1

Reported during the developer's AYN Thor playthrough on December 27, 2026. Fixes are not yet verified.

| Issue | Status / workaround |
| --- | --- |
| Headbutt encounter freeze | High priority. Running from a wild Caterpie at a Viridian Forest Headbutt tree caused a freeze with no music. Avoid Headbutt encounters for now and save regularly. |
| Generic battle move announcement | Reproduced for both player and opponent Pokémon: rival Growlithe (FIRE), rival Umbreon (DARK), player Nidoking using Poison Jab (POISON), and player Arcanine using Fire Fang (FIRE). Move selection names display correctly. v1.5.2 target: correct the shared battle announcement routine to display actual move names, verify all 68 added moves for both sides, and preserve damage, effects and animations. Expanded move-ID lookup is suspected; root cause and full affected count remain unverified. |
| Cinnabar ferry artwork | Reported visual regression to the earlier ferry design. |
| Title screen artwork | Reported graphical glitch in the custom opening artwork; exact trigger not yet established. |
| Extra TMs outside the TM Case | Known limitation, not a new bug. The eight additional reusable TMs are accessible through Bag → Items. |

Rare Candy repeat-use after evolution and repeated medicine use have been confirmed fixed by the developer's playthrough. Grovyle learning Leaf Blade at level 29 is also confirmed and is not a bug.

Please include your game version, emulator, location and reproduction steps when [reporting an issue](https://github.com/cmillbuilds/FireRed386-Public/issues).

## Gameplay screenshots

| IVs and EVs | Rename from the party menu |
| :--- | :--- |
| [![Spheal’s Pokémon Skills page with IVs and EVs side by side](screenshots/v1.5.1/spheal-iv-ev.png)](screenshots/v1.5.1/spheal-iv-ev.png) | [![Spheal’s party menu with Rename between Item and Cancel](screenshots/v1.5.1/party-rename.png)](screenshots/v1.5.1/party-rename.png) |
| Press **A** on **Pokémon Skills** to see both values for all six stats. | Select a Pokémon outside battle, then choose **Rename** below **Item**. |

| Physical · Peck | Special · Water Gun | Status · Defense Curl |
| :--- | :--- | :--- |
| [![Nidoran♂ using the move summary for Peck, Physical, 35 power](screenshots/v1.5.1/peck-physical.png)](screenshots/v1.5.1/peck-physical.png) | [![Spheal’s Water Gun, Special, 40 power](screenshots/v1.5.1/water-gun-special.png)](screenshots/v1.5.1/water-gun-special.png) | [![Spheal’s Defense Curl, Status, no base power](screenshots/v1.5.1/defense-curl-status.png)](screenshots/v1.5.1/defense-curl-status.png) |
| Nidoran♂ uses Attack. | Spheal uses Special Attack. | Spheal raises its Defense. |

[Open the full gallery](screenshots/README.md)

## What changes from the original FireRed?

### Find the other starters

All nine Kanto, Johto and Hoenn starters also have rare wild encounters. If you picked Charmander and still want Bulbasaur, try the grass in Viridian Forest. It has a 1% encounter rate there.

### Complete more families on one save

- Wild encounters across Kanto and the Sevii Islands include Pokémon from all three original regions. All five fossils have acquisition routes, so the choice in Mt. Moon won’t permanently lock you out of the other fossil.
- Former trade evolutions have single-player methods. You can evolve Pokémon outside the Kanto Pokédex before getting the National Dex.
- Eleven new evolution items are hidden around the world and sold in Celadon. Some Pokémon evolve through friendship, time of day, a move they know, a party member or a specific location.
- In southern Viridian Forest, a tutor teaches Headbutt. Try the tree beside him for a chance at an early Aipom, Hoothoot, Heracross or Caterpie.
- Egg cycles advance every 128 steps. New shiny rolls have odds of **1 in 512**, improving to **1 in 128** with the Shiny Charm.

<details>
<summary>See all 29 additions and a few evolution examples</summary>

**Seven babies** · Budew, Chingling, Bonsly, Mime Jr., Happiny, Munchlax and Mantyke.

**22 evolutions** · Ambipom, Dusknoir, Electivire, Froslass, Gallade, Glaceon, Gliscor, Honchkrow, Leafeon, Lickilicky, Magmortar, Magnezone, Mamoswine, Mismagius, Porygon-Z, Probopass, Rhyperior, Roserade, Tangrowth, Togekiss, Weavile and Yanmega.

Level up Eevee in Viridian Forest for Leafeon or in the designated Icefall Cave area for Glaceon. Aipom needs Double Hit, and Mantyke needs a Remoraid in the party. [See all 29 evolution methods](releases/v1.5.0/#additional-evolution-paths).

</details>

### Build a team around individual moves

**The physical/special split is in.** Fire Punch uses Attack and Flamethrower uses Special Attack. Summary icons show Physical, Special and Status moves. The game keeps the pre-Fairy type chart, with changes to individual Pokémon including Water/Steel Blastoise, Fire/Dragon Charizard and Bug/Dragon Flygon.

- New ability options include Technician, Adaptability, Iron Fist and Skill Link. For example, Scizor can use Technician and Eevee can have Adaptability.
- All **68 added moves** have level-up sources. The [move list](releases/v1.5.0/Moves.csv) shows which species learn each move, at what level and through which egg routes.
- **58 reusable TMs** include the original 50 in the TM Case and eight new discs in **Bag → Items**. Find the new discs in item balls or buy them from the TM clerk on Celadon Department Store 2F. The 15 ordinary move tutors are reusable too.
- The TM Case shows type, category, power, accuracy and effect. For seven field HMs, a compatible party member, the HM and the right badge let you use the field action without sacrificing a move slot.

<details>
<summary>See all eight new TMs, free pickups and shop prices</summary>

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

[Check compatibility and pickup coordinates](releases/v1.5.0/Machines.csv)

</details>

### Take on revised trainers

Route trainers, Team Rocket, Gym Leaders, your rival, the Elite Four and the Champion have revised teams and movesets. Selected battles have different lineups based on your level. Later fights and rematches use held items, abilities, natures, IVs and EVs tailored to each Pokémon’s role. Opponents use **45 of the 68 added moves**.

<details>
<summary>Boss spoilers and complete team sheets</summary>

Your rival starts with Eevee and later fields Umbreon and Electivire. Giovanni’s Viridian Gym team includes a Solid Rock Rhyperior with a Sitrus Berry, Earthquake and Stone Edge.

[Browse 619 lineups](releases/v1.5.0/Teams.csv) across 593 trainer IDs. Alternate versions of the same battle count separately. [See how often each added move appears](releases/v1.5.0/TrainerMoves.csv).

</details>

### Train and adjust your team

| Where | What you can do |
| --- | --- |
| Your PC | Withdraw up to 999 optional Rare Candies. Candy level limits rise with badges, from 16 before Brock to 100 after badge eight. |
| Cerulean Pokémon Center | Relearn moves with mushrooms. Buy ₽980 vitamins, nature Mints, Ability Capsules and EV-reducing berries, or reset all EVs. Capsules switch between available standard abilities. |
| Celadon Department Store | Stock up on stones, evolution equipment and TMs. |
| Indigo Plateau | Buy a Bottle Cap for ₽5,000 to raise the first imperfect IV to 31, or a Gold Bottle Cap for ₽25,000 to raise all six. |
| Around Kanto and the islands | Look for seven visible and seven hidden Big Nuggets worth ₽30,000 each. |

### Spend less time in menus

- Instant text is on by default. Pokémon Center healing and field move animations are faster.
- Mom gives you the Running Shoes at home. You can run indoors. To set your default, press **SELECT** in the START menu. Hold **B** to reverse the setting temporarily.
- Rename a Pokémon from the party menu. Press **SELECT** in its action menu to check field HMs, or **A** on the Skills page to see IVs and EVs side by side.
- Press **SELECT** during an ordinary catchable wild battle for Poké Balls. Buying regular Poké Balls in groups of ten earns one Premier Ball per ten.
- The Items pocket holds 64 entries. When Repel wears off, you can renew it with the strongest one in your Bag. Read the sign in Pallet Town for in-game tips.

### Explore beyond the League

Visit Cinnabar to unlock two-way ferry travel with Vermilion. After the League, explore **31 added maps across 13 destinations** with 14 additional scripted encounters, new paths and linked vault puzzles. The legendary beasts have fixed locations, and seven returning encounters have recovery checks. The [postgame guide](docs/POSTGAME.md) keeps puzzle solutions tucked away until you want them.

## Player guides

Start with the [v1.5.1 guide](docs/INSTALLATION.md). The gameplay tables carry over from v1.5.0. See [evolution methods](docs/INSTALLATION.md#additional-evolution-paths), [evolution item locations](releases/v1.5.0/Hidden.csv), [TM compatibility](releases/v1.5.0/Machines.csv), [learnsets](releases/v1.5.0/Moves.csv) and [trainer teams](releases/v1.5.0/Teams.csv).

**Testing status** · Patch reconstruction and targeted emulator checks passed. A full campaign, catching all 415 on one save, older-save migration, Delta and AYN Thor still need verification. [Read the test notes](releases/v1.5.1/README.md#test-coverage-and-limits).

**Historical references:** The following v1.4.0 references cover the original 386 and earlier mechanics. Use the v1.5.1 guide above for current odds, items, teams and additions.

| I want to… | Guide |
| --- | --- |
| See the main changes | [Features (v1.5.1)](docs/FEATURES.md) · [Controls, items and training (v1.5.1 plus historical notes)](docs/ITEMS-AND-MECHANICS.md) |
| Find a Pokémon | [All 386 routes](docs/POKEMON-AVAILABILITY.md) · [Wild encounters by map](docs/ENCOUNTERS.md) |
| Evolve a Pokémon | [Evolution methods and fossils](docs/EVOLUTION-GUIDE.md) |
| Plan a team | [Types, abilities, stats and learnsets](docs/SPECIES.md) · [Move categories](docs/MOVES.md) |
| Scout a fight | [Bosses, rival branches and rematches](docs/BOSS-BATTLES.md) |
| Explore after the credits | [Sanctuaries, tickets and encounters](docs/POSTGAME.md) |

## Community

[Report a bug or suggest a change](CONTRIBUTING.md) · [Version history](CHANGELOG.md) · [Roadmap](ROADMAP.md)

FireRed386 and its updates are free. If you’d like to support my work or follow development, you can find me on Patreon.

[Follow Cmill Builds on Patreon](https://www.patreon.com/c/CmillBuilds) · [Optional one-time $5 support](https://www.patreon.com/CmillBuilds/posts/support-179438358)

[Credits](docs/CREDITS.md) · [Rights and distribution](RIGHTS.md)

Unofficial, independent fan project. Unaffiliated with Nintendo, Game Freak, Creatures or The Pokémon Company. No game ROM is included.
