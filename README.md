# Pebble theme

A calm, Apple-like theme for Home Assistant, made for [Pebble Cards](https://github.com/Jannik99/pebble-cards). It also works well with the default cards.

<p align="center">
  <img src="docs/images/dashboard-light.png" alt="Pebble theme in light mode" width="49%">
  <img src="docs/images/dashboard-dark.png" alt="Pebble theme in dark mode" width="49%">
</p>

The file contains three themes:

| Theme           | Use it on                                                                                                     |
| --------------- | ------------------------------------------------------------------------------------------------------------- |
| **Pebble**      | Mac, iPhone and recent tablets. Translucent cards with blur over a soft gradient background, light and dark   |
| **Pebble Lite** | Older tablets (for example iPad 6) and slow devices. Solid cards, no blur, light and dark                     |
| **Pebble TV**   | TVs and monitors seen from a distance. Always dark, larger focus ring, no `color-mix()` for older TV browsers |

The old names **Glas** and **Glas Lite** are still included as aliases.

## Installation

### HACS

1. In HACS, search for **Pebble** and open it.
2. Install it, then run the action `frontend.reload_themes`.
3. Pick **Pebble**, **Pebble Lite** or **Pebble TV** in your user profile, or per dashboard view.

If Pebble does not show up in the search, add it as a custom repository: in HACS, open the menu (⋮) → **Custom repositories**, add `https://github.com/Jannik99/pebble-theme` with the type **Theme**, then continue with step 2.

HACS needs themes to be enabled in `configuration.yaml`:

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

### Manual

1. Copy [`themes/pebble.yaml`](themes/pebble.yaml) to `/config/themes/`.
2. Add the `frontend:` lines above to `configuration.yaml`, if they are not there yet.
3. Restart Home Assistant once, or run the action `frontend.reload_themes` if the `themes` folder was already included.
4. Pick a theme in your user profile, or per dashboard view.

## Variables

The theme sets the usual Home Assistant variables (`primary-color`, `card-background-color`, `ha-card-border-radius`, …) and the `pebble-*` variables that Pebble Cards read. All `pebble-*` variables are optional and described in [Theming Pebble Cards](https://github.com/Jannik99/pebble-cards/blob/main/docs/theming.md).

## Licence

MIT
