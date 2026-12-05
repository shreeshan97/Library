# LibModules

A custom KiCad library for RF/wireless modules, with symbols, footprints and
3D models.

- **Symbol library:** `LibModules.kicad_sym` (2 symbols)
- **Footprint library:** `LibModules.pretty/` (2 footprints)
- **3D models:** `3dModels/` (2 STEP models)

## Symbols

| Symbol | Description | Footprint |
| --- | --- | --- |
| `ESP32-C6-MINI-1` | Espressif ESP32-C6-MINI-1 module (H4 variant) | `ESP32-C6-MINI-1-H4` |
| `ESP32-S3-WROOM-1` | Espressif ESP32-S3-WROOM-1 module | `ESP32-S3-WROOM-1` |

Both symbols carry the full part number as their value and are linked to the
matching footprint.

## Footprints

`LibModules.pretty/` contains:

- `ESP32-C6-MINI-1-H4`
- `ESP32-S3-WROOM-1`

Each footprint has an associated 3D model in `3dModels/`.

## Installation

Add the libraries to your project's `sym-lib-table` and `fp-lib-table`, either
through *Preferences → Manage Symbol Libraries* / *Manage Footprint Libraries*
or by adding these entries (paths relative to the project root):

```
(sym_lib_table
  (lib (name "LibModules")(type "KiCad")(uri "${KIPRJMOD}/LibModules/LibModules.kicad_sym")(options "")(descr "Module symbols"))
)
```

```
(fp_lib_table
  (lib (name "LibModules")(type "KiCad")(uri "${KIPRJMOD}/LibModules/LibModules.pretty")(options "")(descr "Module footprints"))
)
```

For use in other projects, add the same entries with `uri` pointing at the
absolute paths of the files.

## 3D models

All footprints reference their 3D model as:

```
${KIPRJMOD}/LibModules/3dModels/<name>.step
```

This means the library folder must be placed at `<project>/LibModules/` for the
models to resolve. If you use the library elsewhere, adjust the model paths or
define a dedicated KiCad environment variable for the library location.

## License

MIT — see [../LICENSE](../LICENSE).
