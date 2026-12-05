# LibPassive

A custom KiCad library for passive components: ceramic/tantalum/electrolytic
capacitors, inductors and resistors, together with their footprints and 3D
models.

- **Symbol library:** `LibPassive.kicad_sym` (18 symbols)
- **Footprint library:** `LibPassive.pretty/` (18 footprints)
- **3D models:** `3DModels/` (18 STEP models)

The values shown below are the symbols' default values; set the actual value
per component in the schematic.

## Symbols

### Capacitors

| Symbol | Description | Default | Footprint |
| --- | --- | --- | --- |
| `CAP-0402` | 0402 ceramic capacitor | 100 nF | `CAP-0402` |
| `CAP-0603` | 0603 ceramic capacitor | 100 nF | `CAP-0603` |
| `CAP-0805` | 0805 ceramic capacitor | 100 nF | `CAP-0805` |
| `CAP-1206` | 1206 ceramic capacitor | 100 nF | `CAP-1206` |
| `CAP-AEC-8MM` | Polarized capacitor, 8 mm can (aluminum electrolytic) | 100 µF | `CAP-AEC-8MM` |
| `CAP-TANTA` | Polarized tantalum capacitor, case A | 1 µF | `CAP-TANTA` |
| `CAP-TANTB` | Polarized tantalum capacitor, case B | 1 µF | `CAP-TANTB` |
| `CAP-TANTC` | Polarized tantalum capacitor, case C | 1 µF | `CAP-TANTC` |
| `CAP-TANTD` | Polarized tantalum capacitor, case D | 1 µF | `CAP-TANTD` |

### Inductors

| Symbol | Description | Default | Footprint |
| --- | --- | --- | --- |
| `IND-0402` | 0402 inductor | 100 µH | `IND-0402` |
| `IND-0603` | 0603 inductor | 100 µH | `IND-0603` |
| `IND-0805` | 0805 inductor | 100 µH | `IND-0805` |
| `IND-1206` | 1206 inductor | 100 µH | `IND-1206` |
| `IND-CDRH104R` | CDRH104R shielded power inductor | 100 µH | `IND-CDRH104R` |

### Resistors

| Symbol | Description | Default | Footprint |
| --- | --- | --- | --- |
| `RES-0402` | 0402 resistor | 1 kΩ | `RES-0402` |
| `RES-0603` | 0603 resistor | 1 kΩ | `RES-0603` |
| `RES-0805` | 0805 resistor | 1 kΩ | `RES-0805` |
| `RES-1206` | 1206 resistor | 1 kΩ | `RES-1206` |

## Footprints

`LibPassive.pretty/` contains one footprint per symbol:

- `CAP-0402`, `CAP-0603`, `CAP-0805`, `CAP-1206`
- `CAP-AEC-8MM`
- `CAP-TANTA`, `CAP-TANTB`, `CAP-TANTC`, `CAP-TANTD`
- `IND-0402`, `IND-0603`, `IND-0805`, `IND-1206`, `IND-CDRH104R`
- `RES-0402`, `RES-0603`, `RES-0805`, `RES-1206`

Each footprint has an associated 3D model in `3DModels/`.

## Installation

Add the libraries to your project's `sym-lib-table` and `fp-lib-table`, either
through *Preferences → Manage Symbol Libraries* / *Manage Footprint Libraries*
or by adding these entries (paths relative to the project root):

```
(sym_lib_table
  (lib (name "LibPassive")(type "KiCad")(uri "${KIPRJMOD}/LibPassive/LibPassive.kicad_sym")(options "")(descr "Passive component symbols"))
)
```

```
(fp_lib_table
  (lib (name "LibPassive")(type "KiCad")(uri "${KIPRJMOD}/LibPassive/LibPassive.pretty")(options "")(descr "Passive component footprints"))
)
```

For use in other projects, add the same entries with `uri` pointing at the
absolute paths of the files.

## 3D models

All footprints reference their 3D model as:

```
${KIPRJMOD}/LibPassive/3DModels/<name>.step
```

This means the library folder must be placed at `<project>/LibPassive/` for the
models to resolve. If you use the library elsewhere, adjust the model paths or
define a dedicated KiCad environment variable for the library location.

> Note: this library uses `3DModels/` (capital D), while the other libraries in
> this repository use `3dModels/`.

## License

MIT — see [../LICENSE](../LICENSE).
