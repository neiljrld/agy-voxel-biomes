# Voxel Biomes — Antigravity UI Theme Plugin

A **Minecraft-inspired 2.5D voxel + BSL/Complementary Shader-style** UI theme plugin for Google Antigravity featuring **4 distinct biomes**, paired **Dark & Light modes** (8 presets total), **cute looping voxel wildlife**, iconic **3D block props**, and **distraction-free side-gutter Chat wallpapers**.

Every single wallpaper is a lightweight, original animated SVG (`62–99 KiB`, `613–1196` DOM nodes, 100% GPU-composited sine-curve CSS animations, inverse-square radial shader lighting, zero `<feGaussianBlur>` jank, full `prefers-reduced-motion` support), and every color palette is mathematically verified for **WCAG AA** readability.

> **Disclaimer:** *Voxel Biomes is an independent, non-commercial, Minecraft-inspired fan project using original SVG artwork (no extracted game assets or textures). NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.*

---

## Previews

### Home Panoramas — Dark Mode
![Home Dark Mode — Overworld Sunset, Cherry Grove, Crimson Nether, Starlit End](previews/home-dark.png)

### Home Panoramas — Light Mode
![Home Light Mode — Overworld Sunset, Cherry Grove, Crimson Nether, Starlit End](previews/home-light.png)

### Distraction-Free Side-Gutter Chat — Dark Mode
> Center `55%` reading column is **100% transparent & clear** — zero shapes or particles ever cross behind your code or prose.

![Chat Dark Mode — Side-Gutter Biomes](previews/chat-dark.png)

### Distraction-Free Side-Gutter Chat — Light Mode
![Chat Light Mode — Side-Gutter Biomes](previews/chat-light.png)

---

## What's Inside (4 Biomes × Dark & Light Pairs)

| Preset | Cute Looping Wildlife | Iconic 3D Voxel Props | Shader & Atmosphere Details |
| :--- | :--- | :--- | :--- |
| **Overworld Sunset** | Curled **Sleeping Fox** (breathing, ear twitch & bold floating pixel `Z z z`), hovering **Bumblebee**, gliding **Birds** | **Left:** Tall Woodland Cliff, Campfire, Crafting Table, Oak Chest, Hay Bales, Glow Berries, Mushrooms, Lush Tall Grass & Wildflowers · **Right:** Open Golden Sun, Cozy Cottage (window boxes & chimney smoke), Smelting Furnace, Barrel, Carved Lantern Pumpkin & Sunflowers | Asymmetric BSL volumetric sunset god-rays, glaring square sun, continuous stepped mountain range + silhouette Gothic spire, sparkling valley water, rising fireflies |
| **Cherry Grove** | Grazing **Pink Sheep**, hovering **Bumblebees**, mossy **Sniffer** | **Left:** Overhanging Sakura Canopy, Bee Nest, Smelting Furnace, Oak Chest, Barrels, Mushrooms, Glow Berries · **Right:** Airy overhanging Sakura bough, **Cozy 2.5D Sakura Tea Hut / Gazebo** (pagoda roof, glowing shoji windows & hanging lanterns), Campfire, Azalea Bushes, Pink Petal Carpets & Wildflower Patches | Golden-hour volumetric sunbeams, sunlit snowy stepped mountain with distant **Pagoda Shrine silhouette**, reflective sakura valley lake, soft curved 2-pixel **sakura petals** drifting naturally from real canopy branches |
| **Crimson Nether** | Wading **Lava Striders** (submerged in lava sea & 3D basalt basin), hopping **Baby Magma Cube** (with ash/spark dust bursts), cute **Animated Ghast** (5 rippling tentacles, glossy blinking eyes, rosy cheeks & `:o` mouth) | **Left:** Tall Crimson Cavern, Ceiling Glowstone, **Multi-Stream Flowing Lava Waterfalls** (molten chunks, splash crests, popping bubbles & basalt catch basin), Crimson Chest, Respawn Anchor, Crimson Sprouts & Wart Patch · **Right:** **Flickering Purple Ruined Portal Arch** (Crying Obsidian), **Stacked Gold Vault**, Brewing Stand, Soul Campfire, Warped Sprouts & Soul Torch | Distant hazy Basalt/Bastion horizon & molten heat-rays, **outward inverse-square radial light domes** (warm crimson-orange left + seamlessly overlapping Cyan Soul-Fire × Magenta Portal right) with dual-tone rising sparks |
| **Starlit End** | Friendly **Enderman holding a Grass Block**, fluttering cyan **Allay**, peeking purple **Shulker**, gliding distant **Dragon** silhouette | **Left:** **Distinct Purpur City Bastion & End Stone Brick Archway** (Purpur tile masonry, pilasters, magenta banner, End Rods), **Enlarged Sailing 2.5D Sky Ship**, Dragon Egg Shrine, Enchanting Table & Ender Chest · **Right:** **Wild End Stone Highlands**, **Obsidian Pillar + Caged Concentric Crystal**, **2-Tree Chorus Forest**, Void Gateway Portal & Amethyst Geodes | Rich **twilight-lavender Light Mode (`#e6dff2`)** & deep cosmic Dark Mode, 4-plane atmospheric depth with distant misty sky cities, volumetric violet cosmic rays, 44 twinkling square stars & rising cosmic particles |

---

## Technical Highlights

- **WCAG AA Verified**: Every Dark & Light preset meets `>= 4.5:1` body/primary contrast (`14.23–16.08:1` body, `5.09–8.68:1` primary) and includes full **Strong Contrast (`*Strong`)** overrides plus all **18 Prism syntax highlighting tokens**.
- **60 FPS Compositor-Only Animations**: Volumetric bloom, inverse-square radial light domes, and god-rays use layered `<radialGradient>` / `<linearGradient>` geometry animated strictly via `transform` and `opacity` — no per-frame CPU blur rasterization.
- **Zero Center-Thread Distraction**: All 8 Chat SVGs keep the central `55%` (`x: 362..1238` on a `1600×900` canvas) completely empty; when resizing narrower or opening side panels, `object-cover` crops the outer edges first so art never overlaps text.
- **Reduced Motion Friendly**: Honors `@media (prefers-reduced-motion: reduce)` across all 16 SVGs.

---

## Installation

Clone or download this repository into your global Antigravity plugins directory (`~/.gemini/config/plugins/`):

### Windows (PowerShell)
```powershell
git clone https://github.com/neiljrld/agy-voxel-biomes.git "$HOME\.gemini\config\plugins\voxel-biomes"
```

### macOS / Linux
```bash
git clone https://github.com/neiljrld/agy-voxel-biomes.git ~/.gemini/config/plugins/voxel-biomes
```

### Applying a Theme
1. Open **Customizations > Plugins > Voxel Biomes** in Antigravity (refresh or restart the app if it was just cloned).
2. Under **Themes**, click **Apply** on any of the 4 biome cards (**Overworld Sunset**, **Cherry Grove**, **Crimson Nether**, or **Starlit End**).
3. Toggle Dark / Light mode or Strong Contrast anytime under **Settings > Appearance** — each preset automatically switches to its paired Dark or Light theme!

---

## License & Disclaimer

Released under the [MIT License](LICENSE).

*NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT. All artwork, palettes, and SVG animations in this repository are original vector art (no extracted game assets or textures) inspired by voxel sandbox games.*
