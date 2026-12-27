# Frequently asked questions

[v1.5.1 release notes and patches](../releases/v1.5.1/README.md) · CRC32 `7CB47925` · [Gameplay screenshots](../screenshots/README.md)

### Why does the title screen say v1.5.0?

The new artwork keeps the original version label. Check the finished game’s CRC32. `7CB47925` is v1.5.1 and `D4A94058` is the earlier v1.5.0 release.

### Is the game included?

No. The [installation guide](INSTALLATION.md) explains how to apply one BPS patch to a copy of your game.

### Why does the patcher reject my file?

Extract the game first. Use the cumulative patch for unmodified FireRed USA v1.0 (`DD88761C`) or the upgrade for FireRed386 v1.5.0 (`D4A94058`). Compare your input and patch with the [checksums](../releases/v1.5.1/checksums.json). Never force a mismatch.

### Why do I see a blank screen or my old game?

Confirm you opened the finished .gba, check its SHA-256 and fully restart the emulator without auto-resuming a state. Back up your battery save before changing settings. Report the emulator version and device if the problem persists.

### Will my save work on Delta or hardware?

Compatibility and migration testing remain open. Start fresh for the lowest risk. For an older game, follow the [save backup procedure](INSTALLATION.md#bringing-an-older-save). An emulator save state is tied to a running version of the game.

### Can I collect everything without a trade?

The Pokédex has 415 entries. See the [additional evolution routes](../releases/v1.5.0/). Some routes require the postgame. A single-save completion run remains unconfirmed. [Earlier 386-species availability guide](POKEMON-AVAILABILITY.md) (historical; does not cover all 415).

### Did I miss my chance at a starter or fossil?

Each first-form starter appears in a distinct 1% land encounter. The other Mt. Moon fossil is in Cerulean Cave. [Historical fossil guide](EVOLUTION-GUIDE.md#fossils)

### Why won’t an HM appear?

Check the badge, HM possession and compatibility. Press SELECT in the Pokémon’s action menu outside battle. The usual restrictions on where to use the move still apply.

### Can I retry a legendary?

Leave and re-enter after a failed encounter. Birth Island requires the puzzle again. A registered catch closes the encounter. [Earlier recovery reference](POSTGAME.md#encounter-recovery); the full v1.5.1 campaign is not yet verified.

### Do I need to pay or join Patreon?

No. The patch, player guides and issue reporting are free. Support is optional.

### How do I report an error in a guide?

Use [the reporting guide](../CONTRIBUTING.md) and include the page, Pokémon or location, what you observed and the version you played.

[Guide index](../README.md#player-guides)
