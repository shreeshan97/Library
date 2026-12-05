# LibPassive

KiCad library for passive components: capacitors, inductors and resistors.

## Contents

- `LibPassive.kicad_sym` — symbols
- `LibPassive.pretty/` — footprints
- `3DModels/` — STEP 3D models

## Usage

Add the symbol and footprint libraries to a project through KiCad's library
managers, using `LibPassive` as the library nickname.

Footprints reference their 3D models as
`${KIPRJMOD}/LibPassive/3DModels/<name>.step`, so the folder must live at
`<project>/LibPassive/` or the model paths must be adjusted.

> Note: this library uses `3DModels/` (capital D); the other libraries use
> `3dModels/`.

## License

MIT — see [../LICENSE](../LICENSE).
