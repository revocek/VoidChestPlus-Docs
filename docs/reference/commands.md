# Commands

Main command: `/voidchest`<br>
Alias: `/vc`

| Command | Permission | Who can run it | Description |
| --- | --- | --- | --- |
| `/vc` | — | Console/player | Show command help |
| `/vc top [page]` | — | Console/player | Show the earnings leaderboard |
| `/vc list` | `voidchestplus.admin` | Console/player | List type IDs and sell rates |
| `/vc give <player> <type> [amount]` | `voidchestplus.admin` | Console/player | Give 1–64 chests to an online player |
| `/vc admin <player>` | `voidchestplus.admin` | Player | Open the chest-management GUI |
| `/vc info` | `voidchestplus.admin` | Player | Inspect a looked-at VoidChest within five blocks |
| `/vc event <multiplier> <minutes>` | `voidchestplus.admin` | Console/player | Start Happy Hour |
| `/vc event stop` | `voidchestplus.admin` | Console/player | Stop Happy Hour |
| `/vc reload` | `voidchestplus.admin` | Console/player | Reload supported configuration |
| `/vc migrate [folder]` | `voidchestplus.admin` | Console/player | Dry-run an old VoidChest import |
| `/vc migrate confirm [folder] [flags]` | `voidchestplus.admin` | Console/player | Execute the import |

Migration flags: `--payout`, `--discard-bank`, `--nearest`. Read [Migrate from VoidChest](../admin/migration.md) before confirming.

Most player actions happen in the chest GUI rather than through commands.
