# Happy Hour

Global sell multiplier event for every VoidChest.

```text
/vc event <multiplier> <minutes>
/vc event stop
```

| Argument | Limits |
| --- | --- |
| `multiplier` | Max **100** |
| `minutes` | Max **10080** (7 days) |

Requires `voidchestplus.admin`. Players are notified via configured broadcast messages.

While active, the multiplier stacks with chest sell %, permission multipliers, and personal boosts.
