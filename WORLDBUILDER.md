# World Builder

The World Builder is an in-browser 3D sandbox for editing a huge block world. Open it from the Home page or visit `/world-builder`.

## Getting started

1. Open **World Builder**.
2. Click the play overlay to start and capture the mouse.
3. Move and look around the world, then break or place blocks.
4. Use **Leave builder** in the top bar or **Exit to Home** on the start overlay to return Home.

The world is 32,768 blocks wide, 64 blocks high, and 32,768 blocks deep — about 1.07 billion columns. Terrain is generated procedurally from a seed and streamed in 16-block chunks around you, so only nearby chunks are held in memory. A new landscape is generated the first time a saved world is not available.

## Controls

| Input | Action |
| --- | --- |
| `W`, `A`, `S`, `D` | Move |
| Mouse | Look around |
| Space / Shift | Move up / down |
| Left click | Break the targeted block |
| Right click | Place the selected block |
| `1`–`9` or mouse wheel | Select a hotbar slot |
| `Tab` | Open or close inventory |
| `X` | Open or close the in-world script panel |
| `B` | Open the block shop |
| `Esc` | Release the mouse and close open panels |

Clicking the inventory, shop, script, or settings buttons opens its panel. Use the panel's close button to dismiss it.

## Inventory and shop

The inventory lets you put owned blocks into the selected hotbar slot. Breaking a block earns one coin. The shop uses coins to unlock additional blocks; coin totals, unlocked blocks, and hotbar slots are stored in this browser.

## World settings

The in-world Settings panel contains the sky, fog, field-of-view, and mouse-sensitivity controls. Changes are saved locally and shared with the Home page's browser settings.

## Export and import

The Settings panel contains two data options:

- **Export JSON** copies a JSON representation of the current world to the text box and attempts to copy it to the clipboard.
- **Import JSON** reads JSON pasted into that text box.
- **Download .bloxdschem** downloads the builder's world data with a `.bloxdschem` filename.
- **Import .bloxdschem** reads a selected `.bloxdschem` or JSON file.

The builder schematic payload is JSON containing:

```json
{
  "version": 2,
  "size": [32768, 64, 32768],
  "seed": 20240517,
  "palette": ["..."],
  "edits": { "0,0": { "1234": 3 } }
}
```

The `edits` object stores only the blocks that differ from the generated terrain, keyed by chunk (`x,z`) and then by the block's index inside that chunk. The importer checks the dimensions before applying the world. Dense payloads from older 24 × 16 × 24 builds are still accepted and placed at the origin.

> The `.bloxdschem` extension follows Bloxd's schematic filename convention. BloxdBuilder currently stores its own JSON world payload inside the file; this does not claim compatibility with every native Bloxd schematic encoding.

World data is saved in browser `localStorage` under `bloxd.world4d`. An older `bloxd.world3d` world is migrated once into the origin corner. Export a backup before importing another world.
