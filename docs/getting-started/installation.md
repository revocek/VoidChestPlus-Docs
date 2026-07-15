# Installation

1. Install a **Paper** (or Folia) server, API **1.20+**.
2. Install **Vault** and an economy plugin that hooks into Vault (required).
3. Optionally install a shop plugin (EconomyShopGUI / ShopGUIPlus) for live prices. Without one, VoidChest+ falls back to `prices.yml`.
4. Drop `VoidChestPlus-*.jar` into `plugins/`.
5. Restart (or start) the server.
6. Edit `plugins/VoidChestPlus/config.yml`, then run `/vc reload`.

{% hint style="success" %}
First run generates the plugin folder, default config, language files, and (when needed) `prices.yml`.
{% endhint %}

## Update

Replace the jar and run `/vc reload` when only config/lang changed. For major updates, always check the changelog and restart if the update says so.

## Languages

Set `settings.language` in `config.yml` to a bundled code:

`en`, `cs`, `de`, `es`, `fr`, `it`, `pl`, `pt-br`, `ru`, `zh-cn`

Or add your own `lang/messages_<code>.yml`.
