# Mineraculous Templates

Official [Blockbench](https://www.blockbench.net/) (`.bbmodel`) template files for creating custom **Kwamis**, **Miraculouses**, **Suits**, and **Tools** for **Mineraculous** resource packs, look packs, and Java addons.

[![Available on GitHub](https://rawcdn.githack.com/intergrav/devins-badges/1aec26abb75544baec37249f42008b2fcc0e731f/assets/cozy/available/github_vector.svg)](https://github.com/Mineraculous/Templates)
[![Read the Documentation](https://rawcdn.githack.com/intergrav/devins-badges/1aec26abb75544baec37249f42008b2fcc0e731f/assets/cozy/documentation/ghpages_vector.svg)](https://mineraculous.wiki.thomasglasser.dev/)
[![Discord](https://rawcdn.githack.com/intergrav/devins-badges/1aec26abb75544baec37249f42008b2fcc0e731f/assets/cozy/social/discord-singular_vector.svg)](https://discord.gg/Vd6yX2ngWX)

---

## 📁 Repository Overview

```
Templates/
├── kwamis/
│   ├── butterfly_kwami.bbmodel
│   ├── cat_kwami.bbmodel
│   └── ladybug_kwami.bbmodel
├── miraculous/
│   ├── butterfly_miraculous.bbmodel
│   ├── butterfly_miraculous_hidden.bbmodel
│   ├── cat_miraculous.bbmodel
│   └── ladybug_miraculous.bbmodel
├── suits/
│   ├── kamikotization/
│   │   └── weather_control.bbmodel
│   └── miraculous/
│       ├── butterfly_suit.bbmodel
│       ├── cat_suit.bbmodel
│       └── ladybug_suit.bbmodel
└── tools/
    ├── kamikotization/
    │   ├── weather_control_parasol_closed.bbmodel
    │   └── weather_control_parasol_open.bbmodel
    └── miraculous/
        ├── butterfly_cane.bbmodel
        ├── cat_staff.bbmodel
        └── ladybug_yoyo.bbmodel
```

---

## 🛠 Template Categories

| Directory | Contents | Typical Use |
|---|---|---|
| [`kwamis/`](kwamis/) | Base Kwami entity models & animations | Custom Kwamis in Java addons (`geo/entity/miraculous/<id>.geo.json`) |
| [`miraculous/`](miraculous/) | Camouflaged & powered Miraculous jewel models | Miraculous item models for `camouflaged_miraculous` and `powered_miraculous` look contexts |
| [`suits/`](suits/) | GeckoLib armor models for Miraculous & Kamikotization suits | Transformed suit armor for `miraculous_suit` and `kamikotization_suit` look contexts |
| [`tools/`](tools/) | Miraculous & Kamikotization weapon/tool models (including state variants) | Held/thrown tool models for `miraculous_tool` and `kamikotization_tool` look contexts |

---

## 🚀 Usage

1. **Install Prerequisites**: Open the `.bbmodel` files in [Blockbench](https://www.blockbench.net/) with the **GeckoLib Animation Utils** plugin installed.
2. **Customize While Preserving Rigging**: Keep the existing bone names and hierarchy intact for armor/entity rigs (such as suit limbs and Kwami bones) so GeckoLib rendering and animations attach properly in-game.
3. **Export Assets**:
   * Export geometry as `.geo.json`
   * Export animations (when applicable) as `.animation.json`
   * Save textures (and optional `_glowmask.png` emissive layers) as `.png`
4. **Integrate Into Mineraculous**:
   * **Look Packs / Resource Packs**: Reference your exported models, animations, and textures using the [Look Generator](https://jsons.thomasglasser.dev/mineraculous/look/) and [Creating a Look Guide](https://jsons.thomasglasser.dev/guides/look/).
   * **Java Addons**: Place assets in `src/main/resources/assets/<mod_id>/` and register them with `MineraculousLookProvider` in [Addon-MDK](https://github.com/Mineraculous/Addon-MDK).

---

## 🔗 Links

* 🌐 [Official Wiki](https://mineraculous.wiki.thomasglasser.dev/)
* 🛠️ [Tommy's JSON Generator & Guides](https://jsons.thomasglasser.dev/)
* 📦 [Resources (Public Mod Assets & Data)](https://github.com/Mineraculous/Resources)
* 🧩 [Addon-MDK](https://github.com/Mineraculous/Addon-MDK)
* 💬 [Discord Community](https://discord.gg/Vd6yX2ngWX)
