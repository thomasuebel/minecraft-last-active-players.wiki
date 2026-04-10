A Paper plugin for Minecraft 1.21.x that tracks player sessions and celebrates the most engaged members of your community.

## Features

- On join, lists the last N offline players with their last visit date and rolling 30-day playtime.
- Shows each joining player their playtime rank and minutes to the next rank.
- Broadcasts the **MVP** (most playtime in the last 30 days) and **Streak Leader** (longest consecutive daily login streak).
- Grants permission nodes to the MVP and streak leaders at milestone thresholds (3, 7, 14, 30, 60 days) so operators can hook into any rewards plugin.
- Exposes a configurable prefix for the MVP and streak leader via PlaceholderAPI.
- **Streak shields** -- a shield bridges one missed calendar day, keeping the streak alive.
- **Streak milestone broadcasts** -- server-wide message and full-screen title on new milestones.
- `/lastactive` command with subcommands for all players and ops.
- bStats integration (plugin ID 30553).

## Requirements

- Paper 1.21.x
- Java 21

## Installation

1. Download the latest release JAR from the [releases page](https://github.com/thomasuebel/minecraft-last-active-players/releases).
2. Drop it into your server's `plugins/` folder.
3. Restart the server. A `config.yml` and `lastactiveplayers.db` are created automatically in `plugins/LastActivePlayers/`.

## Documentation

| Page | Description |
|------|-------------|
| [[Configuration]] | All config keys: display, messages, prefixes, shields, session, data |
| [[Commands and Permissions]] | `/lastactive` subcommands and permission nodes |
| [[PlaceholderAPI]] | Available placeholders, use cases, behaviour without PAPI |
| [[Chat Prefix Setup]] | LPC-Plus, EternalChatFormatter, and spacing tips |
| [[Tab List and Holograms]] | TAB plugin and hologram integration |
| [[Rewards Integration]] | EssentialsX kits, DeluxeMenus awards menu, economy rewards |
| [[Data and Backups]] | SQLite storage, upgrading, and troubleshooting |

## Anonymous statistics

This plugin uses [bStats](https://bstats.org/plugin/bukkit/LastActivePlayers/30553) to collect anonymous usage statistics (server version, plugin version, player count ranges). No personal data is collected. To opt out, set `enabled: false` in `plugins/bStats/config.yml`.

## License

[MIT](https://github.com/thomasuebel/minecraft-last-active-players/blob/master/LICENSE)
