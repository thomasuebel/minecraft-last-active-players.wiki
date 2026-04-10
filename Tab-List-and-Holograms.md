## TAB list prefix

**Requires:** [TAB plugin](https://www.spigotmc.org/resources/tab-list-and-name-tags.57806/) 1.4+, PlaceholderAPI

The award prefix does not appear in the Tab list automatically. To show the prefix in the Tab list and above players' heads, use the TAB plugin.

Open `plugins/TAB/config.yml` and add `%lastactiveplayers_prefix%` to the tab name format:

```yaml
tablist-name-formatting:
  enabled: true
  default-value: "%lastactiveplayers_prefix%&f%player%"
```

Run `/tab reload`. The prefix resolves to an empty string for non-award-holders, so only the MVP and streak leader see the prefix in the Tab list.

**Nameplates** (above-head display) can also use the placeholder if you enable TAB's nametag feature:

```yaml
nametag:
  enabled: true
  prefix: "%lastactiveplayers_prefix%"
```

## Holograms

**Requires:** [DecentHolograms](https://modrinth.com/plugin/decentholograms) or [FancyHolograms](https://modrinth.com/plugin/fancyholograms), PlaceholderAPI

Any hologram plugin that supports PlaceholderAPI can display the current award holder's prefix on a hologram line. For example, with DecentHolograms:

```
/dh create awards
/dh line add awards "%lastactiveplayers_prefix%Current MVP"
```

Use `%lastactiveplayers_award%` to conditionally show hologram lines (e.g. only when a player is the MVP).
