# ASE-FillFertilizer

/fert tops up every owned crop plot in range with Fertilizer, pooled from the player's own inventory and any nearby owned Dung Beetle. Same even-split water-filling distribution FillTurret's /fill uses for turrets/ammo.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
**Main settings** (all in `config.json`, explained in `config-commented.jsonc`)
- `Enabled`: Enables the plugin.
- `Command`: Chat command a player types to fill nearby owned crop plots. Auto-prefixed with "/" if missing.
- `Range`: Only crop plots (and Dung Beetles - see below) within this many Unreal units of the player are included - not foundation tiles. A standard ARK foundation is ~300 units per side, so 6300 units is roughly a...
- `CooldownSeconds`: Minimum seconds a player must wait between uses, to prevent spamming the command.
- `RequireAdmin`: Restricts the command to server admins (bIsAdmin) if true.
- `OnlyOwnTribe`: Only include crop plots/Dung Beetles on the player's own tribe/team.
- `ChatPrefix`: Fertilizer pooled from the player's own inventory AND any nearby owned Dung Beetle's inventory (it passively produces Fertilizer over time) is distributed across every owned crop plot in range up to each plot's own...
- `LogUses`: Logs steam ID, crop plot count, and total fertilizer moved on every use.
- `FertilizerClasses`: Only items whose class name contains one of these fragments (case- insensitive substring) are ever treated as fertilizer.
- `SourceDinoClasses`: Only tamed dinos whose class name contains one of these fragments are ever counted as a fertilizer source. Add another fragment here if you want a different dino (or a modded one) to also count. Covers both...
- `CropPlotClassNameFilters`: Only structures whose own class name contains one of these fragments (case-insensitive plain substring) ever count as a crop plot. "cropplot" alone covers every vanilla size/variant...

## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/FillFertilizer/` and run `plugins.load FillFertilizer` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
