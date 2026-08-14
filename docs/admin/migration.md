# Migrate from VoidChest

VoidChest+ can import data from the GeorgeV22 **VoidChest** plugin format verified against version 6.11.0.

{% hint style="danger" %}
Back up both plugin folders and your economy data first. Keep the old plugin disabled during the migration so its files do not change underneath the importer.
{% endhint %}

## What is imported

- Chest location and owner
- Lifetime money, sold-item and purged-item counters
- Purge and hologram state
- Old chest type and sell-boost level, mapped to a VoidChest+ type by effective sell rate
- Remaining prepaid charge, converted to fuel when the new fuel system is enabled

The old withdrawable player bank needs an explicit choice: pay it through Vault or discard it.

## 1. Put the old data in place

By default, the importer looks for:

```text
plugins/VoidChest/voiddata/
```

You can also pass an absolute path or a folder relative to `plugins/`.

## 2. Run the dry run

```text
/vc migrate
```

Or with a custom source:

```text
/vc migrate OldVoidChest
```

The dry run does not write anything. It reports chest count, unreadable files, type mappings, unmatched sell rates, bank money and prepaid charge.

## 3. Fix unmatched types

The safest option is to create a VoidChest+ type whose `sell-percentage` exactly matches each reported effective rate, then run the dry run again.

`--nearest` allows the importer to choose the closest configured rate at or below the old rate, or the lowest available type. Use this only when that conversion is intentional.

## 4. Decide what happens to the old bank

Choose exactly one flag when the report finds stored bank money:

| Flag | Result |
| --- | --- |
| `--payout` | Deposit each stored balance through Vault |
| `--discard-bank` | Do not transfer the old bank balance |

## 5. Confirm the import

Examples:

```text
/vc migrate confirm --payout
/vc migrate confirm OldVoidChest --payout
/vc migrate confirm OldVoidChest --discard-bank --nearest
```

After completion, check several chest locations, owner balances and `/vc info` values before removing the backup.

{% hint style="warning" %}
If the old data contains prepaid charge and `fuel.enabled` is false, that remaining time cannot be converted. The dry run warns you before confirmation.
{% endhint %}

Successfully processed old bank files are renamed with `.migrated` so a later run does not pay them twice. If a rename fails, the console warns you to handle that file manually.
