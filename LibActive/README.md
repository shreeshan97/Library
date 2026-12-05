# LibActive

KiCad library for active components: ICs, transistors, diodes, LEDs, voltage
regulators and ESD protection devices.

## Contents

- `LibActive.kicad_sym` — symbols
- `LibActive.pretty/` — footprints
- `3dModels/` — STEP 3D models

## Usage

Add the symbol and footprint libraries to a project through KiCad's library
managers, using `LibActive` as the library nickname.

Footprints reference their 3D models as
`${KIPRJMOD}/LibActive/3dModels/<name>.step`, so the folder must live at
`<project>/LibActive/` or the model paths must be adjusted.

## License

MIT — see [../LICENSE](../LICENSE).
