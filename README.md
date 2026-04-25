# Cyberdeck — Hermes Dashboard Theme

A neon cyberpunk theme for the Hermes Agent web dashboard. Hot pink + electric cyan on deep void black, with CRT scanlines and animated glow effects.

![Theme Version](https://img.shields.io/badge/version-1.0.0-blue) ![Hermes](https://img.shields.io/badge/Hermes%20Dashboard-v2.0+-00d4aa)

## Screenshots

```
┌─ Cyberdeck Theme ───────────────────────────────────────┐
│ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ │
│ ▓ ┌──────────────────────────────────────────────────┐ ▓ │
│ ▓ │ CYBERDECK          Agent Monitor | Skills | +  │ ▓ │
│ ▓ ├────────┬─────────────────────────────────────────┤ ▓ │
│ ▓ │        │                                         │ ▓ │
│ ▓ │ ● STAT │  ┌─ System Status ─────────────────┐   │ ▓ │
│ ▓ │ ● USAGE│  │ ● GATEWAY ONLINE      v2.14.2   │   │ ▓ │
│ ▓ │ ● SESS │  │ ACTIVE: 3 sessions              │   │ ▓ │
│ ▓ │        │  └──────────────────────────────────┘   │ ▓ │
│ ▓ │        │  ┌─ Recent Sessions ──────────────┐   │ ▓ │
│ ▓ │        │  │ ● sess_abc123  cli/gpt-4o  12m  │   │ ▓ │
│ ▓ │        │  └──────────────────────────────────┘   │ ▓ │
│ ▓ └────────┴─────────────────────────────────────────┤ ▓ │
│ ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓ │
└────────────────────────────────────────────────────────┘
         Hot pink #ff00ff  /  Cyan #00ffff  /  Void black
```

## Features

**Color Palette:**
- Background: `#0a0a0f` (deep void black)
- Primary accent: `#ff00ff` (hot magenta)
- Secondary accent: `#00ffff` (electric cyan)
- Success: `#00ff88`
- Warning: `#ffcc00`
- Destructive: `#ff0044`

**Typography:**
- Display: Orbitron (400–900 weight)
- Mono: Share Tech Mono
- Letter-spacing: `0.05em` for that tech feel

**Layout:**
- `cockpit` variant — 260px left sidebar rail
- Compact density for maximum information density
- Zero border-radius (fully angular)

**Visual Effects:**
- CRT scanline overlay (subtle, on cockpit layout)
- Ambient radial glow (pink top-left, cyan bottom-right)
- Neon glow on cards via `box-shadow`
- Animated pulse on primary badges
- Custom cyan scrollbars
- Notched/angular card corners via `clip-path`

## Installation

```bash
# Copy theme YAML to your Hermes themes directory
cp cyberdeck.yaml ~/.hermes/dashboard-themes/

# Select "Cyberdeck" from the theme switcher in the dashboard
```

## Theme Structure

```yaml
# cyberdeck.yaml
name: cyberdeck
label: "Cyberdeck"

palette:
  background: "#0a0a0f"
  midground: "#f0f0ff"
  foreground:
    hex: "#ff00ff"
    alpha: 0.15
  warmGlow: "rgba(255, 0, 255, 0.15)"
  noiseOpacity: 0.4

typography:
  fontSans: '"Orbitron", "Eurostile", ...'
  fontMono: '"Share Tech Mono", ...'
  fontUrl: "https://fonts.googleapis.com/css2?family=Orbitron:wght@400;500;...&family=Share+Tech+Mono&display=swap"

layoutVariant: cockpit   # Sidebar rail reserved

colorOverrides:
  primary: "#ff00ff"
  accent: "#00ffff"
  ...
```

## Pairing with Agent Monitor Plugin

The Cyberdeck theme is designed to pair with the **Agent Monitor** plugin for a full monitoring cockpit experience. With both installed:

1. Select **Cyberdeck** from the theme switcher
2. Navigate to the **Agent Monitor** tab
3. Enjoy the full neon cyberpunk monitoring experience

See [`../agent-monitor/`](./agent-monitor/) for the paired plugin.

## Extending

The theme exposes these CSS custom property slots for plugins to read:

| Asset | CSS Variable | Purpose |
|-------|-------------|---------|
| Background | `--theme-asset-bg` | Page/header gradient |
| Hero | `--theme-asset-hero` | Sidebar hero image |
| Crest | `--theme-asset-crest` | Header-left slot crest |

```javascript
// In a plugin, read theme assets:
const hero = getComputedStyle(document.documentElement)
  .getPropertyValue("--theme-asset-hero").trim();
```

## License

MIT — Nous Research / Hermes Agent
