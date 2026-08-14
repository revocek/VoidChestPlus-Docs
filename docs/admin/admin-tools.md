# Admin tools

All commands on this page require `voidchestplus.admin` unless stated otherwise.

## Give and inspect chests

```text
/vc list
/vc give <player> <type> [amount]
/vc info
```

- `/vc list` shows every current type ID and sell rate.
- `/vc give` requires an online player. Amount is limited to 1–64; excess items drop safely if the inventory is full.
- `/vc info` shows owner, type, lifetime earnings and sold items for the VoidChest within five blocks you are looking at. Only players can use it.

## Manage a player's chests

```text
/vc admin <player>
```

The paginated GUI supports online players and known offline players:

- **Left-click** a listing to teleport to the chest.
- **Right-click** to remove it. If the owner is online, the item is returned to them; otherwise it drops at the old chest location.

Admins can also open and remove other players' VoidChests in the world and do not have a placement limit.

## Reload configuration

```text
/vc reload
```

This reloads configuration, language, price provider, hologram provider, hooks, GUI cache, autosave timing and the sell interval.

It does not switch the active database connection. Restart after changing `database.type` or replacing the JAR.

## Other tools

- `/vc event …` controls [Happy Hour](happy-hour.md).
- `/vc migrate …` imports data from the GeorgeV22 VoidChest plugin; use the dedicated [migration guide](migration.md).
