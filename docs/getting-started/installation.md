---
description: Install VoidChest+ safely and confirm that it started correctly.
---

# Installation

## Before you begin

Before installing VoidChest+, confirm that the server runs Java 21 on Paper 1.20+ or Folia and already has:

1. Vault
2. A Vault-compatible economy plugin, such as EssentialsX Economy, CMI or XConomy

## Install VoidChest+

1. Stop the server.
2. Put `VoidChestPlus-*.jar` in the server's `plugins/` folder.
3. Optionally install a supported shop, hologram, stacker or custom-item plugin.
4. Start the server.
5. Look for VoidChest+ ... has been enabled! in the console.
6. Continue with the 5-minute quick start.

On first start, the plugin creates:

```
plugins/VoidChestPlus/
├── config.yml
├── prices.yml
├── lang/
└── voidchests.yml
```

`voidchests.yml` is used by the default YAML storage. SQLite and MySQL use different data files or connections.

{% hint style="warning" %}
Do not use Bukkit's `/reload`. Use `/vc reload` for supported configuration changes, or restart the server when replacing the plugin JAR or changing the database type.
{% endhint %}

## Update the plugin

1. Back up `plugins/VoidChestPlus/`.
2. Stop the server.
3. Replace the old VoidChest+ JAR.
4. Start the server and check the console.

New non-chest config keys are added automatically without replacing your existing values. The plugin deliberately does not recreate deleted or customized entries below `chests:`.

## Change language

Set `settings.language` in `config.yml`:

```yaml
settings:
  language: en
```

Bundled codes: `en`, `cs`, `de`, `es`, `fr`, `it`, `pl`, `pt-br`, `ru`, `zh-cn`.

You can also create `lang/messages_<code>.yml` and use your own code. Run `/vc reload` after changing language files.
