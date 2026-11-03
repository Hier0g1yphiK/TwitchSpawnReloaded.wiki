# TSL Basics

Rules are written in **TSL** (TwitchSpawn Language), in the `rules.*.tsl` files described in [[Configuration]]. Each rule says *what to do*, *on which event*, and optionally *under which conditions*:

```
<ACTION> <arguments> [DISPLAYING <message>]
 ON <Event Name>
 [WITH <predicate>]
 [WITH <predicate>] ...
```

For example:

```coffeescript
# Drop 2 sticks for donations between 0 and 20
DROP minecraft:stick 2
 ON Donation
 WITH amount IN RANGE [0,20]
```

## Writing rules

- **A rule can span several lines.** The first line starts at the beginning of the line, and every following line of the same rule **must be indented** (with spaces or tabs). Leave an empty line between rules. Forgetting the indent gives a `Missing indent` error, and indenting the first line of a rule gives `Invalid indent`.
- **Keywords aren't case-sensitive.** `DROP`, `drop` and `Drop` are the same. Event names aren't either.
- **Comments** start with `#` and run to the end of the line. A `#` inside `%...%` or inside quotes is not a comment. Block comments go between `#*` and `*#` and can span several lines.
- **Words are split on spaces.** To pass something that contains spaces as a single word, wrap it in `%...%`:
  ```coffeescript
  EXECUTE %/give @s diamond 1% ON Twitch Follow
  ```
- **Escaping:** write `\%` for a literal percent sign and `\\` for a literal backslash.

## Which rule runs

When an event arrives, TwitchSpawn goes through the rules for that event **from top to bottom** and runs the **first** one whose `WITH` conditions all match. Put specific rules above general ones:

```coffeescript
DROP diamond_block 1
 ON Donation
 WITH amount >= 100

DROP stick 1
 ON Donation
```

Here a donation of 100 or more drops only a diamond block, and anything smaller drops a stick.

Events are handled one at a time, `notificationDelay` milliseconds apart (see [preferences.toml](Configuration#preferencestoml)).

## Conditions (WITH)

Each `WITH` is one condition, and a rule only runs if **all** of them match:

```coffeescript
DROP diamond 5
 ON Twitch Subscription
 WITH months >= 6
 WITH tier = 3
```

The available properties and comparisons are in [[TSL Events and Predicates]].

## Custom messages (DISPLAYING)

By default the title comes from `messages.title.json` and the subtitle from `messages.subtitle.json`. Add `DISPLAYING` after the action to replace the subtitle for one rule. It takes a [JSON text component](https://minecraft.wiki/w/Text_component_format) array wrapped in `%...%`:

```coffeescript
DROP diamond 1
 DISPLAYING %[{text:"${actor}", color:"aqua"}, {text:" sent a diamond!", color:"white"}]%
 ON Twitch Follow
```

`DISPLAYING NOTHING` plays the sound but shows no message.

Messages can use `${...}` placeholders such as `${actor}` and `${amount_f}`. See [Placeholders](TSL-Events-and-Predicates#placeholders).

## Items

Items (in `DROP` and `CHANGE`) use the same syntax as Minecraft's `/give` command, with [item components](https://minecraft.wiki/w/Data_component_format) in square brackets. Wrap the item in `%...%` when it contains spaces:

```coffeescript
DROP %diamond_sword[enchantments={sharpness:5},custom_name="Excalibur"]% 1
 ON Donation
 WITH amount >= 50
```

The old `{...}` NBT syntax from before Minecraft 1.20.5 no longer works. See [[Changes from Forge]].

## Checking your rules

- `/twitchspawn reloadcfg` loads the files and lists every syntax error with the rule it came from.
- `/twitchspawn rules <name>` shows the rules that were loaded.
- `/twitchspawn simulate` fakes an event, and `/twitchspawn test <streamer>` runs every rule once. See [[Commands]].

## Next

- [[TSL Actions]]: everything a rule can do
- [[TSL Events and Predicates]]: events, conditions and placeholders
