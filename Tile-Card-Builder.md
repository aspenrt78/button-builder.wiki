# Tile Card Builder

The Tile Card Builder is a visual editor for Home Assistant's **built-in Tile card** — the modern card type used throughout HA's default dashboards.

> **No custom cards required!** Unlike the other two builders, the Tile card is part of Home Assistant itself, so the generated YAML works on any dashboard out of the box.

## Opening the Builder

Click **Tile Card Builder** in your Home Assistant sidebar (added in v2.4.0).

## What You Can Configure

### Basics
- Entity, name override, icon, color (HA theme colors or custom hex)
- State content: state, last changed, last updated, or entity attributes
- Vertical layout, hidden states, interaction toggles

### Actions
All 6 action slots are supported:

- **Tap / Hold / Double-tap** actions
- **Icon tap / Icon hold / Icon double-tap** actions

Each slot supports toggle, more-info, navigate (with optional replace), URL, perform-action (service calls with entity/device/area targets and JSON data), assist (with pipeline selection), and none — plus confirmation dialogs.

### Features

The Tile card's killer feature is its **features** system — interactive controls embedded in the card. The builder supports all 37+ feature types, grouped by domain:

| Domain | Features |
|--------|----------|
| Alarm | Alarm modes |
| Climate | HVAC modes, preset modes, fan modes, swing modes (+ horizontal), target temperature |
| Cover | Open/close, position, tilt, tilt position |
| Fan | Speed, direction, oscillate, preset modes |
| Humidifier | Target humidity, modes |
| Light | Brightness, color temperature |
| Lock | Commands, open door |
| Media Player | Playback controls, volume slider, sound mode, source |
| Vacuum | Commands, favorites |
| Water Heater | Operation modes |
| Other | Counter actions, date set, numeric input, select options, target selector, toggle, update actions, weather forecasts (temperature/precipitation), and more |

Parameterized features have full editors — pick which HVAC modes to show, set slider styles, choose commands, etc. Features can be reordered with up/down controls.

### Grid Layout
Control how the card sizes in HA's sections view: rows, columns, or full-width.

## Presets

12 ready-made presets across 6 categories give you quick starting points for common tile setups (lights, climate, media, covers, and more).

## YAML Import

Paste existing tile card YAML to load it into the editor — handy for tweaking cards you already have.

## Save & Library

The full [[Saving and Library]] system works here too: save designs with folders and tags, undo/redo with Ctrl+Z, autosave, and YAML backups.

## Workflow

1. Select an **entity** — the card adapts to its domain
2. Configure appearance and actions in the left panel
3. Add **features** appropriate to your entity's domain
4. Copy the generated YAML into your dashboard (the Tile card works in both masonry and sections views)
