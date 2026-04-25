# Cyberdeck — Hermes Dashboard Theme

A brutalist cyberdeck theme for the Hermes Agent web dashboard. Void black + hot magenta + electric cyan with CRT scanlines and animated neon glow effects.

```
┌─ Cyberdeck ───────────────────────────────────────────────────────────┐
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
│ ░  CYBERDECK  │ Agent Monitor │ Skills │ Sessions │ Settings     │ ░ │
│ ░─────────────┼──────────────────────────────────────────────────────┤ ░ │
│ ░             │                                                       │ ░ │
│ ░ ● STAT      │  ┌─ Health Radar ───────────────────────────────┐   │ ░ │
│ ░ ● SESSIONS │  │      ╱╲        GATEWAY ●                   │   │ ░ │
│ ░ ● OPS      │  │    ╱ ●╲   SESSIONS ●─────                  │   │ ░ │
│ ░ ● NOTES    │  │   ╱────╲   HEALTH  95/100                   │   │ ░ │
│ ░             │  └──────────────────────────────────────────────┘   │ ░ │
│ ░             │  ┌─ Sessions ──────────────────────────────────┐   │ ░ │
│ ░             │  │ ● sess_abc  active   cli/gpt-4o   12 msgs  │   │ ░ │
│ ░             │  └──────────────────────────────────────────────┘   │ ░ │
│ ░─────────────┴──────────────────────────────────────────────────────┤ ░ │
│ ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░ │
│   #ff00ff  HOT MAGENTA  /  #00ffff  ELECTRIC CYAN  /  #03030a  VOID   │
└───────────────────────────────────────────────────────────────────────┘
```

## Color Palette

| Role | Hex | Usage |
|------|-----|-------|
| Background | `#03030a` | Deep void black with cold blue undertone |
| Primary | `#ff00ff` | Hot magenta — accent, active states |
| Accent | `#00ffff` | Electric cyan — borders, indicators |
| Success | `#00ff88` | Neon green — active/healthy |
| Warning | `#ffcc00` | Amber — warnings |
| Destructive | `#ff0044` | Hot red — errors |

## Key Visual Effects

**Perspective Grid Floor** — bottom 45% of the viewport renders a cyan grid with perspective transform, giving the cockpit a floor-level depth effect.

**CRT Scanlines** — subtle horizontal scanline overlay (4px pitch) on cockpit layout at z-index 9999.

**Neon Glow Animations:**
- `cyber-glow-pulse` — 2s ease-in-out on green active indicators
- `text-glitch` — 8s on headings for intermittent glitch flicker
- Card corner accent lines — gradient from transparent → cyan/magenta → transparent

**Angular Clip-Paths** — cards use `polygon(20px 0, 100% 0, 100% calc(100% - 20px), ...)` for top-left/bottom-right notched corners.

**Custom Neon Scrollbars** — gradient magenta→cyan thumb on translucent cyan track.

## Typography

- **Display/Headings:** Space Grotesk (300–700 weight) + Orbitron fallback
- **Body/UI:** Space Grotesk
- **Code/Mono:** JetBrains Mono

## Layout

- **Cockpit variant** — 260px left sidebar rail
- **Compact density** — maximum information density
- **Zero border-radius** — fully angular throughout

## Installation

```bash
# Copy theme YAML to your Hermes themes directory
cp cyberdeck.yaml ~/.hermes/dashboard-themes/

# Select "Cyberdeck" from the theme switcher
```

## Pairing with Agent Monitor

This theme is designed to pair with the **Agent Monitor** plugin for a full cyberdeck ops monitoring experience:

```bash
# Install both
cp cyberdeck.yaml ~/.hermes/dashboard-themes/
cp -r agent-monitor ~/.hermes/plugins/agent-monitor

# Select Cyberdeck theme, open Agent Monitor tab
```

## Theme Structure

```yaml
# cyberdeck.yaml — 9,045 bytes
name: cyberdeck
palette:      # 3-layer void system
typography:   # Space Grotesk + JetBrains Mono
layout:       # cockpit, compact, zero-radius
componentStyles:  # notched cards, sidebar glow, tab angular clips
colorOverrides:    # full neon palette
customCSS:     # ~5,320 bytes of effects (grid floor, scanlines, glitch)
```

## What Sets This Apart from Synthwave

| | Synthwave | Cyberdeck |
|--|-----------|-----------|
| Background | `#0d0221` (purple-black) | `#03030a` (cold void black) |
| Font | Orbitron-heavy | Space Grotesk (cleaner, more modern) |
| Glow style | Soft purple blur | Sharp hard-shadow neon |
| Grid | Retro grid overlay | Perspective grid floor |
| Tab feel | 80s nostalgia | Brutalist hacker ops |

## License

MIT — Nous Research / Hermes Agent
