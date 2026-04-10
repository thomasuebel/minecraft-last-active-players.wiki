LastActivePlayers registers a [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) expansion automatically when PlaceholderAPI is present on the server. No configuration is required on the LastActivePlayers side.

## Requirements

- [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) installed and running on the same server
- LastActivePlayers 1.0.7+

## Available placeholders

| Placeholder | Returns | Example value |
|-------------|---------|---------------|
| `%lastactiveplayers_prefix%` | The configured award prefix for the player, or empty string | `[Crown] ` |
| `%lastactiveplayers_award%` | `mvp`, `streak`, or empty string | `mvp` |

Both placeholders reflect the **live in-memory award state** at the time of the request. Award state is updated on every player join, on player quit, and after each heartbeat flush (every N minutes, configurable). The values are always current; no caching layer is involved.

For players who hold no active award both placeholders return an empty string, so they are safe to embed directly in chat formats and menu lore without any conditional logic.

## Prefix values

`%lastactiveplayers_prefix%` returns exactly the string configured in `config.yml`:

- `prefix.mvp` (default `[Crown] `) for the current MVP
- `prefix.streak` (default `[Fire] `) for the current streak leader
- `""` for everyone else

If you customise the prefixes with colour codes (e.g. `&6[Crown]&r `) the placeholder returns those codes verbatim. Add a reset code (`&r`) after the placeholder in your chat format if you want to prevent colour bleed into the player name that follows.

## Without PlaceholderAPI

If PlaceholderAPI is not installed the plugin starts normally and all core features work as usual. The placeholders are simply not registered, and no warning is logged. You can install PlaceholderAPI at any time and restart (or run `/lastactive reload`) to activate them.
