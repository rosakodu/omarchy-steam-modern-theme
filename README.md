# Steam Modern

A dark, sleek Omarchy theme inspired by the modern Steam client UI (2024+) paired with classical moonlight marine oil paintings.

![Omarchy Theme](https://img.shields.io/badge/Omarchy-Theme-66C0F4?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)
![Kvantum](https://img.shields.io/badge/Kvantum-Nordic--Engine-2A475E?style=flat-square)

![Theme preview picture](preview.png)

---

## Inspiration

**Steam Modern** combines the atmospheric dark aesthetic of Valve's modern Steam client (deep navy `#171A21`, rich dark surfaces `#1B2838` / `#2A475E`, and electric blue accents `#66C0F4`) with classic 18th–19th century marine oil paintings by **J.M.W. Turner** and **Ivan Aivazovsky**.

All wallpaper artworks have been programmatically processed using custom Python algorithms:
1. **CRT & Print Effect**: Chromatic RGB channel displacement, subtle 25% scanlines, micro-grain texture, and light sepia tinting.
2. **Palette Color Remapping**: Luminance-based LUT color mapping into the Steam Modern dark palette.

---

## Gallery

### Artworks & Wallpapers

| Preview | Artwork | Artist & Year |
| ------- | ------- | ------------- |
| ![Bay of Naples at Moonlight Night (1842)](backgrounds/bay-of-naples-at-moonlight-night-1842.jpg) | *Bay of Naples at Moonlight Night* | Ivan Aivazovsky (1842) |
| ![Fishermen at Sea (1796)](backgrounds/fishermen-at-sea-1796.jpg) | *Fishermen at Sea* | J.M.W. Turner (1796) |
| ![Moonlight Night on Capri (1841)](backgrounds/moonlight-night-on-capri-1841.jpg) | *Moonlight Night on Capri* | Ivan Aivazovsky (1841) |

---

### Desktop Screenshots

| Desktop View | Description |
| ------------ | ----------- |
| ![Hyprland & Dolphin View](screenshot-1.png) | **Dolphin File Manager** styled with native `SteamModern` Kvantum theme (Nordic-engine architecture), Papirus-Dark icons, and active window border (`#66C0F4`). |
| ![Hyprland Desktop & hypr-dock](screenshot-2.png) | **Hyprland Workspace** with Google Chrome and Dolphin floating over **`hypr-dock`** (dark navy glass `#171A21` with `2px solid #66C0F4` electric blue border). |
| ![Terminal & Fastfetch](screenshot-3.png) | **Kitty Terminal** displaying cyan fastfetch logo, custom prompt, and Steam Modern color palette. |

---

## Color Palette

### Primary Surfaces & Backgrounds
* `Background` — `#171A21` ![](https://placehold.co/120x24/171A21/C7D5E0?text=%23171A21)
* `Surface / View` — `#1B2838` ![](https://placehold.co/120x24/1B2838/C7D5E0?text=%231B2838)
* `Deep Dark` — `#0E1621` ![](https://placehold.co/120x24/0E1621/C7D5E0?text=%230E1621)
* `Secondary Surface` — `#2A475E` ![](https://placehold.co/120x24/2A475E/FFFFFF?text=%232A475E)

### Accents & Highlights
* `Electric Blue Accent` — `#66C0F4` ![](https://placehold.co/120x24/66C0F4/171A21?text=%2366C0F4)
* `Teal Accent` — `#4ECDC4` ![](https://placehold.co/120x24/4ECDC4/171A21?text=%234ECDC4)
* `Brand Blue` — `#1A9FFF` ![](https://placehold.co/120x24/1A9FFF/FFFFFF?text=%231A9FFF)

### Text & Foreground
* `Primary Text` — `#C7D5E0` ![](https://placehold.co/120x24/C7D5E0/171A21?text=%23C7D5E0)
* `Bright White` — `#FFFFFF` ![](https://placehold.co/120x24/FFFFFF/171A21?text=%23FFFFFF)
* `Muted Text` — `#5C7A8C` ![](https://placehold.co/120x24/5C7A8C/FFFFFF?text=%235C7A8C)

---

## Component Features

- **Omarchy Native Engine**: Fully compatible with `colors.toml` template generation (`waybar`, `walker`, `mako`, `swayosd`, `btop`, `hyprland`).
- **Kvantum Theme (`kvantum/SteamModern/`)**:
  - Based on `Nordic` engine architecture for 100% bug-free KDE/Qt app rendering.
  - Native 9-patch frames, rounded corners, tab frames, and popup context menu styling.
- **KDE & Qt5/Qt6 Integration**: `SteamModern.colors` palette file with `[Colors:Menu]`, `[Colors:MenuItem]`, `[Colors:View]`, and `[Colors:Window]`.
- **GTK 3, GTK 4 & Libadwaita (`gtk.css`)**: `@define-color` rules overriding Adwaita dark mode colors (`window_bg_color`, `view_bg_color`, `accent_bg_color`, `popover_bg_color`).
- **`hypr-dock` Theme (`hypr-dock/steam-modern/`)**: Dark navy glass (`rgba(23, 26, 33, 0.90)`) with active Hyprland window border color (`2px solid #66C0F4`).
- **Terminals**: Native configs for Kitty, Foot, Alacritty, Ghostty.
- **App Themes**: Google Chrome / Chromium theme, VS Code, Vencord, Zellij, Neovim.

---

## Installation

### Method 1: Via Omarchy CLI
```bash
omarchy theme set steam-modern
```

### Method 2: Manual Installation
```bash
# 1. Clone or copy theme into your Omarchy themes folder
mkdir -p ~/.config/omarchy/themes/
git clone https://github.com/rosakodu/steam-modern.git ~/.config/omarchy/themes/steam-modern

# 2. Apply theme
omarchy theme set steam-modern
```

---

## License

MIT © Omarchy & Antigravity
