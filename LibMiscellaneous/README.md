# LibMiscellaneous

KiCad library for miscellaneous components: solder jumpers, test pads,
switches, crystals and a DC/DC converter.

## Contents

- `LibMiscellaneous.kicad_sym` — symbols
- `LibMiscellaneous.pretty/` — footprints
- `3dModels/` — STEP 3D models

## Usage

Add the symbol and footprint libraries to a project through KiCad's library
managers, using `LibMiscellaneous` as the library nickname.

Footprints reference their 3D models as
`${KIPRJMOD}/LibMiscellaneous/3dModels/<name>.step`, so the folder must live at
`<project>/LibMiscellaneous/` or the model paths must be adjusted.

## License

MIT — see [../LICENSE](../LICENSE).
