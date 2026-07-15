# Permissions

| Permission | Default | Description |
| --- | --- | --- |
| `voidchestplus.use` | `true` | Place and use own VoidChests |
| `voidchestplus.admin` | `op` | Admin commands; open/manage others' chests; ignore chest limit |
| `voidchestplus.placement.bypass` | `op` | Place in `settings.disabled-worlds` |
| `voidchestplus.fuel.bypass` | `false` | Sell without consuming fuel (overridable in `fuel.bypass-permission`) |

## Dynamic permissions

These are not pre-declared with defaults in `plugin.yml`:

| Pattern | Effect |
| --- | --- |
| `voidchestplus.multiplier.<x>` | Sell multiplier, e.g. `voidchestplus.multiplier.1.5` (needs `settings.permission-multipliers: true`) |
| `voidchestplus.limit.<n>` | Max placed chests override, e.g. `voidchestplus.limit.10` |
