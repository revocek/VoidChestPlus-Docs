# Appearance & language

Text uses [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting. PlaceholderAPI placeholders are also parsed where the plugin has player context.

## Language and messages

```yaml
settings:
  language: en
  prefix: "<gold><b>VOIDCHEST</b></gold> <dark_gray>»</dark_gray> "
```

Edit the active file in `plugins/VoidChestPlus/lang/`, then run `/vc reload`.

Bundled languages: English, Czech, German, Spanish, Brazilian Portuguese, Russian, French, Polish, Simplified Chinese and Italian.

## Holograms

```yaml
holograms:
  enabled: true
  provider: "auto"
  y-offset: 1.0
```

Provider values: `auto`, `fancyholograms`, `decentholograms`, `disabled`.

Internal placeholders for `hologram-lines`:

| Placeholder | Value |
| --- | --- |
| `{owner}` | Owner name |
| `{type}` | Type description |
| `{display_name}` | Configured type display name |
| `{money}` | Lifetime earnings |
| `{items}` | Lifetime items sold |
| `{boost_status}` | Active/inactive state and timer |
| `{boost_prefix}` | Active multiplier prefix or empty text |

All PlaceholderAPI placeholders are also supported. Players can hide or show their own chest hologram from the GUI while holograms are globally enabled.

## Sounds and particles

- `settings.sell-sounds` controls normal and large-sale feedback.
- `sounds` controls GUI interactions, errors, purchases and upgrades.
- `settings.sell-particles` controls the sale burst.
- `settings.chunk-visualization` controls the placement range preview.

Use namespaced sound keys such as `entity.experience_orb.pickup`. Set a sound to `none` to disable only that sound.

## GUI layout

The `gui` section controls menu sizes, titles, slots, materials, names and optional lore.

{% hint style="warning" %}
Inventory sizes must be a multiple of 9 between 9 and 54. Keep storage slots separate from button slots; VoidChest+ removes overlaps and writes a warning to the console.
{% endhint %}

Useful GUI lore placeholders are documented directly above each item in the default `config.yml`. Keep that generated file as the authoritative list when designing a custom menu.
