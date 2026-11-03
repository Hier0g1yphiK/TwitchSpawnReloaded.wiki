# Commands

Every command can be written as `/twitchspawn` or the short form `/ts`.

| Command | What it does | Who can run it |
|---|---|---|
| `/ts status` | Shows whether TwitchSpawn is connected | Anyone |
| `/ts start` | Connects to the streaming platforms for every streamer who is online | Streamers and moderators |
| `/ts stop` | Disconnects | Streamers and moderators |
| `/ts reloadcfg` | Reloads every config file and shows any errors. TwitchSpawn must be stopped. | Operators, streamers and moderators |
| `/ts quickrefresh` | Stops, reloads the configs and starts again | Streamers and moderators |
| `/ts rules` | Lists the streamers that have a rules file | Anyone |
| `/ts rules <name>` | Shows the loaded rules for a streamer, or `default` | Anyone |
| `/ts simulate <event json> [streamer]` | Fakes an event (see below) | Streamers and moderators |
| `/ts test <streamer>` | Runs every rule of that streamer once, on yourself | Anyone |
| `/ts execute <action>` | Runs a single TSL action on yourself, with made-up event values | Anyone |

"Streamers" are the `minecraftNick`s in `credentials.toml`, and "moderators" are its `moderatorsMinecraft` list. The server console and command blocks can run everything.

Streamers who join while TwitchSpawn is running are connected automatically.

## simulate

```
/ts simulate {event:"Donation", amount:25, currency:"USD", actor:"SomeViewer", message:"Hi!"}
/ts simulate {event:"Twitch Follow", random:true} iGoodie
```

Sends a fake event through the streamer's rules, exactly as if it came from the platform. The streamer defaults to you.

| Key | Meaning |
|---|---|
| `event` | **Required.** The event name, as in [[TSL Events and Predicates]] |
| `random` | `true` fills in random values and ignores the other keys |
| `actor`, `message`, `currency`, `title` | Text values |
| `amount`, `months`, `tier`, `viewers`, `raiders` | Numbers |
| `gifted` | `true` or `false` |

## test

`/ts test <streamer>` goes through every rule of that streamer's ruleset, shows which action is being tested, and runs it on you with random event values. It's a quick way to see that every rule works in-game.

## execute

```
/ts execute DROP diamond 5
/ts execute EITHER SUMMON zombie OR SUMMON skeleton
```

Runs one action, with any arguments, without an `ON` part. Syntax errors are shown in chat.
