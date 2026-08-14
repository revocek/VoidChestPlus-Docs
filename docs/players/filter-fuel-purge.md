# Filter, fuel & purge

## Personal item filter

Open the hopper button in the chest menu. The filter has three modes:

| Mode | Result |
| --- | --- |
| Disabled | Your personal filter does nothing. |
| Whitelist | Only listed materials are processed. |
| Blacklist | Listed materials are ignored. |

Use the item row to add or remove materials. The default menu has eight material slots, but the server owner can change the layout.

The chest type can also have an admin-defined filter. An item must pass both the type filter and your personal filter.

## Fuel

Fuel is disabled by default. When your server enables it:

1. Pick up the configured fuel material on your cursor.
2. Click the fuel button in the chest GUI.
3. The menu shows the added fuel and current capacity.

Fuel is consumed only when a sale succeeds. When the chest is empty or has no sellable items, it does not waste fuel. With no fuel remaining, sellable items stay in place until the chest is refilled.

## Purge

Purge permanently deletes unsellable items. It is available only when the server owner enables it globally, and then it still has to be turned on for each chest from the storage menu.

{% hint style="danger" %}
Use a blacklist when you want the chest to ignore an item. Use purge only when you really want items with no sell price deleted.
{% endhint %}

Purge may continue to remove genuinely unsellable items even when the chest has run out of fuel. Items that have a real sell price are protected and left untouched.
