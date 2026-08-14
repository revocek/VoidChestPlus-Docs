# Gameplay features

Start with the defaults, then enable one optional system at a time.

## Sell cycle and notifications

```yaml
settings:
  sell-interval: 300
  action-bar-notifications: true
  sell-particles: true
  offline-earnings-report: true
```

`300` ticks is 15 seconds. A very low interval increases work across every placed chest; lower it only after testing on your server.

## Unsellable-item collection

```yaml
settings:
  collect-unsellable: true
```

When enabled, unsellable **ground drops** that pass the filters are moved into the physical VoidChest inventory if there is room. Players can reach that inventory from the storage button in the GUI.

Hoppers may insert items into a VoidChest. Hopper extraction is blocked so items cannot bypass the sell, filter and purge pipeline.

## Player filters

```yaml
settings:
  player-filter-enabled: true
```

This adds the filter button to every chest GUI. The owner can choose disabled, whitelist or blacklist and fill the configured filter slots. See [Filter, fuel & purge](../players/filter-fuel-purge.md).

## Fuel

```yaml
fuel:
  enabled: false
  item: "COAL"
  fuel-per-item: 10
  max-fuel: 1000
  consumption-per-sell: 1
  start-amount: 100
  bypass-permission: "voidchestplus.fuel.bypass"
```

Fuel is consumed only after a successful sell cycle, not for every empty check. With no fuel, valuable items remain untouched. Purge can still remove genuinely unsellable items.

## Purge

```yaml
purge:
  enabled: false
  notify-owner: false
```

This is a two-step safety system:

1. `purge.enabled: true` allows purging globally and shows the GUI button.
2. Each chest owner must enable purge for that chest.

Purge permanently deletes items with no sell price that pass the active filters. Keep it disabled until your price source and filters are tested.

{% hint style="danger" %}
Purge is not a replacement for a blacklist. If an item should be ignored rather than deleted, filter it out.
{% endhint %}

## Boost

```yaml
boost:
  enabled: true
  multiplier: 2.0
  duration: 3600
  currency: "vault"
  cost: 5000
```

There is one admin-defined boost. Every purchase extends its remaining duration; purchases do not stack the multiplier itself.

## Permission multipliers and limits

```yaml
settings:
  permission-multipliers: true
  max-chests-per-player: 3
```

- `voidchestplus.multiplier.1.5` gives a 1.5× multiplier.
- If several multiplier permissions match, the highest valid value wins.
- `voidchestplus.limit.10` changes the normal limit to 10.
- If several limit permissions match, the highest number wins.
- Admins have no chest limit.

## World restrictions

```yaml
settings:
  disabled-worlds:
    - world_spawn
    - world_nether
```

Names are case-insensitive. `voidchestplus.placement.bypass` ignores the list.
