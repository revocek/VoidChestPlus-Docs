---
description: What you need to run VoidChest+ and which integrations are optional.
---

# Requirements & compatibility

## Required

| Requirement                  | Notes                                                                                   |
| ---------------------------- | --------------------------------------------------------------------------------------- |
| **Paper 1.20+** or **Folia** | The plugin declares Paper API 1.20 compatibility and is Folia-aware.                    |
| **Java 21**                  | The plugin is compiled for Java 21.                                                     |
| **Vault**                    | Used for every sell payout.                                                             |
| **A Vault economy**          | For example EssentialsX Economy, CMI or XConomy. Vault alone does not create a balance. |

{% hint style="danger" %}
Vault is the bridge between VoidChest+ and your server economy. It does not create player balances by itself, so you also need an economy plugin such as EssentialsX Economy, CMI or XConomy. If Vault cannot find one, VoidChest+ retries the connection and then disables itself.
{% endhint %}

## Optional integrations

Everything below is optional. Install only the integrations your server actually uses.

| Purpose                  | Supported plugins                                                   |
| ------------------------ | ------------------------------------------------------------------- |
| Sell prices              | EconomyShopGUI, EconomyShopGUI-Premium, ShopGUIPlus                 |
| Holograms                | FancyHolograms, DecentHolograms                                     |
| Custom chest items       | Oraxen, Nexo, ItemsAdder                                            |
| Stacked dropped items    | RoseStacker, WildStacker, UltimateStacker                           |
| Placeholders             | PlaceholderAPI                                                      |
| Boost/upgrade currencies | PlayerPoints, ExcellentEconomy, CoinsEngine, EcoBits, TheNewEconomy |

Without a supported shop plugin, VoidChest+ automatically uses its built-in prices.yml file. Holograms and every other integration are optional. The Nexo, Oraxen and ShopGUIPlus hooks are built and verified against their official APIs. Because third-party plugins evolve independently, run one quick test with the version installed on your server before launch.

## Integration rules worth knowing

* EconomyShopGUI is preferred over ShopGUIPlus when `shop-provider: "auto"` is used.
* FancyHolograms is preferred over DecentHolograms when `holograms.provider: "auto"` is used.
* Custom chest items try Oraxen, then Nexo, then ItemsAdder, and finally the configured vanilla material.
* Stacker integrations are important when farms create item entities larger than vanilla stacks. Keep lore-based stack detection disabled unless you know you need it.
