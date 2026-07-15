# Dependencies

## Required

| Plugin | Why |
| --- | --- |
| **Vault** | All sell payouts and default currency payments |

## Soft depends (optional)

| Plugin | Role |
| --- | --- |
| EconomyShopGUI / EconomyShopGUI-Premium | Sell prices |
| ShopGUIPlus | Sell prices |
| PlaceholderAPI | Placeholders in messages, lore, holograms |
| FancyHolograms / DecentHolograms | Chest holograms |
| ItemsAdder / Oraxen / Nexo | Custom chest item models |
| WildStacker / UltimateStacker / RoseStacker | Correct stacked drop amounts |
| PlayerPoints, CoinsEngine, EcoBits, ExcellentEconomy, TheNewEconomy, Essentials, CMI, XConomy | Extra currencies for boost/upgrade costs |

{% hint style="warning" %}
Stacker plugins must be listed as soft-depends so they enable before VoidChest+ hooks them. Without that ordering, ground stacks can sell as vanilla amounts.
{% endhint %}

## Shop provider

`shop-provider` in config:

| Value | Behavior |
| --- | --- |
| `auto` | Detect EconomyShopGUI → ShopGUIPlus → internal |
| `EconomyShopGUI` / `ShopGUIPlus` | Force that provider |
| `internal` | Always use `prices.yml` |
