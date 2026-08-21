---
description: Place and test your first working VoidChest in five simple steps.
---

# 5-minute quick start

Follow these five steps to place one VoidChest and confirm that it sells correctly. Leave optional features disabled until the first sale works.

## 1. Check the economy

VoidChest+ needs both Vault and a Vault-compatible economy plugin. Run your economy plugin's balance command and confirm that a player has a working balance.

If VoidChest+ disables itself with `No economy plugin registered with Vault`, fix this before continuing.

## 2. Choose where prices come from

The default is:

```yaml
shop-provider: "auto"
```

Use one of these paths:

| Your server has…              | What to do                                                |
| ----------------------------- | --------------------------------------------------------- |
| EconomyShopGUI or ShopGUIPlus | Keep `auto`; VoidChest+ reads the shop's sell prices.     |
| No supported shop plugin      | Keep `auto` and edit `plugins/VoidChestPlus/prices.yml`.  |
| More than one shop plugin     | Set the provider explicitly so the choice is predictable. |

See [Economy & sell prices](../admin/economy-and-prices.md) for examples.

## 3. Keep the safe defaults

For a first test, do not enable MySQL, fuel or purge. The defaults already provide:

* YAML storage
* Four chest tiers
* A three-chest limit per player
* A 15-second sell cycle (`300` ticks)
* Internal prices as a fallback

## 4. Reload and give a test chest

```
/vc reload
/vc list
/vc give <player> basic 1
```

Place the chest away from any adjacent normal chest, drop a priced item in the same chunk, and wait for one sell cycle.

## 5. Verify the result

The test is successful when:

* the dropped item disappears or an item in the chest inventory is sold;
* the owner receives money in the Vault economy;
* `/vc info` shows the chest's earnings while an admin looks at it.

{% hint style="success" %}
Once this works, configure chest tiers and optional features one section at a time. Run a quick test after every change; it makes mistakes easy to locate.
{% endhint %}

## If the first sale does not work

Go straight to [Troubleshooting](../reference/troubleshooting.md). The most common cause is a missing sell price, not the chest itself.
