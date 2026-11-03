# Installation

## Requirements

| | Version |
|---|---|
| Minecraft | 26.3 |
| [Fabric Loader](https://fabricmc.net/use/) | 0.19.5 or newer |
| [Fabric API](https://modrinth.com/mod/fabric-api) | Any 26.3 build |
| Java | 25 or newer |

TwitchSpawn Reloaded runs on **Fabric only**. If you need Forge, use the original [TwitchSpawn](https://github.com/iGoodie/TwitchSpawn) releases for older Minecraft versions.

## Singleplayer

1. Install [Fabric Loader](https://fabricmc.net/use/) for Minecraft 26.3.
2. Put the Fabric API jar and `twitchspawn_26.3-<version>.jar` (from [Releases](https://github.com/Hier0g1yphiK/TwitchSpawnReloaded/releases)) into your `mods` folder.
3. Launch the game once and open a world. TwitchSpawn creates its config files in `config/TwitchSpawn/`.
4. Close the game, then fill in `config/TwitchSpawn/credentials.toml`. See [[Configuration]].
5. Start the game, open your world and run `/twitchspawn start`.

## Dedicated server

Install the mod on **both** the server and each streamer's client:

| Side | Needed for |
|---|---|
| Server | Connecting to the streaming platforms, reading the rules and running every action |
| Streamer's client | The connection status indicator, the chat cooldown overlay, and `OS_RUN REMOTE` actions |

Viewers who are not streaming don't need the mod.

On a dedicated server, the configs live in the server's `config/TwitchSpawn/` folder. If a config has an error, the server refuses to start and logs the problem, so check the log after editing.

## Starting automatically

By default you run `/twitchspawn start` after joining. To connect as soon as the world or server starts, set `autoStart = "enabled"` in `preferences.toml`.

## Next steps

- [[Configuration]]: tokens, streamers and preferences
- [[TSL Basics]]: writing your first rule
