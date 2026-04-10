Edit `plugins/LastActivePlayers/config.yml`. The file is created with defaults on first start. Apply changes without restarting by running `/lastactive reload` (requires `lastactiveplayers.admin`).

## Display

| Key | Default | Description |
|-----|---------|-------------|
| `display.list-size` | `3` | Number of offline players listed on join and via `/lastactive` |
| `display.date-format` | `yyyy-MM-dd` | Fallback date format for `{date}` when the date is more than 6 days ago; any [Java DateTimeFormatter](https://docs.oracle.com/en/java/docs/api/java.base/java/time/format/DateTimeFormatter.html) pattern |
| `display.join-delay-seconds` | `10` | Stagger delay in seconds. Milestone broadcasts fire at 1x this value, MVP/streak at 2x, and the last-active list at 3x. Set to `0` for next-tick delivery. |

## Messages

| Key | Available tokens | Description |
|-----|-----------------|-------------|
| `messages.join-entry` | `{n}`, `{player}`, `{date}`, `{duration}` | One line per player in the last-active list; `{duration}` is the player's playtime in the rolling 30-day window (zero if they have not played in the last 30 days); `{date}` uses relative labels for the last 6 days (see below) |
| `messages.date-today` | -- | `{date}` label when the player left today. Default: `today` |
| `messages.date-yesterday` | -- | `{date}` label when the player left yesterday. Default: `yesterday` |
| `messages.date-days-ago` | `{days}` | `{date}` label for 2-6 days ago. Default: `{days} days ago` |
| `messages.mvp` | `{player}` | Broadcast when a single MVP is elected on join |
| `messages.mvp-tie` | `{players}` | Broadcast when two or more players are tied for MVP |
| `messages.streak` | `{player}`, `{streak}` | Broadcast when a single streak leader is elected on join |
| `messages.streak-tie` | `{players}`, `{streak}` | Broadcast when two or more players are tied for streak leader |
| `messages.rank-hint` | `{rank}`, `{next_rank}`, `{minutes}` | Private hint sent only to the joining player based on their 30-day playtime rank; online players are excluded from the ranking |
| `messages.streak-milestone` | `{player}`, `{streak}` | Broadcast to all players when a streak milestone (3/7/14/30/60 days) is newly reached |
| `messages.streak-milestone-title` | `{player}`, `{streak}` | Full-screen title shown to the achieving player at a new milestone. Set to `""` to disable. |
| `messages.streak-milestone-subtitle` | `{player}`, `{streak}` | Subtitle shown below the milestone title. Set to `""` to disable. |
| `messages.streak-shield-used` | `{streak}`, `{shields_remaining}` | Private message sent when a shield is consumed to bridge a missed day |
| `messages.streak-shield-earned` | `{shields}` | Private message sent when a shield is awarded at a milestone. Set to `""` to disable. |

## Prefixes

The prefix values are exposed via PlaceholderAPI (`%lastactiveplayers_prefix%`). The plugin does **not** modify the player's display name directly -- integrating the prefix into chat, tab list, or nameplates is left to a chat formatting plugin of your choice (see [[Chat Prefix Setup]]).

| Key | Default | Description |
|-----|---------|-------------|
| `prefix.mvp` | `"[Crown] "` | Prefix returned by `%lastactiveplayers_prefix%` for the MVP |
| `prefix.streak` | `"[Fire] "` | Prefix returned by `%lastactiveplayers_prefix%` for the streak leader |

## Streak shields

| Key | Default | Description |
|-----|---------|-------------|
| `streak.max-shields` | `3` | Maximum shields a player can hold. Players earn one shield per newly reached milestone (3, 7, 14, 30, 60 days), up to this cap. A shield bridges one missed calendar day without breaking the streak. |

## Session and data

| Key | Default | Description |
|-----|---------|-------------|
| `session.heartbeat-interval-minutes` | `10` | How often active session time is flushed to the database during a session |
| `data.purge-inactive-days` | `60` | Players with no session activity in this many days are removed from the database on startup |
