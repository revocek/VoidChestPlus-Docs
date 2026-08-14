# Requirements & compatibility

## Required

| Requirement | Notes |
| --- | --- |
| **Paper 1.20+** or **Folia** | The plugin declares Paper API 1.20 compatibility and is Folia-aware. |
| **Java 21** | The plugin is compiled for Java 21. |
| **Vault** | Used for every sell payout. |
| **A Vault economy** | For example EssentialsX Economy, CMI or XConomy. Vault alone does not create a balance. |

{% hint style="danger" %}
If Vault has no economy provider, VoidChest+ retries the connection and then disables itself. Install and configure a Vault-compatible economy plugin before troubleshooting anything else.
{% endhint %}

## Optional integrations

You only need the integrations that match your server.

| Purpose | Supported plugins |
| --- | --- |
| Sell prices | EconomyShopGUI, EconomyShopGUI-Premium, ShopGUIPlus |
| Holograms | FancyHolograms, DecentHolograms |
| Custom chest items | Oraxen, Nexo, ItemsAdder |
| Stacked dropped items | RoseStacker, WildStacker, UltimateStacker |
| Placeholders | PlaceholderAPI |
| Boost/upgrade currencies | PlayerPoints, ExcellentEconomy, CoinsEngine, EcoBits, TheNewEconomy |

Without a supported shop plugin, VoidChest+ uses its built-in `prices.yml` file. Holograms and all other integrations are optional.

## Integration rules worth knowing

- EconomyShopGUI is preferred over ShopGUIPlus when `shop-provider: "auto"` is used.
- FancyHolograms is preferred over DecentHolograms when `holograms.provider: "auto"` is used.
- Custom chest items try Oraxen, then Nexo, then ItemsAdder, and finally the configured vanilla material.
- Stacker integrations are important when farms create item entities larger than vanilla stacks. Keep lore-based stack detection disabled unless you know you need it.
