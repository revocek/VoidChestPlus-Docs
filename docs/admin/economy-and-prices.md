# Economy & sell prices

There are two separate concepts:

1. **Sell prices** decide what an item is worth.
2. **Vault economy** receives every VoidChest payout.

A shop plugin does not replace Vault, and Vault alone does not provide prices.

## Choose a price source

Set `shop-provider` in `config.yml`:

| Value | Result |
| --- | --- |
| `auto` | EconomyShopGUI → ShopGUIPlus → `prices.yml` |
| `EconomyShopGUI` | Prefer EconomyShopGUI; falls back if unavailable |
| `ShopGUIPlus` | Prefer ShopGUIPlus; falls back if unavailable |
| `internal` | Always use `prices.yml` |

Recommended for most servers:

```yaml
shop-provider: "auto"
```

After `/vc reload`, check the console line beginning with `Shop provider:` to see the selected source.

## Use the built-in price list

Edit `plugins/VoidChestPlus/prices.yml`:

```yaml
prices:
  COBBLESTONE: 0.5
  IRON_INGOT: 15.0
  DIAMOND: 100.0
```

Rules:

- Use Bukkit material names in uppercase.
- Each number is the sell price for one item before multipliers.
- Missing, zero or negative prices make the item unsellable.
- Run `/vc reload` after editing the file.

## How the final payout is calculated

```text
item sell price
× chest sell-percentage
× highest permission multiplier
× active personal boost
× active Happy Hour multiplier
```

Example: a $10 item in a 75% chest with a 2× boost pays `$10 × 0.75 × 2 = $15`.

## Upgrade and boost payment currencies

Chest sales always pay through Vault. Purchases can use a different provider:

| Config value | Provider |
| --- | --- |
| `vault` | Vault economy |
| `playerpoints` or `points` | PlayerPoints |
| `excellenteconomy[:id]` | ExcellentEconomy |
| `coinsengine[:id]` | CoinsEngine |
| `ecobits[:id]` | EcoBits |
| `theneweconomy[:id]` or `tne[:id]` | TheNewEconomy |

Examples:

```yaml
boost:
  currency: "playerpoints"

chests:
  basic:
    upgrade-currency: "excellenteconomy:coins"
```

If a configured purchase currency is unavailable, VoidChest+ warns in the console and falls back to Vault when possible.
