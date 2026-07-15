# How to use

## Get a chest

An admin gives you a VoidChest item:

```text
/vc give <player> <type> [amount]
```

Default types: `basic`, `advanced`, `ultimate`, `vip`.

Permission needed to place and use: `voidchestplus.use` (default: everyone).

## Place it

1. Put the VoidChest item in your hotbar.
2. Place it like a normal chest.
3. You may see a short particle border (chunk visualization).

{% hint style="info" %}
VoidChests cannot sit next to another chest (no double-chest merging). Placement can also be blocked in worlds listed under `settings.disabled-worlds`.
{% endhint %}

## Open the GUI

Right-click your VoidChest. Only the **owner** or an admin can open it.

Typical GUI actions:

- View earnings, trend, boost, and fuel status
- Buy boost
- Upgrade to the next chest type
- Toggle hologram
- Manage item filter
- Toggle purge (if enabled)
- Refuel (if fuel is enabled)
- Pick up the chest (barrier / pickup button)

## How selling works

On each sell cycle the chest:

1. Sells sellable items in its inventory
2. Sells dropped items in its **chunk range** (`1` = 1×1 chunk, `3` = 3×3, `5` = 5×5)
3. Pays you through **Vault**

**Price formula:**

```text
shop price × chest sell% × permission multiplier × boost × Happy Hour
```

Unsellable items can be pulled into the chest storage (if `collect-unsellable` is on) or purged (if purge is on).

## Limits

Default max placed chests: `settings.max-chests-per-player` (default **3**). Override per player with `voidchestplus.limit.<n>`.
