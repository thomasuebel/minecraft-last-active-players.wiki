Paper 1.21's vanilla chat renderer uses `player.name()` (the profile username), not `player.displayName()`. A chat formatter plugin is needed to show the award prefix in chat messages.

LastActivePlayers provides the prefix via the PlaceholderAPI placeholder `%lastactiveplayers_prefix%`. Any chat formatter that supports PAPI can embed the prefix directly in the chat format. The plugin does not set `player.displayName()` to avoid leaking the prefix into join/leave messages and interfering with other plugins.

## LPC-Plus

**Requires:** [LPC-Plus](https://hangar.papermc.io/EmmaTheSigma/LPC-Plus), [LuckPerms](https://luckperms.net/), PlaceholderAPI

Open `plugins/LPCPlus/config.yml`:

```yaml
chat-format: "<%lastactiveplayers_prefix%{name}&r> {message}"
group-formats:
  default: "<%lastactiveplayers_prefix%{name}&r> {message}"
```

Using displayName (if another plugin sets the display name):

```yaml
chat-format: "<{displayname}&r> {message}"
group-formats:
  default: "<{displayname}&r> {message}"
```

## EternalChatFormatter

**Requires:** [EternalChatFormatter](https://hangar.papermc.io/EternalCodeTeam/EternalChatFormatter), PlaceholderAPI

Open `plugins/ChatFormatter/config.yml`:

```yaml
defaultFormat: "<{mvpPrefix}{name}&r> {message}"
format:
  default: "<{mvpPrefix}{name}&r> {message}"
placeholders:
  "{mvpPrefix}": "%lastactiveplayers_prefix%"
  "{name}": "<name>"
  "{message}": "<message>"
```

Using displayName (if another plugin sets the display name):

```yaml
defaultFormat: "<{displayname}&r> {message}"
format:
  default: "<{displayname}&r> {message}"
placeholders:
  "{displayname}": "<displayname>"
  "{message}": "<message>"
```

## Spacing tip

The default prefix values (`[Crown] `, `[Fire] `) already include a trailing space. Do not add another space between the placeholder and the player name, or award holders will see a double space.

```yaml
# BAD -- double space before player name for award holders
chat-format: "<%lastactiveplayers_prefix% {name}&r> {message}"

# GOOD -- placeholder sits directly against {name}
chat-format: "<%lastactiveplayers_prefix%{name}&r> {message}"
```

The same applies to EternalChatFormatter's placeholder mapping:

```yaml
# BAD
"{mvpPrefix}": "%lastactiveplayers_prefix% "

# GOOD
"{mvpPrefix}": "%lastactiveplayers_prefix%"
```

## Why not built into LastActivePlayers?

Registering a custom `ChatRenderer` inside the plugin would conflict with any chat formatting plugin the server operator already uses. `AsyncChatEvent` carries a single renderer slot -- the last plugin to call `event.renderer()` wins, so a built-in renderer would either override the operator's chat format or be overridden and do nothing. Similarly, setting `player.displayName()` leaks the prefix into join/leave messages. The correct integration pattern is to provide the prefix data via PlaceholderAPI and let the chat formatter render it.
