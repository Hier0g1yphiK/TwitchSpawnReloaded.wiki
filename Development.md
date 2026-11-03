# Development

## Building

TwitchSpawn Reloaded builds with [Fabric Loom](https://github.com/FabricMC/fabric-loom) and Gradle 9.7.1. It needs JDK 25; Gradle downloads it automatically if it isn't installed.

```sh
./gradlew build        # Builds build/libs/twitchspawn_26.3-<version>.jar and runs the tests
./gradlew test         # Runs the unit tests only
./gradlew runClient    # Starts a development client with the mod
./gradlew runServer    # Starts a development dedicated server with the mod
```

The release jar bundles Night Config and the Socket.IO client, since Fabric doesn't provide them.

## Tests

Tests are in `src/test/java` and run on JUnit 5 through `fabric-loader-junit`, so they can use real Minecraft 26.3 classes and registries. They cover the TSL tokenizer and parser, every action keyword, packets, translations, mod metadata, configs, and utilities such as the event queue.

## Releases

Every push and pull request is built and tested by the [Build workflow](https://github.com/Hier0g1yphiK/TwitchSpawnReloaded/blob/main/.github/workflows/build.yml).

To publish a release:

1. Set `mod_version` in `gradle.properties`.
2. Push a matching tag (`v2.0.0` or `2.0.0`), or create a GitHub release with that tag.

The [Release workflow](https://github.com/Hier0g1yphiK/TwitchSpawnReloaded/blob/main/.github/workflows/release.yml) builds the mod and attaches the jar to the release. If the tag doesn't match `mod_version`, it fails without attaching anything.

## Code layout

| Package | Contents |
|---|---|
| `configuration` | Loading and correcting the config files |
| `tracer` | Connections to Streamlabs, StreamElements and Twitch chat |
| `tslanguage` | The TSL tokenizer, parser, events, predicates and actions |
| `eventqueue` | The per-streamer queue that runs events one at a time |
| `command` | The `/twitchspawn` command |
| `network` | Packets between server and client |
| `client` | Status indicator, cooldown overlay and `OS_RUN REMOTE` |

## Translations

Language files are in `src/main/resources/assets/twitchspawn/lang/`. To add or fix a translation, edit the file for your language (or copy `en_us.json`) and open a pull request. Every file must have the same keys as `en_us.json`; the tests check this.
