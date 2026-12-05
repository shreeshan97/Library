# LibConnectors

KiCad library for connectors: D-Sub, pin headers, JST XH/PH, USB-C and jacks.

## Contents

- `LibConnectors.kicad_sym` — symbols
- `LibConnectors.pretty/` — footprints
- `3dModels/` — STEP 3D models

## Usage

Add the symbol and footprint libraries to a project through KiCad's library
managers, using `LibConnectors` as the library nickname.

Footprints reference their 3D models as
`${KIPRJMOD}/LibConnectors/3dModels/<name>.step`, so the folder must live at
`<project>/LibConnectors/` or the model paths must be adjusted.

## License

MIT — see [../LICENSE](../LICENSE).
