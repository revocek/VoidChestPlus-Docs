# Using a VoidChest

## Get a chest

An admin gives you one with:

```text
/vc give <player> <type> [amount]
```

The default types are `basic`, `advanced`, `ultimate` and `vip`. Servers can rename or replace them.

## Place it

1. Hold the VoidChest item.
2. Place it like a normal chest.
3. Keep it away from adjacent chests; VoidChests cannot form double chests.
4. A particle outline can show its chunk range.

Placement requires `voidchestplus.use`. The server may also limit how many chests you can own or block placement in selected worlds.

## Feed items into it

A VoidChest handles two sources:

- items stored in its physical inventory;
- dropped item entities in every loaded chunk covered by its range.

Hoppers can insert items. Hoppers cannot extract from a VoidChest. Unloaded chunks are not force-loaded.

## Open the menu

Right-click the chest. Only its owner or an admin can open it.

Depending on server settings, the menu can show:

- storage and lifetime statistics;
- boost purchase and chest upgrade;
- personal item filter;
- fuel status and refilling;
- purge toggle;
- hologram toggle;
- pick-up button.

The storage button opens the physical chest contents. This is where collected unsellable items can be recovered.

## How selling works

Every sell cycle, the chest checks its inventory and dropped items that pass both its type filter and your personal filter. Sellable items are removed and the payment goes straight to your Vault economy balance.

```text
shop price × chest sell rate × permission multiplier × boost × Happy Hour
```

Items with no price are either left alone, moved into storage, or deleted by purge, depending on server and per-chest settings.

## Pick up the chest

Use the barrier/pick-up button in the menu or break the chest as its owner. The chest item is returned, but its placed-chest statistics do not travel inside the item.

GUI pick-up is disabled in Creative mode to prevent duplication. Switch to Survival first.
