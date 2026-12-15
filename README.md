# Carta Calda

A low-eye-strain **light** theme for [Obsidian](https://obsidian.md), pairing warm paper reading surfaces with a warm umber top bar and ribbon and calm slate-blue accents.

Created by **[Davide Riboli](https://davideriboli.net)** (personal website and newsletter on Substack).

![Carta Calda overview in Obsidian](screenshots/overview.png)

## Design & Palette

**Carta Calda** is designed for long reading and writing sessions without harsh pure-white glare:

- **Warm paper surfaces**: primary editor canvas in `#f8f5ef` (`--background-primary`) and alternating/callout surfaces in `#f4f1ea` (`--background-primary-alt`), complemented by soft parchment sidebars and status bar (`#ece8de` / `#e5e0d5`).
- **Warm umber chrome**: left ribbon and focused top tab bar in `#443f37` (`#544e45` when unfocused) with high-contrast light icons (`#ebe6dc` / `#ffffff`), framing the workspace seamlessly in harmony with the paper surfaces.
- **Slate blue default accent**: `#3d5a6c` for interactive accents, active sidebar items, focused borders, checkboxes, and graph nodes, paired with muted `#2c4e63` links and subdued semantic colors across callouts, tags, and code syntax (fully customizable via Obsidian's Accent color setting).
- **Readable typography**: uses `Atkinson Hyperlegible` for both UI and body text (`1.6` line height) and `IBM Plex Mono` for inline code and code blocks.

| Role | Color |
| --- | --- |
| Primary background | `#f8f5ef` |
| Alternate background | `#f4f1ea` |
| Secondary background / sidebar | `#ece8de` |
| Ribbon & focused title bar | `#443f37` |
| Unfocused title bar & ribbon | `#544e45` |
| Accent (default slate blue) | `#3d5a6c` |
| Body text | `#232323` |
| Muted text | `#636059` |
| Borders | `#cfc9bc` |

### Customizing the Accent Color

If you prefer a different accent color than the default slate blue (`#3d5a6c`), you can change it directly in Obsidian under **Settings → Appearance → Accent color**. Active sidebar items, links, tags, checkboxes, focus borders, blockquotes, text selections, and graph nodes automatically adapt to your chosen color (click the reset icon next to **Accent color** at any time to return to the theme default).

### Recommended Fonts

The stylesheet references locally installed fonts and falls back gracefully to system `sans-serif` and `monospace` if they are absent. For the intended typography, install:

- **[Atkinson Hyperlegible](https://fonts.google.com/specimen/Atkinson+Hyperlegible)** (interface and default reading/editing text)
- **[IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono)** (code blocks and monospace elements)
- **[Literata](https://fonts.google.com/specimen/Literata)** — recommended text font for vaults dedicated to long-form writing and reading (set it in **Settings → Appearance → Text font**)

## Installation

> **Note:** Carta Calda is a **Light** theme. Make sure **Settings → Appearance → Base color scheme** is set to **Light**.

### Via Community Themes (Recommended)

1. Open Obsidian **Settings → Appearance**.
2. Under **Themes**, click **Manage**.
3. Search for **Carta Calda**.
4. Click **Install and use**, and make sure **Base color scheme** is set to **Light**.

### Via BRAT (Beta Testing & Pre-Releases)

1. Install and enable the **BRAT** (Beta Reviewers Auto-update Tester) community plugin in Obsidian.
2. Open **Settings → BRAT → Add Beta Theme**.
3. Enter the repository URL:
   ```text
   https://github.com/davideriboli/Obsidian-Carta-Calda
   ```
4. Click **Add Theme**.
5. Open **Settings → Appearance**, set **Base color scheme** to **Light**, and select **Carta Calda** under **Themes**.

### Manual Installation

1. Download `manifest.json` and `theme.css` from this repository (or from the latest GitHub Release).
2. Inside your Obsidian vault, create the folder:
   ```text
   <your-vault>/.obsidian/themes/Carta Calda/
   ```
3. Copy `manifest.json` and `theme.css` into that folder.
4. In Obsidian, go to **Settings → Appearance**, click the reload icon next to **Themes**, set **Base color scheme** to **Light**, and select **Carta Calda**.

## Screenshots

All screenshots below were captured directly from Obsidian in **Light** mode at **16:9** aspect ratio using a sample Linux reference vault (`screenshot.png` in the repository root provides the `512×288` 16:9 thumbnail for the Obsidian Community Themes directory).

### Long-Form Reading & Outline

![Long-form reading with callouts, highlights, and right outline pane](screenshots/reading-prose.png)

### Text, Diagrams & Images

![Notes combining technical diagrams, photographs, and prose](screenshots/text-and-images.png)

### Tables & Syntax-Highlighted Code

![Striped Markdown tables and Bash code blocks in IBM Plex Mono](screenshots/code-and-tables.png)

### Split View & Graph View

![Split workspace pairing systemd notes and callouts with Graph View](screenshots/split-and-graph.png)

## Author

**Davide Riboli** — [https://davideriboli.net](https://davideriboli.net) (Substack)

## Acknowledgments

Special thanks to **Prof. Valentina Rachiele** for her keen eye and visual feedback—spotting the subtle bright 1 px border line separating the ribbon and top bar and helping refine their dark shade into a warmer, better-balanced tone in harmony with the paper surfaces.

## License

This theme is released under the [MIT License](LICENSE).
