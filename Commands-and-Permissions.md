## Commands

| Command | Who | Description |
|---------|-----|-------------|
| `/lastactive` | Everyone | Shows the last-active player list, current MVP, and streak leader |
| `/lastactive help` | Everyone | Shows command usage |
| `/lastactive mvp` | Everyone | Shows the current MVP (or tied MVPs) |
| `/lastactive streak` | Everyone | Shows the current streak leader(s) |
| `/lastactive reload` | Ops (`lastactiveplayers.admin`) | Reloads `config.yml` without restarting the server |

## Permissions

| Node | Default | Description |
|------|---------|-------------|
| `lastactiveplayers.use` | true | Use `/lastactive` and its player subcommands |
| `lastactiveplayers.admin` | op | Use `/lastactive reload` |
| `lastactiveplayers.mvp` | false | Dynamically granted to the current MVP(s) |
| `lastactiveplayers.streak.3` | false | Dynamically granted at a 3-day consecutive login streak |
| `lastactiveplayers.streak.7` | false | Dynamically granted at a 7-day streak |
| `lastactiveplayers.streak.14` | false | Dynamically granted at a 14-day streak |
| `lastactiveplayers.streak.30` | false | Dynamically granted at a 30-day streak |
| `lastactiveplayers.streak.60` | false | Dynamically granted at a 60-day streak |

## How award permissions work

Award permissions (`lastactiveplayers.mvp`, `lastactiveplayers.streak.*`) are **in-memory only**: they are granted when the player joins and removed when they leave or are dethroned. They are never written to your permissions plugin's storage.

Only the highest streak milestone reached is granted. A player with a 30-day streak holds `lastactiveplayers.streak.30` but not the lower milestones. If your rewards plugin checks a specific tier, check the appropriate node for that tier.

## Integrating with a rewards plugin

The `lastactiveplayers.mvp` and `lastactiveplayers.streak.*` nodes are designed to be read by any permission-aware rewards plugin. Because they are granted dynamically by LastActivePlayers you do not need to assign them in LuckPerms or similar -- just reference them as conditions.

**Example: give the MVP a daily kit using DeluxeMenus / CommandsOnJoin**

```yaml
# In your rewards plugin, trigger a command when the joining player has the node:
permission: lastactiveplayers.mvp
command: give %player% diamond 5
```

**Example: LuckPerms meta (reading the streak tier)**

```
/lp group default permission set lastactiveplayers.streak.7 false
```

Then in your script or plugin check `player.hasPermission("lastactiveplayers.streak.7")`.

See [[Rewards Integration]] for complete EssentialsX and DeluxeMenus examples.
