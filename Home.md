# Button Builder Wiki

Welcome to the **Button Builder** documentation! Button Builder is a visual design studio for Home Assistant dashboard cards. It gives you live-preview editors for three card types — no hand-written YAML required.

![Button Builder Interface](https://github.com/aspenrt78/button-builder/raw/main/assets/screenshot.png)

## The Three Builders

Button Builder adds **three separate panels** to your Home Assistant sidebar:

| Panel | Generates YAML for | Requires |
|-------|--------------------|----------|
| **Button Card Builder** | [custom:button-card](https://github.com/custom-cards/button-card) | button-card (via HACS) |
| **Bubble Card Builder** | [custom:bubble-card](https://github.com/Clooos/Bubble-Card) | Bubble Card (via HACS) |
| **Tile Card Builder** | Home Assistant's built-in Tile card | Nothing extra |

Each builder is purpose-built for its card type, with its own presets, options, and live preview.

## Quick Links

| Getting Started | Builders | Help |
|-----------------|----------|------|
| [[Installation]] | [[Configuration Options]] (button-card) | [[FAQ]] |
| [[Getting Started]] | [[Bubble Card Builder]] | [[Troubleshooting]] |
| [[Saving and Library]] | [[Tile Card Builder]] | [[Advanced Features]] |
| | [[Style Presets]] | |
| | [[Actions and Interactions]] | |

## Features

### Visual Designer
- **Real-time Preview** — see changes instantly as you configure
- **State Simulation** — preview how cards look in ON/OFF states
- **Mobile-friendly** — responsive layout with bottom-tab navigation on phones
- **Canvas Backgrounds** — preview against different dashboard backgrounds

### Save & Library System
- **Save your designs** with names, folders, and tags
- **Search and organize** your saved cards
- **Queue multiple cards** in one session and export together
- **Export All** — back up your entire library as a YAML file
- **Undo/Redo** — full history with Ctrl+Z / Ctrl+Y
- See [[Saving and Library]] for details

### Style System
- **100+ button-card presets** across 10 categories — Minimal, Glass, Neon, Gradient, Cyberpunk, Retro, Nature, Animated, and more
- **18 bubble-card presets** tailored to Bubble Card's design language
- **12 tile-card presets** for common entity setups
- **Save your own presets** — turn any design into a reusable custom preset
- **State-Based Presets** — different styling for ON/OFF states

### AI-Powered (Button Card Builder)
- **Magic Builder** — describe your button in plain English
- **Gemini Integration** — uses Google's Gemini AI (free API key, stored for the session only)

### Full Option Coverage
- **button-card**: every documented option — templates, custom fields, state styles, lock, confirmation, tooltips, animations, grid layouts, and more
- **bubble-card**: all 10 card types — Button, Separator, Pop-up, Cover, Media Player, Climate, Select, Calendar, Horizontal Buttons Stack, Empty Column — plus sub-buttons, styles, and modules
- **tile card**: all 37+ features with sub-option editors, all 6 action slots, grid layout options

### YAML Import & Export
- **Import** existing button-card, bubble-card, or tile card YAML to edit visually
- **Export** generated YAML with one click
- **Entity Browser** — browse and select your HA entities with live states

## Requirements

| Requirement | Version | Notes |
|-------------|---------|-------|
| Home Assistant | 2024.1+ | |
| HACS | Any | For easy installation |
| button-card | Latest | For the Button Card Builder output |
| Bubble Card | Latest | For the Bubble Card Builder output |
| Tile card | Built into HA | No install needed for the Tile Card Builder |
| Browser | Modern | Chrome, Firefox, Safari, Edge |

## Architecture

Button Builder consists of two parts:

1. **Home Assistant Integration** — registers the three sidebar panels and serves the app
2. **React Frontend** — the visual editor, running entirely in your browser

The frontend communicates with Home Assistant via WebSocket for entity data. It never modifies your HA configuration — you copy the generated YAML into your dashboard yourself.

## Links

- [GitHub Repository](https://github.com/aspenrt78/button-builder)
- [Report Issues](https://github.com/aspenrt78/button-builder/issues)
- [button-card Documentation](https://github.com/custom-cards/button-card)
- [Bubble Card Documentation](https://github.com/Clooos/Bubble-Card)
- [Home Assistant Community](https://community.home-assistant.io/)

## Version History

See the [Releases](https://github.com/aspenrt78/button-builder/releases) page for changelog and version history.
