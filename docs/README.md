# VoidChest+

VoidChest+ automatically sells items from farms and dropped-item stacks. Players place a chest, open a simple menu, and the earnings go directly to their economy balance.

{% hint style="success" %}
New server owner? Follow [Installation](getting-started/installation.md) and then [First setup](getting-started/first-setup.md). You do not need to understand the whole config to get started.
{% endhint %}

## Choose what you need

| I want to… | Go here |
| --- | --- |
| Install the plugin | [Installation](getting-started/installation.md) |
| Make the first chest work | [First setup](getting-started/first-setup.md) |
| Connect shop prices | [Economy & sell prices](admin/economy-and-prices.md) |
| Create or edit chest tiers | [Chest types](admin/chest-types.md) |
| Enable fuel, filters, purge or boosts | [Gameplay features](admin/features.md) |
| Move data to SQLite or MySQL | [Data storage](admin/storage.md) |
| Import GeorgeV22 VoidChest data | [Migrate from VoidChest](admin/migration.md) |
| Fix a problem | [Troubleshooting](reference/troubleshooting.md) |

## What players get

- Automatic selling from the chest inventory and loaded chunks in its range
- A GUI for storage, boosts, upgrades, filters, fuel, purge and holograms
- Optional personal sell multipliers and chest limits through permissions
- Offline earnings reports and a top-earners leaderboard

## How earnings are calculated

```text
shop price × chest sell rate × permission multiplier × boost × Happy Hour
```

Sell payouts always use the server's **Vault economy**. Upgrade and boost purchases can optionally use PlayerPoints, ExcellentEconomy, CoinsEngine, EcoBits or TheNewEconomy.

{% hint style="info" %}
VoidChest+ supports Paper 1.20+ and Folia, and requires Java 21, Vault and a Vault-compatible economy plugin.
{% endhint %}
