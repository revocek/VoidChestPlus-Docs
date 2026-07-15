# Boost & upgrades

## Boost

If `boost.enabled` is true, the chest GUI shows a boost button (default: Nether Star).

- One configured multiplier (default **2×**)
- Each purchase adds more **duration** (time stacks)
- Cost and currency are set in `config.yml` (`boost.cost`, `boost.currency`)

Supported payment currencies for boost/upgrade include: `vault`, `playerpoints`, `excellenteconomy[:id]`, `coinsengine[:id]`, `ecobits[:id]`, `theneweconomy[:id]` / `tne`.

Sell payouts themselves always use **Vault**.

## Upgrades

Chest types can chain with `upgrade-to`, `upgrade-cost`, and `upgrade-currency`.

Default path:

| From | To | Default cost |
| --- | --- | --- |
| basic (50%) | advanced | 5000 vault |
| advanced (75%) | ultimate | 10000 vault |
| ultimate (100%) | vip | 25000 vault |
| vip (150%) | — | max tier |

Upgrade keeps chest stats (earnings, boost, filter settings, etc.). The upgrade button only shows when the current type has `upgrade-to` set.
