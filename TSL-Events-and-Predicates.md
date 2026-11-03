# TSL Events and Predicates

## Events

The name after `ON` picks the event. Names aren't case-sensitive.

| Event | Notes |
|---|---|
| `Donation` | Streamlabs donations and tips |
| `Loyalty Point Redemption` | Streamlabs and StreamElements loyalty store |
| `Twitch Follow` | |
| `Twitch Subscription` | New subs and resubs |
| `Twitch Subscription Gift` | `amount` is the number of gifted subs |
| `Twitch Raid` | `raiders` is the raid size |
| `Twitch Bits` | `amount` is the number of bits |
| `Twitch Chat Message` | Read from Twitch chat directly; needs `tokenChat` |
| `Youtube Subscription` | |
| `Youtube Sponsor` | YouTube memberships |
| `Youtube Superchat` | |
| `JustGiving Donation` | Streamlabs integration |
| `Tiltify Donation` | Streamlabs integration |
| `ExtraLife Donation` | Streamlabs integration |
| `DonorDrive Donation` | Streamlabs integration |
| `Patreon Pledge` | Streamlabs integration |
| `TreatStream Treat` | Streamlabs integration |

Which properties are filled in depends on the event and the platform. Number properties the event doesn't have are `0`.

These events are still in the language so old rules keep loading, but their services no longer send them:

| Event | Why |
|---|---|
| `Twitch Host` | Twitch removed hosting in 2022 |
| `Twitch Channel Point Reward` | Came from Twitch PubSub, which Twitch has shut down |
| `Mixer Follow`, `Mixer Subscription`, `Mixer Host` | Mixer shut down in 2020 |

Which events arrive depends on your platform and its alert settings. Use `/twitchspawn simulate` to try a rule without waiting for a real event (see [[Commands]]).

### Twitch Chat Message

Chat rules need `tokenChat` in `credentials.toml`. They are rate-limited by `chatGlobalCooldown` and `chatIndividualCooldown` in `preferences.toml`, so viewers can't flood the queue. For example, a chat command:

```coffeescript
SUMMON chicken
 ON Twitch Chat Message
 WITH message PREFIX !chicken
```

## Predicates (WITH)

```
WITH <property> <comparator> <value>
```

The value is a single word, so wrap it in `%...%` if it contains spaces.

### Properties

| Property | Aliases | Type | Meaning |
|---|---|---|---|
| `actor` | | text | Name of the viewer who triggered the event |
| `message` | | text | The message attached to the event, or the chat message |
| `amount` | `donation_amount` | number | Donation amount, bits, or number of gifted subs |
| `currency` | `donation_currency` | text | Donation currency, like `USD` |
| `months` | `subscription_months` | number | Subscription months |
| `tier` | `subscription_tier` | number | Subscription tier: `0` for Prime, otherwise `1`, `2` or `3` |
| `gifted` | | true/false | Whether the subscription was a gift |
| `viewers` | `viewer_count` | number | Viewer count (hosts) |
| `raiders` | `raider_count` | number | Number of raiders |
| `title` | `reward_title` | text | Reward title (redemptions, treats) |
| `badges` | `chat_badges` | list | Chat badges of the sender, like `moderator`, `subscriber`, `vip` |

### Comparators

| Comparator | Works on | Example | Notes |
|---|---|---|---|
| `=` | number, text | `WITH tier = 3` | Text must match exactly, including case |
| `>`, `>=`, `<`, `<=` | number | `WITH amount >= 10` | |
| `IN RANGE` | number | `WITH amount IN RANGE [5,10]` | Both ends included. **No spaces** inside the brackets, or wrap it: `%[5, 10]%` |
| `IS` | text, true/false | `WITH gifted IS true` | Not case-sensitive |
| `CONTAINS` | text, list | `WITH message CONTAINS creeper`, `WITH badges CONTAINS moderator` | Case-sensitive on text |
| `PREFIX` | text | `WITH message PREFIX !drop` | Not case-sensitive |
| `POSTFIX` | text | `WITH message POSTFIX please` | Not case-sensitive |

## Placeholders

`${...}` placeholders can be used in `DISPLAYING` messages, the message files, `EXECUTE` commands, item names and `FOR` counts.

| Placeholder | Value |
|---|---|
| `${actor}` | Name of the viewer |
| `${streamer}` | Minecraft name of the streamer |
| `${event}` | Event name |
| `${message}` | The message, escaped for use inside JSON |
| `${message_unescaped}` | The message as it was sent |
| `${title}` | Reward title |
| `${amount}` | Amount as sent, like `12.5` |
| `${amount_i}` | Amount as a whole number, like `12` |
| `${amount_f}` | Amount with 2 decimals, like `12.50` |
| `${currency}` | Currency |
| `${months}` | Subscription months |
| `${tier}` | Subscription tier, or `Prime` |
| `${gifted}` | `true` or `false` |
| `${viewers}` | Viewer count |
| `${raiders}` | Raider count |
| `${date}`, `${date_utc}` | Today, as `dd-MM-yyyy` |
| `${time}`, `${time_utc}` | Now, as `HH:mm:ss` |
| `${unix}` | Unix timestamp in seconds |

Some actions add their own, for their subtitle only:

| Placeholder | Action |
|---|---|
| `${itemName}`, `${itemCount}` | `DROP` |
| `${loopCount}` | `FOR` |
| `${waitTime}` | `WAIT` |

A placeholder with no value for the event (for example `${months}` on a follow) is left in the text as it is.
