# Chest types

Every entry below `chests:` is a tier. Its key is the type ID used by `/vc give`, upgrades and the API.

## Small working example

```yaml
chests:
  basic:
    display-name: "<green><b>Basic VoidChest</b>"
    description: "Basic"
    material: "CHEST"
    sell-percentage: 0.5
    range: 1
    filter:
      mode: "disabled"
      items: []
    upgrade-to: "advanced"
    upgrade-cost: 5000
    upgrade-currency: "vault"
    lore:
      - "<gray>Sells at <green>{percent}"
      - "<yellow>Place to activate!"
```

## Core fields

| Field | What it controls |
| --- | --- |
| `display-name` | Item and GUI name; MiniMessage supported |
| `description` | Short human-readable tier name |
| `material` | Vanilla fallback item/block |
| `sell-percentage` | `0.5` = 50%, `1.0` = 100%, `1.5` = 150% |
| `range` | Loaded chunk footprint: `1`, `3` or `5` |
| `lore` | Item description; supports `{percent}` and `{description}` |

The range is chunk-aligned and covers full world height. A range of `3` means the chest's chunk plus one chunk in every horizontal direction. Unloaded chunks are never force-loaded.

## Type-level filter

```yaml
filter:
  mode: "blacklist"
  items:
    - DIRT
    - COBBLESTONE
```

Modes:

| Mode | Result |
| --- | --- |
| `disabled` | This type accepts all materials. |
| `whitelist` | Only listed materials pass. |
| `blacklist` | Listed materials do not pass. |

This type filter is separate from the owner's per-chest GUI filter. An item must pass both filters.

## Upgrade path

```yaml
upgrade-to: "advanced"
upgrade-cost: 5000
upgrade-currency: "vault"
```

- `upgrade-to` must exactly match another type ID.
- Remove `upgrade-to` from the last tier.
- The upgrade keeps owner, earnings, boost time, fuel, counters and per-chest settings.
- The target type controls the new sell rate, range and type-level filter.

## Custom chest items

Use one optional ID that matches your custom-item plugin:

```yaml
oraxen-id: "my_pack:void_chest"
nexo-id: "my_pack:void_chest"
itemsadder-id: "my_pack:void_chest"
custom-model-data: 0
```

The lookup order is Oraxen → Nexo → ItemsAdder → `material`. `custom-model-data` can also be applied to the resulting item; `0` disables it.

{% hint style="warning" %}
Keep `material` valid even when using a custom item. It is the safe fallback when the integration or custom ID is unavailable.
{% endhint %}

## Default tiers

| ID | Sell rate | Upgrade |
| --- | --- | --- |
| `basic` | 50% | `advanced` |
| `advanced` | 75% | `ultimate` |
| `ultimate` | 100% | `vip` |
| `vip` | 150% | none |

You can add, rename or remove types. Existing placed chests still need their referenced type ID to exist; otherwise the plugin cannot apply that tier's current settings.
