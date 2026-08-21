---
description: Current developer API for the unreleased VoidChest+ 1.0.0 build.
---

# Developer API

VoidChest+ exposes static helpers and three cancellable Bukkit events under `me.revoc.voidchestplus.api`.

Declare VoidChest+ as a dependency if your plugin requires it. Use a soft dependency only when your plugin can also run without VoidChest+. In both cases, access the API after VoidChest+ has finished enabling.

```yaml
depend: [VoidChestPlus]
# or, if optional:
softdepend: [VoidChestPlus]
```

## Common operations

```java
import me.revoc.voidchestplus.api.VoidChestAPI;

if (VoidChestAPI.isVoidChest(block.getLocation())) {
    var data = VoidChestAPI.getChestData(block.getLocation());
    double lifetimeEarnings = data.getMoney();
}

var item = VoidChestAPI.createVoidChestItem("advanced");
player.getInventory().addItem(item);

VoidChestAPI.applyBoost(location, 2.0, 60 * 60 * 1000L);
VoidChestAPI.startGlobalEvent(2.0, 60);
```

The current public API includes:

* getChestData(Location) and isVoidChest(Location);
* getChestsByOwner(UUID), getChestCount(UUID) and getTotalChestCount();
* getTotalMoneyEarned(UUID) and getTotalItemsSold(UUID);
* createVoidChestItem(String) and getAvailableTypes();
* removeChest(Location);
* applyBoost(Location, multiplier, durationMillis);
* getFuel(Location) and setFuel(Location, amount);
* getPurgedItems(Location);
* startGlobalEvent(multiplier, minutes), stopGlobalEvent(), isGlobalEventActive() and getGlobalMultiplier().

{% hint style="warning" %}
`VoidChestAPI.removeChest(location)` removes the registry entry, database row and hologram. It does **not** break the physical block or drop a chest item.
{% endhint %}

## Events

| Event                 | Fired when                                   | Cancellable |
| --------------------- | -------------------------------------------- | ----------- |
| `VoidChestPlaceEvent` | A player is about to register a placed chest | yes         |
| `VoidChestBreakEvent` | A player/admin is about to remove a chest    | yes         |
| `VoidChestSellEvent`  | A sale or purge batch is about to apply      | yes         |

Example:

```java
@EventHandler
public void onVoidChestSell(VoidChestSellEvent event) {
    if (shouldBlockSale(event.getOwnerUUID())) {
        event.setCancelled(true);
    }
}
```

`VoidChestSellEvent#setMoneyEarned` can reduce a payout. Values at or below zero abort the sale, and values above the originally calculated payout are clamped back down. A purge-only batch uses the same event with zero money.

## Folia threading

On Paper, the sell event runs on the main thread. On Folia, it runs on the region thread that owns the chest chunk and is marked asynchronous when that is not Bukkit's primary thread.

Only touch state owned by that region inside the listener. Schedule work that accesses another region or global state through a Folia-safe scheduler. For a missing chest, getChestData returns null, isVoidChest returns false, fuel and purged-item lookups return -1, and mutating methods such as applyBoost and setFuel return false.
