# Configuration

All config files are in `config/TwitchSpawn/`. TwitchSpawn creates any missing file with default values the first time it loads.

| File | What it holds |
|---|---|
| `credentials.toml` | Streamers, their platform tokens, and moderators |
| `preferences.toml` | Notification style, sound, delay, auto-start, chat cooldowns |
| `rules.default.tsl` | The rules used by any streamer who has no rules file of their own |
| `rules.<minecraftNick>.tsl` | Rules for one streamer, e.g. `rules.iGoodie.tsl` |
| `messages.title.json` | The title shown for each event |
| `messages.subtitle.json` | The subtitle shown for each action |

After editing, run `/twitchspawn reloadcfg` (TwitchSpawn must be stopped first), or `/twitchspawn quickrefresh` to stop, reload and start again in one go. Errors are shown in chat and in the log.

## credentials.toml

```toml
moderatorsMinecraft = [ "Redowar" ]
moderatorsTwitch = [ "Redowar" ]

[[streamers]]
	minecraftNick = "iGoodie"
	twitchNick = "iGoodiex"
	platform = "Streamlabs"
	token = "YOUR_SOCKET_TOKEN_HERE"
	tokenChat = "oauth:YOUR_CHAT_TOKEN_HERE"
```

Add one `[[streamers]]` block per streamer. Several streamers can play on the same server, each with their own platform, token and rules.

| Key | Meaning |
|---|---|
| `minecraftNick` | The streamer's Minecraft username. Actions target this player, and it picks the `rules.<minecraftNick>.tsl` file. |
| `twitchNick` | The streamer's Twitch channel name, used for Twitch chat |
| `platform` | `Streamlabs` or `StreamElements` (not case-sensitive) |
| `token` | The platform's socket token (see below) |
| `tokenChat` | An OAuth token for Twitch chat, starting with `oauth:`. Only needed for the `Twitch Chat Message` event. |
| `moderatorsMinecraft` | Minecraft players allowed to start, stop, reload and simulate, besides the streamers themselves |
| `moderatorsTwitch` | Twitch moderators. Read from the file but not used for anything yet. |

If a streamer entry is missing a key, TwitchSpawn fills it in with a placeholder and saves the file. An unknown `platform` stops the configs from loading.

### Getting a socket token

- **Streamlabs:** Dashboard → Settings → API Settings → API Tokens → *Your Socket API Token*.
- **StreamElements:** Dashboard → your profile → Account → Channels → *Show secrets* → JWT Token.

Keep these tokens private. Anyone who has one can read your alerts.

## preferences.toml

| Key | Default | Values |
|---|---|---|
| `indicatorDisplay` | `"enabled"` | `"enabled"`, `"circle_only"` (no logo) or `"disabled"`. The connection status indicator on the streamer's screen. |
| `messageDisplay` | `"titles"` | `"titles"` (middle of the screen), `"chat"` or `"disabled"` |
| `notificationVolume` | `1.0` | `0.0` to `1.0` |
| `notificationPitch` | `1.0` | `0.0` to `1.0`, or `-1.0` for a random pitch each time |
| `notificationDelay` | `5000` | Milliseconds between handled events. Titles stay on screen for this long. |
| `autoStart` | `"disabled"` | `"enabled"` connects when the world or server starts |
| `chatGlobalCooldown` | `60000` | Milliseconds before any viewer can trigger a `Twitch Chat Message` rule again |
| `chatIndividualCooldown` | `120000` | Milliseconds before the same viewer can trigger one again |
| `chatWarnings` | `"enabled"` | Whether to tell viewers in Twitch chat that a cooldown is active |

Invalid values are reset to the default and logged.

## Rules files

TwitchSpawn reads `rules.default.tsl` and every file named `rules.<name>.tsl` in the config folder. When an event arrives for a streamer, it uses `rules.<minecraftNick>.tsl` if there is one, and `rules.default.tsl` otherwise.

TwitchSpawn never overwrites an existing rules file, so rules from older versions need updating by hand. See [[Changes from Forge]].

The rule language is described in [[TSL Basics]], [[TSL Actions]] and [[TSL Events and Predicates]].

## Message files

`messages.title.json` maps each event name (in lower case) to a [JSON text component](https://minecraft.wiki/w/Text_component_format) array:

```json
{
  "donation": [
    { "text": "${actor}", "color": "aqua" },
    { "text": " donated you ${amount_f}${currency}", "color": "white" }
  ],
  "twitch follow": [
    { "text": "${actor}", "color": "aqua" },
    { "text": " followed you!", "color": "white" }
  ]
}
```

`messages.subtitle.json` does the same per action, keyed by the action name (`DROP`, `SUMMON`, `EXECUTE`, ...). A rule can replace the subtitle with `DISPLAYING`; see [[TSL Basics]].

The `${...}` placeholders are listed in [Placeholders](TSL-Events-and-Predicates#placeholders).
