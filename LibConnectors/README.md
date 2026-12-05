# LibConnectors

A custom KiCad library for connectors: D-Sub, pin headers, JST XH/PH,
USB-C, audio/DC jacks and related through-hole and SMD parts, together with
their footprints and 3D models.

- **Symbol library:** `LibConnectors.kicad_sym` (30 symbols)
- **Footprint library:** `LibConnectors.pretty/` (34 footprints)
- **3D models:** `3dModels/` (33 STEP models)

## Symbols

### D-Sub

| Symbol | Description | Footprint |
| --- | --- | --- |
| `DSUB-09-RA` | 9-position D-Sub plug, male pins, right-angle | `DSUB-09-RA` |

### Pin headers

Single-row, 100 mil (2.54 mm) pitch, through-hole headers.

| Symbol | Positions | Footprint |
| --- | --- | --- |
| `HEADER-1R-01P-100-UM-TH` | 1 | `HEADER-1R-01P-100-UM-TH` |
| `HEADER-1R-02P-100-UM-TH` | 2 | `HEADER-1R-02P-100-UM-TH` |
| `HEADER-1R-03P-100-UM-TH` | 3 | `HEADER-1R-03P-100-UM-TH` |
| `HEADER-1R-04P-100-UM-TH` | 4 | `HEADER-1R-04P-100-UM-TH` |
| `HEADER-1R-05P-100-UM-TH` | 5 | `HEADER-1R-05P-100-UM-TH` |
| `HEADER-1R-06P-100-UM-TH` | 6 | `HEADER-1R-06P-100-UM-TH` |
| `HEADER-1R-08P-100-UM-TH` | 8 | `HEADER-1R-08P-100-UM-TH` |
| `HEADER-1R-10P-100-UM-TH` | 10 | `HEADER-1R-10P-100-UM-TH` |
| `HEADER-1R-12P-100-UM-TH` | 12 | `HEADER-1R-12P-100-UM-TH` |
| `HEADER-1R-20P-100-UM-TH` | 20 | `HEADER-1R-20P-100-UM-TH` |
| `HEADER-1R-40P-100-UM-TH` | 40 | `HEADER-1R-40P-100-UM-TH` |

### JST XH

`HTH` = horizontal through-hole, `VTH` = vertical through-hole.

| Symbol | Positions | Footprint |
| --- | --- | --- |
| `JST-XH-02P-HTH` | 2 | `JST-XH-02P-HTH` |
| `JST-XH-02P-VTH` | 2 | `JST-XH-02P-VTH` |
| `JST-XH-03P-HTH` | 3 | `JST-XH-03P-HTH` |
| `JST-XH-03P-VTH` | 3 | `JST-XH-03P-VTH` |
| `JST-XH-04P-HTH` | 4 | `JST-XH-04P-HTH` |
| `JST-XH-04P-VTH` | 4 | `JST-XH-04P-VTH` |
| `JST-XH-05P-HTH` | 5 | `JST-XH-05P-HTH` |
| `JST-XH-05P-VTH` | 5 | `JST-XH-05P-VTH` |
| `JST-XH-06P-HTH` | 6 | `JST-XH-06P-HTH` |
| `JST-XH-06P-VTH` | 6 | `JST-XH-06P-VTH` |
| `JST-XH-08P-HTH` | 8 | `JST-XH-08P-HTH` |
| `JST-XH-08P-VTH` | 8 | `JST-XH-08P-VTH` |
| `JST-XH-10P-HTH` | 10 | `JST-XH-10P-HTH` |
| `JST-XH-10P-VTH` | 10 | `JST-XH-10P-VTH` |
| `JST-XH-12P-VTH` | 12 | `JST-XH-12P-VTH` |

### Other connectors

| Symbol | Description | Footprint |
| --- | --- | --- |
| `OPEN-1R-06P-100` | Open single-row 6-pin, 100 mil header | `OPEN-1R-06P-100` |
| `PJ-002AH` | PJ-002AH jack | `PJ-002AH` |
| `USBC-H` | USB-C connector | `USBC-16P` |

## Footprints

`LibConnectors.pretty/` contains:

- `DSUB-09-RA`
- `HEADER-1R-{01,02,03,04,05,06,08,10,12,20,40}P-100-UM-TH`
- `JST-XH-{02,03,04,05,06,08,10}P-{HTH,VTH}`
- `JST-XH-12P-VTH`
- `JST-XH-06P-HSMD`
- `JST-PH-06P-{HSMD,VSMD}`
- `OPEN-1R-06P-100`
- `P75-E2-06P`
- `PJ-002AH`
- `USBC-16P`

The following footprints are provided but are not currently referenced by a
symbol:

- `JST-PH-06P-HSMD`
- `JST-PH-06P-VSMD`
- `JST-XH-06P-HSMD`
- `P75-E2-06P`

## Installation

Add the libraries to your project's `sym-lib-table` and `fp-lib-table`, either
through *Preferences → Manage Symbol Libraries* / *Manage Footprint Libraries*
or by adding these entries (paths relative to the project root):

```
(sym_lib_table
  (lib (name "LibConnectors")(type "KiCad")(uri "${KIPRJMOD}/LibConnectors/LibConnectors.kicad_sym")(options "")(descr "Connector symbols"))
)
```

```
(fp_lib_table
  (lib (name "LibConnectors")(type "KiCad")(uri "${KIPRJMOD}/LibConnectors/LibConnectors.pretty")(options "")(descr "Connector footprints"))
)
```

For use in other projects, add the same entries with `uri` pointing at the
absolute paths of the files.

## 3D models

All footprints reference their 3D model as:

```
${KIPRJMOD}/LibConnectors/3dModels/<name>.step
```

This means the library folder must be placed at `<project>/LibConnectors/` for
the models to resolve. If you use the library elsewhere, adjust the model paths
or define a dedicated KiCad environment variable for the library location.

## License

MIT — see [../LICENSE](../LICENSE).
