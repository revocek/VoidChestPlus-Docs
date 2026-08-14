# Developer API

VoidChest+ exposes static helpers and three cancellable Bukkit events under `me.revoc.voidchestplus.api`.

Add VoidChest+ as a plugin dependency or soft dependency so its API is only used after the plugin is enabled:

```yaml
depend: [VoidChestPlus]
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

Available helpers include:

- get/check a chest at a location;
- list and count a player's chests;
- read lifetime money and sold-item totals;
- create a configured chest item;
- list available type IDs;
- apply a boost;
- read or set fuel;
- read purged-item count;
- start, stop and inspect Happy Hour.

{% hint style="warning" %}
`VoidChestAPI.removeChest(location)` removes the registry entry, database row and hologram. It does **not** break the physical block or drop a chest item.
{% endhint %}

## Events

| Event | Fired when | Cancellable |
| --- | --- | --- |
| `VoidChestPlaceEvent` | A player is about to register a placed chest | yes |
| `VoidChestBreakEvent` | A player/admin is about to remove a chest | yes |
| `VoidChestSellEvent` | A sale or purge batch is about to apply | yes |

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

Only touch state owned by that region inside the listener. Schedule work that accesses another region or global state through a Folia-safe scheduler.
