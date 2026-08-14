# Troubleshooting

Start with the console. VoidChest+ reports startup failures plus its selected scheduler, shop provider and hologram provider. Database and integration problems also produce targeted warnings.

## The plugin does not enable

### `UnsupportedClassVersionError`

The server is not running Java 21. Update the Java runtime used by the actual server process, not only the system default.

### `No economy plugin registered with Vault`

Vault is installed, but no economy service is available. Install or correctly configure a Vault-compatible economy plugin such as EssentialsX Economy, CMI or XConomy.

### Database connection failure

VoidChest+ deliberately refuses to start with an empty fallback database. Check the MySQL host, port, credentials, firewall and JDBC download access. Preserve the old data files.

## The chest works but pays nothing

1. Find the startup line `Shop provider:`.
2. If it says internal, check `prices.yml` for the exact Bukkit material name and a positive price.
3. If it names a shop plugin, confirm that plugin has a sell price for the item.
4. Run `/vc reload` and retest with a simple vanilla item.
5. Check filters: the item must pass both the type filter and personal filter.
6. If fuel is enabled, refill the chest.

The console warning `prices.yml is empty` means no usable price provider is available.

## Some dropped stacks sell the wrong amount

- Confirm RoseStacker, WildStacker or UltimateStacker is enabled before VoidChest+.
- Check that the integration appears in startup logs.
- Run `/vc reload` after installing or reloading the stacker hook.
- Keep `settings.lore-stack-detection` disabled unless the stacker has no API and you accept the security risk.

## A player cannot place a chest

Check, in this order:

1. `voidchestplus.use`
2. the player's placed-chest limit
3. `settings.disabled-worlds`
4. whether another chest is horizontally adjacent
5. whether another plugin cancelled `VoidChestPlaceEvent`

Admins bypass the normal limit and can bypass disabled worlds with `voidchestplus.placement.bypass`.

## A player cannot open or remove a chest

Only the owner or an admin can access it. The owner still needs `voidchestplus.use`. GUI pick-up is intentionally disabled in Creative mode.

## Holograms do not appear

- Install FancyHolograms or DecentHolograms.
- Check `holograms.enabled` and `holograms.provider`.
- Confirm the selected provider in startup or reload logs.
- Open the chest menu and make sure its per-chest hologram toggle is visible.

## Purge is enabled but there is no button

The per-chest purge toggle lives in the storage submenu. Both of these must be enabled:

```yaml
purge:
  enabled: true
gui:
  storage-menu:
    enabled: true
```

The console warns when purge is enabled while the storage menu is disabled.

## A config change did not apply

- Use `/vc reload`, not Bukkit `/reload`.
- Changing `database.type` requires a restart.
- Check YAML indentation and console parsing errors.
- Valid GUI sizes are 9–54 in steps of 9.
- Valid chest ranges are 1, 3 and 5.

## Chests appear missing after changing storage

Stop the server and restore your backup before making more changes. Storage changes migrate on restart and are tracked by `storage-type.marker`. Do not delete the former YAML, SQLite or MySQL data until the new backend has been verified.

## Still stuck?

Collect these details before asking for support:

- VoidChest+ version
- Server software and Minecraft version
- Java version
- Startup lines for economy, shop, holograms, database and hooks
- The exact console error
- Relevant config section with passwords removed
- Steps that reproduce the problem
