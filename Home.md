# TwitchSpawn Reloaded

TwitchSpawn Reloaded is a Minecraft mod for streamers. It listens to your stream's events, such as donations, follows, subs, raids, bits and chat messages, and runs your own rules in-game: drop items, summon mobs, run commands, shuffle the inventory, and more.

It's a port of iGoodie's [TwitchSpawn](https://github.com/iGoodie/TwitchSpawn) to **Fabric** for **Minecraft 26.3**.

```coffeescript
# Drop a diamond for every follow
DROP diamond 1
 ON Twitch Follow

# Summon a zombie for each dollar of a donation, up to 20
FOR ${amount_i} TIMES SUMMON zombie
 ON Donation
 WITH amount IN RANGE [1,20]
```

## Getting started

1. [[Installation]]: install Fabric, Fabric API and the mod.
2. [[Configuration]]: add your Streamlabs or StreamElements token to `credentials.toml`.
3. [[TSL Basics]]: write your first rules.
4. Run `/twitchspawn start` in-game.

## Reference

- [[TSL Actions]]: everything a rule can do
- [[TSL Events and Predicates]]: events, conditions and `${...}` placeholders
- [[Commands]]: `/twitchspawn` commands, including simulating events
- [[Changes from Forge]]: what's different from the original mod, and how to update old rules
- [[Development]]: building, tests and releases

## Supported platforms

- [Streamlabs](https://streamlabs.com)
- [StreamElements](https://streamelements.com)
- Twitch chat, directly

## Help

- [Open an issue](https://github.com/Hier0g1yphiK/TwitchSpawnReloaded/issues) on this repository
- The [original TwitchSpawn manual](https://igoodie.gitbook.io/twitchspawn/) also applies to most of the language
