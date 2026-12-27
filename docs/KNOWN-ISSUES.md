# Known limitations

[v1.5.1 release notes and patches](../releases/v1.5.1/README.md) · CRC32 `7CB47925` · [Gameplay screenshots](../screenshots/README.md)

## v1.5.1

The title artwork reads v1.5.0. Verify the finished CRC32 above. Both installers reproduced the same build. [Targeted tests](../releases/v1.5.1/README.md#test-coverage-and-limits) covered the title, new game and Running Shoes. The Pewter check used staged progression. Back up your battery save. Full campaign, device compatibility and save migration checks remain open.

## Earlier v1.5.0 testing

The TM revision passed clean and incremental reconstruction and staged checks covering 415 species learnsets, 3,320 additional TM compatibility decisions, eight purchases, eight pickups, teaching and 619 trainer lineups. The 29 added species do not have footprint artwork; this is a deferred cosmetic limitation, not a release blocker.

The clean patch rebuilt the verified 32 MiB game. GBA.js checks covered the title, party Rename, a Rare Candy evolution followed by reuse, nine badge states, the Indigo purchases and Gold Cap application, all 11 pickups, and ferry travel before and after saving. Tests used a disposable save, staged positions and inventory as needed.

The native party builder matched species and levels for 619 lineups across 593 linked trainer IDs. Other table entries include placeholders and unplaced records. All 29 additional evolution rules passed direct engine checks with controlled conditions, including time, resulting species writes, stat recalculation and PC deposits. These checks do not play every battle or evolution animation.

A full campaign, every visual transition and encounter, all 415 catches on one save, long-term saves, older-save migration, Delta and AYN Thor remain unverified. Start fresh and keep your backups.

Unofficial fan project. No game image, BIOS or save is included. See CREDITS.md for artwork acknowledgments.
