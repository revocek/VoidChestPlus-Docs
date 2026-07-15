# Placeholders

Requires **PlaceholderAPI**. All config text fields that support `%placeholder%` can use any PAPI placeholder plus VoidChest+ own ones.

## Player placeholders

| Placeholder | Description |
| --- | --- |
| `%voidchestplus_total_money%` | Total earnings |
| `%voidchestplus_total_items%` | Total items sold |
| `%voidchestplus_total_purged%` | Total items purged |
| `%voidchestplus_chest_count%` | Owned chest count |
| `%voidchestplus_boost_active%` | Boost active? (Yes/No) |
| `%voidchestplus_best_type%` | Best owned chest type |
| `%voidchestplus_rank%` | Leaderboard rank |

## Top placeholders

For ranks **1–100**:

| Placeholder | Description |
| --- | --- |
| `%voidchestplus_top_<N>_name%` | Name of #N |
| `%voidchestplus_top_<N>_money%` | Money of #N |
| `%voidchestplus_top_<N>_items%` | Items sold of #N |

Example: `%voidchestplus_top_1_name%`, `%voidchestplus_top_1_money%`.

## Hologram placeholders

Hologram lines in config also support internal tokens such as `{owner}`, `{money}`, `{boost_status}` — see comments in `config.yml` under `hologram-lines`.
