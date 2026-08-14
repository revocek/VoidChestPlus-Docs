# Data storage

VoidChest+ supports YAML, SQLite and MySQL.

## Which one should I use?

| Type | Good for | Stored in |
| --- | --- | --- |
| `YAML` | Small and simple servers | `voidchests.yml` |
| `SQLITE` | Most single-server setups | `voidchests.db` |
| `MYSQL` | External database or larger setups | MySQL server |

YAML is the default and needs no setup.

## Change the storage type

```yaml
database:
  type: "SQLITE"
```

Then perform a **full server restart**. `/vc reload` intentionally keeps the currently connected backend and prints a warning.

VoidChest+ records the last storage type and migrates existing chest rows when the type changes on restart. Keep a backup until you have confirmed that the new backend contains every chest.

## MySQL example

```yaml
database:
  type: "MYSQL"
  mysql:
    host: "127.0.0.1"
    port: 3306
    database: "voidchest"
    username: "voidchest"
    password: "change-me"
    pool-size: 10
    max-lifetime: 1800000
```

The MySQL and SQLite JDBC drivers are loaded through Paper's library loader. The server needs network access to download an uncached driver on first use.

{% hint style="danger" %}
If the configured database cannot connect, VoidChest+ refuses to start instead of silently using an empty fallback. Fix the database error; do not delete the old data files.
{% endhint %}

## Save intervals

```yaml
database:
  autosave-interval: 300
  sell-persist-throttle: 30
```

- `autosave-interval` is the background save period in seconds; the minimum effective value is 1 second.
- `sell-persist-throttle` limits how often an active chest is saved after sales. `0` disables these on-sale saves and relies on autosave.

Lower numbers reduce the possible rollback window after a hard crash but create more writes.

## Back up before risky changes

Back up the whole `plugins/VoidChestPlus/` folder and, for MySQL, export the database. A backup should include the storage marker files as well as the data itself.
