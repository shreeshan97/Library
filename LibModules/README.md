# LibModules

KiCad library for RF and wireless modules.

## Contents

- `LibModules.kicad_sym` — symbols
- `LibModules.pretty/` — footprints
- `3dModels/` — STEP 3D models

## Usage

Add the symbol and footprint libraries to a project through KiCad's library
managers, using `LibModules` as the library nickname.

Footprints reference their 3D models as
`${KIPRJMOD}/LibModules/3dModels/<name>.step`, so the folder must live at
`<project>/LibModules/` or the model paths must be adjusted.

## License

MIT — see [../LICENSE](../LICENSE).
