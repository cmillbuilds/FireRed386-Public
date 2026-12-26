# Known limitations and testing status

These notes cover v1.4.0 only. A gap in testing means the outcome remains uncertain.

The patch and an existing finished game matched their recorded checksums. Earlier clean-base reconstruction was documented. A fresh installation from this public download, cold boot and save/reload have not been independently repeated for launch. Full campaign, Delta, physical hardware, older-save migration, long-term saves, postgame return routes and a 386-caught run on one save remain unconfirmed.

## Things you may notice

- Some in-game version text may say RC2. The final game is byte-identical to that build. Verify the [finished checksum](INSTALLATION.md#verify-the-files) before applying anything else.
- The Pokédex can show **Area Unknown** for gifts, fossils, evolutions and scripted encounters. Use the [species guide](POKEMON-AVAILABILITY.md).
- External save editors may clear Mint effects. Avoid editing your only copy.
- The collection model assumes every required event and route can be completed. Save before one-time events, especially fossil pickups and legendary battles.

## Testing status

| Area | Evidence | Open checks |
| --- | --- | --- |
| Installation | Installer length, SHA-256, BPS integrity and finished game hash checked. Prior reconstruction tests recorded. | Recheck the download and both hashes if installation fails. |
| Devices | Selected routes tested in an emulator with staged progress. | Full campaign, Delta, physical hardware, timing and long-term saves. |
| Saves | Backup and cold-start procedure documented. | Migration of older saves, map transitions, PC storage and repeated reloads. |
| Postgame | Selected entrances, gates and scripted battles tested. | Natural progression, return paths, ticket delivery, retreats, knockouts, blackouts and captures with a full party. |
| Collection and battles | Routes modeled for six starter and fossil choices. Trainer records checked against the game. | A 386-caught save, every rival branch and League rematch. |

If something goes wrong, preserve the prior save, record the exact location and [report it](../CONTRIBUTING.md).

[Guide index](../README.md#player-guides)
