# ECP interface, BJT version (V2.3)

Interface board between a Honeywell/Ademco Vista ECP bus and an ESP32-C3 Super Mini.

**V2.3 has not been built or tested yet.** Only the design files have been checked. We recommend that you wait with ordering this board until it has been tested. If you build one anyway, check it carefully before you connect it to your panel.

![Board](pcb.png)

## Power

The board can power the ESP32 from the panel (12V to 5V) or from USB.

| Power from | JP1 shunt |
|---|---|
| Panel | Fitted |
| USB | **Removed** |

**Remove the JP1 shunt before plugging in a USB cable.** The 5V pin of the ESP32-C3 Super Mini is usually wired straight to USB 5V. D1 stops USB from feeding the converter (U2), but it does not stop the panel supply from reaching the USB port.

JP1 pin 1, marked **5V** on the board, is the 5V from the converter (about 4.7V after D1). It can be used as a 5V source for something else, with or without the shunt fitted. Pin 2, marked **ESP**, goes to the 5V pin of the ESP32. The supply can give up to 0.5A in total, including the ESP32, so keep the extra load small.

The panel and USB grounds are connected together. This board is not isolated.

Before fitting the ESP32 for the first time, fit the JP1 shunt, connect 12V and check for about 4.7V to 5V on its 5V pad.

## Connections

J1, from pin 1: yellow, green, red (12V), black (GND).

J2 is optional. It gives access to 3V3, RX, TX, MON and GND for use with another ESP board.

## ESPHome configuration

```yaml
  invert_mon: "false"
  invert_rx: "false"
  invert_tx: "true"
  input_mode_rx: INPUT
  input_mode_mon: INPUT

  # ESP32-C3 Super Mini
  rxpin: 5
  txpin: 6
  monitorpin: 7
```

The pins for other ESP boards are in the schematic.

## Schematic

[![Schematic](schematic.png)](schematic.pdf)

**Note:** Q3 reads the yellow line (RX) and Q4 reads the green line (MON). Q1 and Q2 send on the green line (TX), by switching it to 12V. The transistors invert the signals, so this board needs the `invert_` settings above and doesn't work with the default ones.

The power supply at the bottom makes 5V for the ESP32 from the red wire. JP1 connects it to the ESP32, see [Power](#power). J2 is crossed out because it is optional and not fitted.

## Parts

| Ref | Part |
|---|---|
| U1 | ESP32-C3 Super Mini |
| Q1, Q3, Q4 | 2N3904 |
| Q2 | 2N3906 |
| R1, R2, R5, R8, R9 | 10k |
| R3, R6 | 220k |
| R4, R7 | 47k |
| J1 | 4 position 5.08mm screw terminal |
| J2 | 5 pin 2.54mm header (optional) |
| F1 | Bel 0ZRE0025FF, 250mA hold resettable fuse |
| D1 | 1N5817 |
| D2 | P6KE18A (unidirectional, not P6KE18CA). Recommended. Protects against surges, and protects the supply if red and black are swapped, by tripping F1 |
| C1 | 10uF 35V electrolytic, 5mm diameter, 2mm lead spacing |
| C2 | 22uF 16V electrolytic, 5mm diameter, 2mm lead spacing |
| U2 | Recom R-78E5.0-0.5 |
| JP1 | 2 pin 2.54mm header with a shunt |

U2 alternatives:
- Recom R-78E5.0-1.0. It has the same pins and size. Keep F1 at 250mA, as the board does not need the extra current.
- Mornsun K7805-500R3, the through-hole version and not the SMD K7805JT. It needs C1 and C2 fitted, both low ESR, with C1 rated 50V.

Notes:
- R5 and R8 can be omitted if you set input_mode_rx and input_mode_mon to INPUT_PULLUP.
- Q1 to Q4 can be other common small signal transistors of the same type. The TO-92 pin order is E-B-C, check the datasheet.
- Resistor values can vary by about 10%. All 10k resistors can go down to 4.7k.
- R9 keeps TX low while the ESP32 starts or is being flashed. Without it, the board holds the green line at 12V during that time.

## Files

- `ecp_interface_bjt.kicad_pro`, `.kicad_sch`, `.kicad_pcb`: KiCad 10 project
- `schematic.pdf`, `schematic.png`: schematic
- `gerbers.zip`: gerber and drill files to send to a PCB manufacturer

## Changes in V2.3

- Added R9 (10k from TX to GND), so the board leaves the green line free while the ESP32 starts or is being flashed. **If you have a V2.2 board, solder a 10k resistor between the TX and GND holes of J2**
- Changed R6 to 220k and R7 to 47k, so the green input rejects more noise
- Added a ground plane on both sides, except around the WiFi antenna

## Changes in V2.2

- Added a 12V to 5V supply, so the ESP32 can be powered from the panel
- Marked the 5V and ESP pins of JP1
- Removed the 12V output terminal (J3)
