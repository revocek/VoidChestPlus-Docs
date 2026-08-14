# Permissions

## Declared permissions

| Permission | Default | Grants |
| --- | --- | --- |
| `voidchestplus.use` | everyone | Place and use the player's own VoidChests |
| `voidchestplus.admin` | operators | Admin commands, access/remove other chests, unlimited chest placement |
| `voidchestplus.placement.bypass` | operators | Place in `settings.disabled-worlds` |
| `voidchestplus.fuel.bypass` | nobody | Sell without fuel consumption |

`fuel.bypass-permission` can replace the default fuel bypass node.

## Sell multipliers

Pattern:

```text
voidchestplus.multiplier.<number>
```

Examples:

```text
voidchestplus.multiplier.1.25
voidchestplus.multiplier.1.5
voidchestplus.multiplier.2.0
```

Requires `settings.permission-multipliers: true`. If a player has several valid multiplier nodes, the highest one is used.

## Chest-limit overrides

Pattern:

```text
voidchestplus.limit.<whole-number>
```

Example:

```text
voidchestplus.limit.10
```

If several valid limit nodes match, the highest number is used. Without an override, `settings.max-chests-per-player` applies. Admins are always unlimited.

{% hint style="info" %}
The multiplier and limit families are dynamic and therefore are not individually declared in `plugin.yml`. Add the complete numeric node in your permissions plugin.
{% endhint %}
