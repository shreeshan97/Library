# LibMiscellaneous

A custom KiCad library for miscellaneous components: solder jumpers, test
pads, switches, a crystal and a DC/DC converter, together with their
footprints and 3D models.

- **Symbol library:** `LibMiscellaneous.kicad_sym` (10 symbols)
- **Footprint library:** `LibMiscellaneous.pretty/` (11 footprints)
- **3D models:** `3dModels/` (6 STEP models)

## Symbols

| Symbol | Description | Footprint |
| --- | --- | --- |
| `2PAD-JUMPER` | 2-pad solder jumper | `2PAD-JUMPER` |
| `3PAD-JUMPER` | 3-pad solder jumper | `3PAD-JUMPER` |
| `B0505S-1WR3` | Isolated 1 W DC/DC converter (5 V to 5 V), right-angle | `B_S-1WR3-RA` |
| `SK12D07VG4` | SPDT slide switch | `SK12D07VG4` |
| `SMD-PADC-2.5MM` | SMD test/solder pad, 2.5 mm | `SMD-PADC-2.5MM` |
| `SW-TACT-342` | Tactile switch, 3 × 4 × 2 mm, 2 pads | `SW-TACT-342` |
| `SWS030-020V22SSA` | Momentary switch, DPDT | `SWS030-020v22SSA` |
| `SWT-6X6X5-RA` | Tactile switch, 6 × 6 mm, right-angle mount | `SWT-6X6X5-RA` |
| `TH-PADC-1.5MM` | Through-hole test/solder pad, 1.5 mm | `TH-PADC-1.5MM` |
| `XTAL-3225` | Crystal, 3225 package | `XTAL-3225` |

## Footprints

`LibMiscellaneous.pretty/` contains:

- `2PAD-JUMPER`, `3PAD-JUMPER`
- `SMD-PADC-2.5MM`, `TH-PADC-1.5MM`, `TH-PADC-1.5MM_1`
- `SW-TACT-342`, `SWT-6X6X5-RA`, `SWS030-020v22SSA`, `SK12D07VG4`
- `B_S-1WR3-RA`
- `XTAL-3225`

`TH-PADC-1.5MM_1` is an alternate pad footprint and is not currently referenced
by a symbol. The jumper and pad footprints have no associated 3D model.

## Installation

Add the libraries to your project's `sym-lib-table` and `fp-lib-table`, either
through *Preferences → Manage Symbol Libraries* / *Manage Footprint Libraries*
or by adding these entries (paths relative to the project root):

```
(sym_lib_table
  (lib (name "LibMiscellaneous")(type "KiCad")(uri "${KIPRJMOD}/LibMiscellaneous/LibMiscellaneous.kicad_sym")(options "")(descr "Miscellaneous symbols"))
)
```

```
(fp_lib_table
  (lib (name "LibMiscellaneous")(type "KiCad")(uri "${KIPRJMOD}/LibMiscellaneous/LibMiscellaneous.pretty")(options "")(descr "Miscellaneous footprints"))
)
```

For use in other projects, add the same entries with `uri` pointing at the
absolute paths of the files.

## 3D models

All footprints reference their 3D model as:

```
${KIPRJMOD}/LibMiscellaneous/3dModels/<name>.step
```

This means the library folder must be placed at `<project>/LibMiscellaneous/`
for the models to resolve. If you use the library elsewhere, adjust the model
paths or define a dedicated KiCad environment variable for the library
location.

## License

MIT — see [../LICENSE](../LICENSE).
