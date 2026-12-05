# LibActive

A custom KiCad component library for active components: ICs, transistors,
diodes, LEDs, voltage regulators and ESD protection devices, together with
their footprints and 3D models.

- **Symbol library:** `LibActive.kicad_sym` (30 symbols)
- **Footprint library:** `LibActive.pretty/` (19 footprints)
- **3D models:** `3dModels/` (19 STEP models)

## Symbols

### ICs and regulators

| Symbol | Description | Footprint |
| --- | --- | --- |
| `ADuM121N` | Dual-channel digital isolator | `SOP-8` |
| `AMS1117-3.3` | 3.3 V linear regulator | `SOT-223` |
| `LM358DG4` | Dual 30 V, 700 kHz operational amplifier | `SOP-8` |
| `LMV321AUIDBVR` | Single 5.5 V, 1 MHz rail-to-rail op-amp | `SOT-23-5` |
| `SN74LVC1G125` | Single bus buffer gate, 3-state output | `SOT-23-5` |
| `STM32G0B1CBT6` | STM32 G0 microcontroller, 48-pin | `LQFP-48` |
| `STM32G431CBT6` | STM32 G4 Cortex-M4F, 170 MHz, 32 KB flash | `LQFP-48` |
| `TJA1462AT_0Z` | CAN SIC transceiver with standby mode | `SOP-8` |
| `TLV743P` | 300 mA low-dropout regulator (`TLV74333PDBVR`) | `SOT-23-5` |
| `XL1509-3.3` | 2 A, 150 kHz, 40 V buck DC-DC converter | `SOP-8` |

### Transistors

| Symbol | Description | Footprint |
| --- | --- | --- |
| `NMOS` | N-channel MOSFET, gate/drain/source | `SOT-23-3` |
| `PMOS` | P-channel MOSFET, drain/source/gate | `SOT-23-3` |
| `SS8050-G` | NPN transistor | `SOT-23-3` |

### Diodes and protection

| Symbol | Description | Footprint |
| --- | --- | --- |
| `General-Diode` | General purpose diode | `SMA` |
| `Schottky-Diode` | Schottky diode | `SMA` |
| `Zener-Diode` | Zener diode | `MMELF` |
| `MMELF` | Diode, filled shape | `MMELF` |
| `SOD-123` | Diode, filled shape | `SOD-123` |
| `PESD1CAN` | CAN bus ESD protection diode | `SOT-23-3` |
| `SRV05-4` | Uni-directional TVS diode array (Semtech SRV05-4.TCT) | `SOT-23-6` |
| `USBLC6-2SC6` | USB ESD protection device | `SOT-23-6` |

### LEDs

| Symbol | Description | Footprint |
| --- | --- | --- |
| `LED-0603-RED` | Red LED, 0603 | `LED-0603-RED` |
| `LED-0603-GREEN` | Green LED, 0603 | `LED-0603-GREEN` |
| `LED-0603-BLUE` | Blue LED, 0603 | `LED-0603-BLUE` |
| `LED-0603-YELLOW` | Yellow LED, 0603 | `LED-0603-YELLOW` |
| `LED-0805-RED` | Red LED, 0805 | `LED-0805-RED` |
| `LED-0805-GREEN` | Green LED, 0805 | `LED-0805-GREEN` |
| `LED-0805-BLUE` | Blue LED, 0805 | `LED-0805-BLUE` |
| `LED-0805-YELLOW` | Yellow LED, 0805 | `LED-0805-YELLOW` |
| `WS2812B-2020` | Intelligent addressable RGB LED | `WS2812B-2020` |

## Footprints

`LibActive.pretty/` contains:

- `LED-0603-{RED,GREEN,BLUE,YELLOW}`
- `LED-0805-{RED,GREEN,BLUE,YELLOW}`
- `WS2812B-2020`
- `LQFP-48`, `UFQFPN-48`
- `SOP-8`, `SOT-23-3`, `SOT-23-5`, `SOT-23-6`, `SOT-223`
- `SOD-123`, `SMA`, `MMELF`

`UFQFPN-48` is provided as a footprint but is not currently referenced by a
symbol.

## Installation

Add the libraries to your project's `sym-lib-table` and `fp-lib-table`, either
through *Preferences → Manage Symbol Libraries* / *Manage Footprint Libraries*
or by adding these entries (paths relative to the project root):

```
(sym_lib_table
  (lib (name "LibActive")(type "KiCad")(uri "${KIPRJMOD}/LibActive/LibActive.kicad_sym")(options "")(descr "Active component symbols"))
)
```

```
(fp_lib_table
  (lib (name "LibActive")(type "KiCad")(uri "${KIPRJMOD}/LibActive/LibActive.pretty")(options "")(descr "Active component footprints"))
)
```

For use in other projects, add the same entries with `uri` pointing at the
absolute paths of the files.

## 3D models

All footprints reference their 3D model as:

```
${KIPRJMOD}/LibActive/3dModels/<name>.step
```

This means the library folder must be placed at `<project>/LibActive/` for the
models to resolve. If you use the library elsewhere, adjust the model paths or
define a dedicated KiCad environment variable for the library location.

## License

MIT — see [../LICENSE](../LICENSE).
