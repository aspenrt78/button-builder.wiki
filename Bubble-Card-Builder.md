# Bubble Card Builder

The Bubble Card Builder is a dedicated visual editor for [Bubble Card](https://github.com/Clooos/Bubble-Card) by Clooos — a popular, minimalist card collection for Home Assistant.

> **Prerequisite:** Bubble Card must be installed via HACS (Frontend section) for the generated YAML to work on your dashboard. The builder shows a warning banner if it can't detect Bubble Card in your installation.

## Opening the Builder

After installing Button Builder, click **Bubble Card Builder** in your Home Assistant sidebar.

## Supported Card Types

All 10 Bubble Card types are supported, selectable from the dropdown at the top of the config panel:

| Card Type | Purpose |
|-----------|---------|
| **Button** | Versatile button with switch, slider, state, or name modes |
| **Separator** | Divider for organizing dashboard sections |
| **Pop-up** | Converts a vertical stack into a pop-up overlay |
| **Cover** | Control blinds, shutters, and other cover entities |
| **Media Player** | Playback controls, volume, source and sound mode lists |
| **Climate** | Thermostat control with HVAC/preset/fan/swing mode lists |
| **Select** | Dropdown menu for input_select entities |
| **Calendar** | Display calendar events |
| **Horizontal Buttons Stack** | Scrollable footer buttons for navigation |
| **Empty Column** | Fill empty space in horizontal stacks |

### Button Sub-Types

The Button card type has four modes:

- **Switch** — toggle entities on/off, background changes with state
- **Slider** — control brightness, volume, or other ranges
- **State** — display sensor info, opens more-info on press
- **Name/Text** — display text without an entity, with custom actions

## Key Features

### Sub-Buttons
Add up to multiple sub-buttons to any card — small icon buttons on the right side with their own entities, icons, and tap actions.

### Visual Effects
Badges, icon sizing, name weight, glow effects, background gradients, and footer text are configured visually and compiled into Bubble Card's `styles` option as CSS — so the generated YAML stays valid.

### Actions
Configure tap, hold, and double-tap actions, including service calls with targets and data, navigation, URLs, and more.

### Presets
18 ready-made presets tailored to Bubble Card's design language. Apply one as a starting point, then customize.

### YAML Import
Paste existing bubble-card YAML into the import dialog to load it into the editor for visual editing.

### Save & Library
The full [[Saving and Library]] system is available: save designs with folders and tags, queue multiple cards, undo/redo, and export backups.

## Workflow

1. Pick a **card type** from the dropdown
2. Select an **entity**
3. Configure options in the left panel — changes appear live in the preview
4. Optionally apply a **preset** from the right panel
5. Copy the generated YAML and paste it into your dashboard

## Tips

- The preview simulates entity states — use the state toggle to check both ON and OFF appearances
- Pop-up cards require a `hash` value (e.g., `#my-popup`) and must be the first card in a vertical stack
- For Horizontal Buttons Stack, each button needs a link (hash) to a pop-up or view
