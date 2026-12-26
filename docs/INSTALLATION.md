# Install FireRed386 v1.4.0

## What to download

[Download the cumulative BPS](https://github.com/cmillbuilds/FireRed386-Public/raw/refs/heads/main/releases/v1.4.0/FireRed386_v1.4.0_Cumulative_from_FireRed_USA_v1.0.bps) or open the [release folder](../releases/v1.4.0/).

`FireRed386_v1.4.0_Cumulative_from_FireRed_USA_v1.0.bps`

This single BPS file includes all earlier changes. You do not need a previous version. If you downloaded a repository archive, look in releases/v1.4.0.

## Before patching

Use your own legally obtained original USA v1.0 FireRed cartridge. Where permitted by local law, use a compatible GBA cartridge reader and its backup software to make an unmodified .gba copy on your computer. Choose the game ROM backup option, separate from save backup. Check the file hash below to identify the revision. If it differs, do not apply the patch. This project does not supply or link to commercial ROM downloads.

Use a clean, unmodified **Pokémon FireRed USA v1.0** dump from a cartridge you legally own. Extract the .gba file from any archive before checking it. A filename alone cannot identify the revision. LeafGreen, v1.1, translations, randomizers and previously patched copies are incompatible with this installer.

The patch and an existing finished game matched their recorded checksums. Earlier clean-base reconstruction was documented. A fresh installation from this public download, cold boot and save/reload have not been independently repeated for launch. Full campaign, Delta, physical hardware, older-save migration, long-term saves, postgame return routes and a 386-caught run on one save remain unconfirmed.

Keep your original dump in a separate folder. Make a backup of any existing in-game save before opening a new ROM.

## Verify the files

| File | Bytes | CRC32 |
| --- | ---: | --- |
| Original USA v1.0 | 16,777,216 | `DD88761C` |
| Cumulative BPS | 188,538 | Use SHA-256 below |
| Finished v1.4.0 | 16,777,216 | `BBBD4D44` |

Compare all 64 characters of each SHA-256 hash. Uppercase and lowercase are equivalent.

**Original USA v1.0**

`3d0c79f1627022e18765766f6cb5ea067f6b5bf7dca115552189ad65a5c3a8ac`

**Cumulative BPS**

`5d98c5d2a2da76d15d0e0e5eef914958275ca03024e64c52817aa5494ad7c471`

**Finished v1.4.0**

`70bf46168866e5da3306cc37d772f6806e8ace0ba551b6fc707c75de5300abd1`

Run the command for your system in the folder containing the file. Replace `filename` with the exact filename, including its extension. Repeat for the original, the patch and the output.

| System | Command |
| --- | --- |
| Windows PowerShell | `Get-FileHash -Algorithm SHA256 -LiteralPath "filename"` |
| macOS Terminal | `shasum -a 256 "filename"` |
| Linux terminal | `sha256sum "filename"` |

On a phone, use a local file checksum utility or verify the files on a computer before transferring the finished game to your device. Keep your ROM local.

## Apply the patch once

1. Open an offline BPS patcher such as Floating IPS (Flips). Choose **Apply Patch**.
2. Select the cumulative .bps file when prompted for the patch. Select your clean .gba when prompted for the source.
3. Save the output under a fresh name such as `FireRed386-v1.4.0.gba`. Keep the original intact.
4. Check the output against the finished hash above. If it differs, stop. Recheck both inputs and repeat from a clean copy. Never bypass a source warning.
5. Open the finished .gba in your GBA emulator. Start a new game, use the in-game Save command, close the emulator completely and reopen the game. Choose Continue and confirm your progress before settling in.

## Bringing an older save

A fresh start is the safest option. Older save migration has limited testing. If your current game already matches the finished hash, no patch is needed.

1. In the old game, save inside a Pokémon Center away from changed maps. Export the in-game battery save and keep an untouched copy with the matching game version.
2. Install v1.4.0 separately from a clean base. Import a **copy** of the battery save using your emulator’s save import feature. For emulators that match files by name, use the new game’s base filename and the emulator’s expected save extension.
3. Start from a cold boot. Avoid loading a save state made on another version. Check your location, party, Bag and PC, then save and reload again.
4. If anything looks wrong, stop and restore the original game and matching backup together. Never downgrade a save made on a new map. Never overwrite the only good copy.

For help, see the [FAQ](FAQ.md), [testing limits](KNOWN-ISSUES.md) and [reporting instructions](../CONTRIBUTING.md).

[Guide index](../README.md#player-guides)
