# Placeholders

Install PlaceholderAPI before using these values in scoreboards, menus or other plugins. VoidChest+ registers its expansion automatically; no separate eCloud download is needed.

## Player placeholders

| Placeholder | Result |
| --- | --- |
| `%voidchestplus_total_money%` | Total earnings across owned chests, rounded for display |
| `%voidchestplus_total_items%` | Total sold items |
| `%voidchestplus_total_purged%` | Total purged items |
| `%voidchestplus_chest_count%` | Placed chest count |
| `%voidchestplus_boost_active%` | `Yes` or `No` |
| `%voidchestplus_best_type%` | Best owned type ID or `None` |
| `%voidchestplus_rank%` | Leaderboard rank or `-` |

These placeholders need player context. Without it, they return an empty value.

## Top-earner placeholders

Replace `<N>` with a rank from 1 to 100:

| Placeholder | Result |
| --- | --- |
| `%voidchestplus_top_<N>_name%` | Player name |
| `%voidchestplus_top_<N>_money%` | Formatted earnings |
| `%voidchestplus_top_<N>_items%` | Sold item count |

Example:

```text
%voidchestplus_top_1_name%
%voidchestplus_top_1_money%
%voidchestplus_top_10_items%
```

An empty rank returns `-`.

## Hologram-only tokens

`hologram-lines` also supports VoidChest+ internal tokens:

```text
{owner} {type} {display_name} {money} {items}
{boost_status} {boost_prefix}
```

These brace tokens are not PlaceholderAPI placeholders and only work in the hologram configuration.
