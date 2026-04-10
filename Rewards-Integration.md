LastActivePlayers grants award permissions **in memory on join** and removes them on leave or when the player is dethroned. They are never written to LuckPerms or any other permissions store.

Because the permissions are transient, the DeluxeMenus `view_requirement` and `left_click_requirement` checks are evaluated against the live in-memory state, which is always current.

Only the highest streak milestone permission is held at any time. A player on a 30-day streak holds `lastactiveplayers.streak.30` only -- not the lower tiers.

## EssentialsX kits

**Requires:** EssentialsX 2.20+

Drop-in kit definitions are available in [`examples/essentialsx/kits.yml`](https://github.com/thomasuebel/minecraft-last-active-players/blob/master/examples/essentialsx/kits.yml). Open `plugins/Essentials/config.yml` and paste the contents into the existing `kits:` section. Restart the server or run `/ess reload`.

Six kits are defined:

| Kit | Cooldown | Tied to |
|-----|----------|---------|
| `mvp-daily` | 24 h | `lastactiveplayers.mvp` |
| `streak-3` | 24 h | `lastactiveplayers.streak.3` |
| `streak-7` | 24 h | `lastactiveplayers.streak.7` |
| `streak-14` | 24 h | `lastactiveplayers.streak.14` |
| `streak-30` | 24 h | `lastactiveplayers.streak.30` |
| `streak-60` | 24 h | `lastactiveplayers.streak.60` |

The kits carry no `essentials.kits.*` permission requirement. Access is controlled by the DeluxeMenus menu (below), which runs the kit command as console. EssentialsX still enforces the per-kit cooldown regardless of who issues the command.

Customise the item lists and cooldown values freely.

## DeluxeMenus awards menu

**Requires:** DeluxeMenus 1.13+, PlaceholderAPI with the Player expansion (`/papi ecloud download Player`)

1. Copy [`examples/deluxemenus/awards_menu.yml`](https://github.com/thomasuebel/minecraft-last-active-players/blob/master/examples/deluxemenus/awards_menu.yml) to `plugins/DeluxeMenus/gui_menus/`.
2. Register the file in `plugins/DeluxeMenus/config.yml`:
   ```yaml
   gui_menus:
     awards_menu:
       file: 'awards_menu.yml'
   ```
3. **Restart the server** (a `/dm reload` is not enough to register the `/rewards` command).

Players open the menu with `/rewards`.

> **"Unknown or incomplete command" while typing:** If Minecraft shows this error
> in red as you type `/rewards`, the command is not registered with the server's
> Brigadier dispatcher. Make sure `register_command: true` is set in the menu file
> and **restart the server** (not just `/dm reload`). A reload cannot register new
> commands. See the [DeluxeMenus command registration docs](https://wiki.helpch.at/helpchat-plugins/deluxemenus/options-and-configurations/command-registration)
> for details.

The menu has two reward slots in a compact 27-slot layout:

```
[ ][ ][ ][ ][ ][ ][ ][ ][ ]
[ ][ ][M][ ][ ][S][ ][ ][ ]
[ ][ ][ ][ ][ ][ ][ ][ ][ ]

M = MVP reward slot
S = Streak reward slot
```

**MVP slot** -- shows a gold block when the player holds `lastactiveplayers.mvp`. Clicking claims `kit mvp-daily`. Shows a locked placeholder otherwise.

**Streak slot** -- shows the item and lore for the player's highest active streak milestone (streak.60 down to streak.3, checked in priority order). Shows a locked placeholder when no milestone is active. Because LastActivePlayers only grants the highest milestone node, each player sees exactly one claimable tier at a time.

The menu refreshes every second (`update_interval: 20`) so the display updates promptly if a player's award status changes while the menu is open.

### Deny messages

If a player's award permission is revoked between opening the menu and clicking (e.g. they were dethroned mid-session), they receive a private chat message and the kit command is not issued.

### Adding economy rewards

To also grant in-game currency (EssentialsX Economy), add a console command to `left_click_commands` for the relevant slot:

```yaml
left_click_commands:
  - '[close]'
  - '[console] essentials:kit mvp-daily %player_name%'
  - '[console] eco give %player_name% 500'
```
