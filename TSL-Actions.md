# TSL Actions

An action is the first part of a rule: what happens to the streamer when the rule runs. Every action except `REFLECT`, `EITHER`, `BOTH` and `FOR` can take a `DISPLAYING` message (see [Custom messages](TSL-Basics#custom-messages-displaying)).

| Action | What it does |
|---|---|
| [`DROP`](#drop) | Gives the streamer an item |
| [`SUMMON`](#summon) | Spawns an entity |
| [`THROW`](#throw) | Makes the streamer drop items from their inventory |
| [`CLEAR`](#clear) | Deletes items from the streamer's inventory |
| [`CHANGE`](#change) | Replaces items in the inventory with another item |
| [`SHUFFLE`](#shuffle) | Shuffles inventory slots |
| [`EXECUTE`](#execute) | Runs Minecraft commands as the streamer |
| [`NOTHING`](#nothing) | Shows the notification only |
| [`WAIT`](#wait) | Pauses before the next action |
| [`EITHER`](#either) | Picks one of several actions at random |
| [`BOTH`](#both) | Runs several actions |
| [`FOR`](#for) | Repeats an action |
| [`REFLECT`](#reflect) | Runs an action on other players |
| [`OS_RUN`](#os_run) | Runs a program on the server or the streamer's computer |

## DROP

```
DROP <item> [amount]
```

Drops the item at the streamer's position. The amount defaults to 1, and amounts above the stack size are dropped as several full stacks. Items use `/give` syntax; see [Items](TSL-Basics#items).

```coffeescript
DROP diamond 3 ON Twitch Follow

DROP %stick[custom_name="Stick of Truth!"]% 1
 ON Donation
```

The subtitle can use `${itemName}` and `${itemCount}`.

## SUMMON

```
SUMMON <entity> [<x> <y> <z> [<nbt>]]
```

Spawns the entity at the streamer, or at the given coordinates. Coordinates can be absolute or relative to the streamer, like `~ ~10 ~` for 10 blocks above. Write `~10`, not `~+10`: the summon command doesn't accept the `+`. The optional NBT is an SNBT compound:

```coffeescript
SUMMON zombie ~ ~ ~+3 %{CustomName:"Bob",IsBaby:1b}%
 ON Twitch Raid
```

## THROW

```
THROW <selector>
THROW <slot selector> FROM <inventory>
```

Makes the streamer drop items as if they had thrown them.

| Selector | Meaning |
|---|---|
| `helmet`, `chestplate`, `leggings`, `boots` | That armor slot |
| `main-hand`, `off-hand` | The held item, or the off-hand item |
| `hotbar` | All 9 hotbar slots |
| `everything` | The whole inventory |
| `randomly` | One random non-empty slot |
| `slot <n> FROM <inventory>` | Slot `n` of `inventory` (0–35), `armors` (0–3, boots to helmet) or `hotbar` (0–8) |
| `everything FROM <inventory>` | Every slot of that inventory |
| `randomly FROM <inventory>` | One random non-empty slot of that inventory |

```coffeescript
THROW main-hand ON Twitch Follow

THROW randomly FROM hotbar
 ON Donation
```

## CLEAR

```
CLEAR <selector>
CLEAR <slot selector> FROM <inventory>
```

Same selectors as `THROW`, but the items are deleted instead of dropped.

## CHANGE

```
CHANGE <selector> INTO <item> [amount]
```

Replaces the selected slots with the given item. Same selectors as `THROW`.

```coffeescript
CHANGE helmet INTO carved_pumpkin ON Twitch Follow

CHANGE slot 21 FROM inventory INTO %stick[custom_name="Stick of Truth!"]%
 ON Donation
```

## SHUFFLE

```
SHUFFLE inventory | armors | hotbar
SHUFFLE slot <first> <last>
```

Shuffles the items of the given inventory, or of main inventory slots `first` to `last`.

## EXECUTE

```
EXECUTE <command> [<command> ...]
```

Runs one or more Minecraft commands as the streamer, with full permissions. Wrap each command in `%...%`. Commands can use `${...}` placeholders.

```coffeescript
EXECUTE %/effect give @s speed 30 2% %/say Thanks ${actor}!%
 ON Donation
 WITH amount >= 5
```

Commands are checked only when they run, not when the rules load, so test them with `/twitchspawn simulate`. Command syntax changes between Minecraft versions; see the [command reference](https://minecraft.wiki/w/Commands).

## NOTHING

```
NOTHING
```

Does nothing except play the sound and show the message. Useful for thank-you messages:

```coffeescript
NOTHING
 DISPLAYING %[{text:"Thanks for the follow, ${actor}!"}]%
 ON Twitch Follow
```

## WAIT

```
WAIT <number> milliseconds | seconds | minutes
```

Pauses the streamer's event queue. Mostly useful inside `BOTH`.

## EITHER

```
EITHER <action> OR <action> [OR <action> ...] [ALL DISPLAYING <message>]
EITHER CHANCE <percent> PERCENT <action> OR CHANCE <percent> PERCENT <action> ...
```

Picks one action at random each time the rule runs. Without `CHANCE`, every action is equally likely. With `CHANCE`, every action needs a percentage, they must add up to exactly 100, and they can have up to 2 decimals.

```coffeescript
EITHER
 CHANCE 90 PERCENT DROP stick 1
 OR
 CHANCE 9.5 PERCENT DROP diamond 1
 OR
 CHANCE 0.5 PERCENT DROP netherite_ingot 1
 ON Twitch Follow
```

`ALL DISPLAYING` gives every action the same message. `ALL` must be written in capitals. An `EITHER` can't contain another `EITHER`.

## BOTH

```
BOTH <action> AND <action> [AND <action> ...] [ALL DISPLAYING <message>]
BOTH INSTANTLY <action> AND <action> [AND ...] [DISPLAYING <message>]
```

Runs all the actions in order.

- Without `INSTANTLY`, each action gets its own notification and they are `notificationDelay` apart. `ALL DISPLAYING` gives each one the same message.
- With `INSTANTLY`, all actions happen at once under a single notification.

```coffeescript
BOTH INSTANTLY
 THROW leggings AND THROW boots
 DISPLAYING %["You forgot to wear your pants!"]%
 ON Twitch Subscription
 WITH months >= 2
```

A `BOTH` can't contain another `BOTH`.

## FOR

```
FOR <count> TIMES <action>
```

Repeats the action. The count can be a placeholder, such as `${amount_i}`. The subtitle can use `${loopCount}`.

```coffeescript
FOR ${amount_i} TIMES SUMMON chicken
 ON Donation
 WITH amount IN RANGE [1,20]
```

## REFLECT

```
REFLECT [ONLY] <targets> <action>
```

Runs the action on other players on the server, as well as the streamer. With `ONLY`, the streamer is left out.

| Targets | Meaning |
|---|---|
| `*` | Every online player |
| a number, like `3` | That many random online players |
| `%Name1, Name2%` | The named players (comma-separated) |

A reflection is never sent back to the streamer who received the event. If a target is also a streamer, the action waits in their queue.

```coffeescript
REFLECT ONLY 1 SUMMON creeper
 ON Twitch Raid
```

## OS_RUN

```
OS_RUN LOCAL | REMOTE CMD | POWERSHELL | BASH <script>
```

Runs a program outside Minecraft. `LOCAL` runs it on the server machine. `REMOTE` sends it to the streamer's client, which needs the mod installed. `CMD` and `POWERSHELL` run through that Windows shell. `BASH` runs the program directly, without a shell. These words must be in capitals.

```coffeescript
OS_RUN REMOTE POWERSHELL %Start-Process "https://example.com"%
 ON Twitch Follow
```

> **Warning:** OS_RUN can run anything on your computer. Never use placeholders such as `${message}` in an OS_RUN script, since viewers control that text.
