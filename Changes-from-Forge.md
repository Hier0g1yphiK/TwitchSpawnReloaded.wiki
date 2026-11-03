# Changes from Forge

TwitchSpawn Reloaded is a port of iGoodie's [TwitchSpawn](https://github.com/iGoodie/TwitchSpawn) to **Fabric** and **Minecraft 26.3**. The rule language, commands and config files are the same, so your existing `config/TwitchSpawn/` folder carries over. Only a few things changed.

## Platform

| | Forge version | Reloaded |
|---|---|---|
| Mod loader | Forge | Fabric Loader 0.19.5+ with Fabric API |
| Minecraft | up to 1.18 | 26.3 |
| Java | 17 | 25 |

## Updating your rules

TwitchSpawn never overwrites an existing `rules.*.tsl` file, so rules written for an older version must be updated by hand.

### Item NBT is now item components

Minecraft replaced item NBT with [item components](https://minecraft.wiki/w/Data_component_format) in 1.20.5. This affects `DROP` and `CHANGE`:

| Before (1.18) | Now (26.3) |
|---|---|
| `%stick{display:{Name:"\"Stick of Truth!\""}}%` | `%stick[custom_name="Stick of Truth!"]%` |
| `diamond_sword{Enchantments:[{id:sharpness,lvl:5}]}` | `diamond_sword[enchantments={sharpness:5}]` |
| `%leather_helmet{display:{color:16711680}}%` | `%leather_helmet[dyed_color=16711680]%` |

Rules that still use the old `{...}` form fail with a syntax error when the configs load, so they're easy to find with `/ts reloadcfg`.

### Command changes

`EXECUTE` runs vanilla commands, and some of those changed between versions. For example, gamerules are now in snake case:

| Before | Now |
|---|---|
| `/gamerule keepInventory true` | `/gamerule keep_inventory true` |

`EXECUTE` commands are only checked when they run, so test each one with `/ts simulate`. See the [command reference](https://minecraft.wiki/w/Commands).

### Other behaviour changes

- `DROP` amounts above the stack size are dropped as several full stacks.
- Config errors are shown in chat when you join a world. A dedicated server refuses to start until they're fixed.

## Still the same

The [original user manual](https://igoodie.gitbook.io/twitchspawn/) still applies, apart from installation and the changes above. This wiki covers the same ground for the Fabric version.
