## Storage

Player and session data is stored in a SQLite database at `plugins/LastActivePlayers/lastactiveplayers.db`. Include this file in your regular backup routine. The `config.yml` in the same folder should also be backed up.

On startup the plugin automatically:
- Closes any sessions that were left open by a crash (using the last heartbeat timestamp).
- Purges player records that have been inactive for longer than `data.purge-inactive-days`.

## Upgrading

Drop the new JAR into `plugins/` replacing the old one and restart. Schema migrations run automatically on startup -- no manual database changes are needed. The [CHANGELOG](https://github.com/thomasuebel/minecraft-last-active-players/blob/master/CHANGELOG.md) documents any breaking changes between versions.

## Troubleshooting

**The plugin disables itself on startup**

Check the server log for a line containing `SEVERE` and `[LastActivePlayers]`. In Paper the format is `[HH:MM:SS SEVERE]: [LastActivePlayers] ...`. Common causes:

- `display.date-format` contains an invalid Java DateTimeFormatter pattern -- fix the value in `config.yml` and restart.
- The database file is locked by another process or the `plugins/LastActivePlayers/` folder is not writable -- check file permissions.

**MVP or streak leader is not being announced**

- Confirm at least one player has session data: run `/lastactive` and check whether the list is populated.
- Confirm the server has been running long enough for at least one player to have session data.

**Award prefix is not showing in chat**

LastActivePlayers does not modify the player's display name. The prefix is available via the PlaceholderAPI placeholder `%lastactiveplayers_prefix%`. To show it in chat, configure your chat formatting plugin to include this placeholder. See [[Chat Prefix Setup]] for LPC-Plus, EternalChatFormatter, TAB, and hologram setups.
