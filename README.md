# Dracula Christmas — Antigravity UI Theme

A moody **Dracula-inspired dark winter Christmas** theme plugin for Google Antigravity, featuring serene icy snowfall, frosted window crystals, a thin moonlit powder-snow ground, and a photorealistic Santa-hat snowman strolling gently above the composer.

一款为 Antigravity 打造的 **Dracula 深黑冬日圣诞** 主题插件：纯净冰雪夜空、冰窗霜花、五层自然风雪动画、底部实体月光积雪，以及在输入框雪线上慢步踱步的写实圣诞帽小雪人。

---

## Preview / 效果预览

### Chat View / 对话页
![Dracula Christmas Chat Preview](docs/preview-chat.png)

### Home View / 首页
![Dracula Christmas Home Preview](docs/preview-home.png)

---

## Features / 主题特色

- **Dracula Midnight Palette + Glacial Frost Accents** — Deep obsidian-purple background (`#1e1f29`), dark sidebar (`#171821`), chilled ice-rimmed cards (`#232738` + `#a8dcff5c`), berry-red primary controls (`#c93b52`), and Dracula-harmonized syntax highlighting (all WCAG AA contrast verified).
- **5-Layer Realistic Animated Snowfall** — Pure CSS-animated SVG snow with wind-gust trajectories, feathered radial flakes, rotating 6-point ice crystals, and soft foreground bokeh parallax (respects `prefers-reduced-motion`).
- **Frosted Window & Moonlit Snow Ground** — Curved fractal windowpane frost-fern crystals, subtle top icicles, and a thin, opaque powder-snow layer along the bottom of the chat view.
- **Strolling Santa-Hat Snowman** — A 3D-textured miniature real-snow snowman wearing a red velvet Santa hat and knitted scarf, strolling slowly back and forth along the composer's snow-line with gentle waddling and smooth turnarounds.
- **Self-Contained & Offline** — All assets are bundled directly inside the plugin (~560 KB total) with zero external network dependencies.

---

## Installation / 安装方式

### Option 1: Install via Antigravity CLI (Recommended / 推荐)

```bash
agy plugin install https://github.com/Jaylenne/dracula-christmas
```

### Option 2: Manual Install from Release / Zip (手动安装)

1. Download or unzip the `dracula-christmas` folder into your global Antigravity plugins directory:
   - **Windows:** `%USERPROFILE%\.gemini\config\plugins\dracula-christmas`
   - **macOS / Linux:** `~/.gemini/config/plugins/dracula-christmas`
2. Or install locally via CLI:
   ```bash
   agy plugin install ./dracula-christmas
   ```

### Apply the Theme / 启用主题

1. Open **Antigravity → Settings → Appearance → Preset** and select **Dracula Christmas** (or open **Plugins / Customizations → Dracula Christmas → Themes → Apply**).
2. Open **New chat** or any conversation to enjoy the winter snowfall and strolling snowman.

---

## Terminal & Antigravity CLI Support / 终端与 CLI 适配

### Antigravity CLI (`agy`)

Inside an `agy` session, import the native CLI color scheme in one command:

```text
/theme import https://github.com/Jaylenne/dracula-christmas/blob/main/extras/antigravity-cli/dracula-christmas.json
```

Or copy `extras/antigravity-cli/dracula-christmas.json` into `~/.gemini/antigravity-cli/themes/` and switch with `/theme Dracula Christmas`.

### Windows Terminal

1. Add the scheme from `extras/windows-terminal/dracula-christmas.json` to `schemes` in Windows Terminal `settings.json`.
2. Optional snowy background: set `backgroundImage` to `extras/terminal-bg.png` (`backgroundImageOpacity: 0.48`, `backgroundImageStretchMode: "uniformToFill"`, `backgroundImageAlignment: "bottomRight"`).

### macOS iTerm2

1. Download `extras/iterm2/Dracula-Christmas.itermcolors` and double-click to import into iTerm2 (**Settings → Profiles → Colors → Color Presets… → Dracula-Christmas**).
2. Optional snowy background: in **Settings → Profiles → Window → Background Image**, select `extras/terminal-bg.png` (Scale to Fill, Blending ~`35–45%`).

---

## Structure / 目录结构

```text
dracula-christmas/
├── plugin.json
├── README.md
├── themes/
│   └── dracula-christmas.json
└── assets/
    ├── logo.svg
    ├── home-snow.svg
    ├── chat-snow.svg
    └── chat-column-snowman.svg
```

## License

MIT
