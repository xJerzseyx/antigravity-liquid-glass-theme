<div align="center">
  <img src="assets/logo.svg" alt="Liquid Glass" width="96" height="96" />
  <h1>Liquid Glass — Almond Blossom</h1>
  <p>
    Apple-inspired <strong>Liquid Glass</strong> paired Dark &amp; Light theme plugin for <strong>Google Antigravity</strong>,<br/>
    harmonized with Vincent van Gogh's <em>Almond Blossom</em> (1890).
  </p>
</div>

---

## Highlights

- **Paired Dark & Light Modes** — shares the display label `Liquid Glass` and adapts automatically between nocturnal celadon-obsidian glass and warm porcelain-celadon glass.
- **Dual-Layer Optical Wallpapers**
  - **Home View**: crisp museum-grade painting fading gracefully into the background.
  - **Chat View**: optically frosted (soft depth-of-field blur + seamless radial vignette) variant so prose and code remain effortless to read while keeping real frosted-glass depth.
- **Color Harmony from the Painting** — UI surfaces, specular bevel hairlines, status colors, and all 18 syntax tokens are derived directly from *Almond Blossom*'s cerulean sky, sage stems, ivory petals, and blush buds.
- **Verified WCAG AA Contrast** — every body, primary control, status, and syntax token passes `>= 4.95:1` contrast in both modes.

---

## Preview

| Dark Mode (Home) | Light Mode (Home) |
| :---: | :---: |
| ![Dark Home](assets/almond-blossom-dark.jpg) | ![Light Home](assets/almond-blossom-light.jpg) |

| Dark Mode (Frosted Chat) | Light Mode (Frosted Chat) |
| :---: | :---: |
| ![Dark Chat](assets/almond-blossom-dark-chat.jpg) | ![Light Chat](assets/almond-blossom-light-chat.jpg) |

---

## Palette

| Role | Dark (`liquid-glass-dark`) | Light (`liquid-glass-light`) |
| :--- | :---: | :---: |
| Background | `#0B1317` | `#F3F6F4` |
| Foreground | `#EEF2EC` | `#152226` |
| Primary | `#2B7A88` | `#1F6875` |
| Code Foreground | `#8ED1DB` | `#1B5E6B` |
| Card Surface | `#14232BB3` | `#FCFDFCB8` |
| Card Specular Border | `#E6F4F238` | `#1B404626` |

---

## Install on Any Computer

### Windows (PowerShell)

```powershell
git clone https://github.com/xJerzseyx/antigravity-liquid-glass-theme.git "$env:USERPROFILE\.gemini\config\plugins\liquid-glass"
```

### macOS / Linux

```bash
git clone https://github.com/xJerzseyx/antigravity-liquid-glass-theme.git ~/.gemini/config/plugins/liquid-glass
```

Then open **Customizations → Plugins → Liquid Glass** in Antigravity and click **Apply** under **Themes** (or switch anytime via **Settings → Appearance → Preset**).

To update later, run `git pull` inside that folder.

---

## Structure

```text
liquid-glass/
├── plugin.json
├── README.md
├── themes/
│   ├── liquid-glass-dark.json
│   └── liquid-glass-light.json
└── assets/
    ├── logo.svg
    ├── almond-blossom-dark.jpg
    ├── almond-blossom-dark-chat.jpg
    ├── almond-blossom-light.jpg
    └── almond-blossom-light-chat.jpg
```

---

## Artwork Credit

*Almond Blossom* (1890) by Vincent van Gogh — public domain, sourced via [Wikimedia Commons (Google Art Project)](https://commons.wikimedia.org/wiki/File:Vincent_van_Gogh_-_Almond_blossom_-_Google_Art_Project.jpg). Nocturnal celadon grading and optically frosted chat variants created specifically for this theme.
