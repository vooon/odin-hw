# odin-hw drawing style (instructions for agents)

This repository holds the hardware for the Odin flight controller. It is drawn
in KiCad 10 and follows ЕСКД (the GOST Unified System for Design Documentation)
for schematics. This is the maintainer's deliberate choice. Do not "normalise"
anything to IEEE/ANSI or KiCad-default conventions.

## Naming

- Project: Odin. Hardware repo: `odin-hw`.
- First prototype board line: **Protos**. Spins are revisions of the same
  board: `protos-r1`, `protos-r2`, ...
- Protos has two cameras (one down, one front). Do not describe it as a
  single-camera board.

## What ЕСКД covers here

In scope:

- Sheet formats and title block (основная надпись) per ГОСТ 2.301 / 2.104,
  using a GOST drawing-sheet template.
- Graphic symbols (УГО) per the ГОСТ 2.7xx series.
- Reference designators per ГОСТ 2.710, with the project deviations listed
  below.

Out of scope:

- ЕСКД board drawings and assembly drawings (ГОСТ 2.417, 2.109). Fabrication
  uses Gerbers, BOM and placement files only.
- A full ЕСКД document set. A parts list (ПЭ3) is optional.

## Reference designators

| Prefix | Use |
|---|---|
| A | Ready-made modules (Wi-Fi) |
| DD | Digital ICs: SoC, flash/storage, and sensors whose interface is entirely digital (IMU on SPI/I2C, dToF) |
| DA | Analog ICs: PMIC, LDOs, DC-DC converters, ideal-diode controller, shunt/current-sense amplifier, ADC, DAC |
| VD | Diodes |
| HL | LEDs |
| VT | Transistors |
| ZQ | Crystals and resonators |
| XS | Sockets (USB-C, camera FPC, SD) |
| XP | Plugs / pin headers |
| XT | Solder pads, terminals |
| SB | Buttons |
| FU | Fuses |
| R, C, L | Resistors, capacitors, inductors |

Rules:

- **ZQ, not BQ, for crystals.** ГОСТ 2.710 formally says BQ; the project
  follows common practice. Do not "correct" it.
- **DD vs DA rule:** a part that senses or converts by itself and only talks
  over a digital bus is DD. A part whose job is an analog signal or a power
  rail on a pin is DA.
- Never use U, Q, D, J, Y, SW or other KiCad-default prefixes.
- Do not re-annotate existing sheets. Keep designators exactly as they are in
  every generated output (BOM, placement file, reports); the fab matches them
  as plain strings.

## Symbols

- Use the project's own symbol library. The reference prefix is set in each
  symbol, so annotation produces the right designators.
- Do not place symbols from the stock KiCad libraries or imported vendor
  libraries without redrawing them into the project library.
- Resistors are rectangles, never zigzags.
- ICs are plain rectangles with pin fields.
- When generating a new symbol (for example from a datasheet pin table), set
  the prefix from the table above and add it to the project library.

## Values

Resistors, capacitors and inductors: number and multiplier only, `100k`, `22u`, `6.8p`. No unit
letters; the symbol says what it is. Parts lists are matched by LCSC number, not by value.

## Sheet layout

The maintainer's preferences (2026-12-26). `power-input` is the example.

- Do not crowd the left edge of the sheet; the main circuit belongs towards the centre.
- Leave room between symbols: no label or value touches a neighbour.
- Ground symbols of neighbouring parts on one level; lengthen the wire if a part ends higher.
- Capacitors and diodes between a rail and ground sit about halfway, not right under the rail.
- In a resistor divider the tap goes at the midpoint between the two resistors.
- Once the maintainer has edited a sheet, change it in place. Never regenerate it from a
  script.

## Text

- All text on sheets, in fields and in documentation is in English.
- Designator prefixes stay Latin as listed above.

## Title block document number

ЕСКД designations have the form `АБВГ.XXXXXX.NNN` plus a document code
(`Э3` schematic, `ПЭ3` parts list). The format and the organisation code for
this project are **not decided yet**. Leave the field as it is; do not invent a
number, an organisation code or a classifier code.

## What agents should and should not do

Proposed working rules (confirm with the maintainer before relying on them):

- Do: review netlists against datasheets, run ERC/DRC and exports with
  `kicad-cli`, generate symbols for the project library, check part
  availability for JLCPCB assembly.
- Do not: place or rearrange symbols and wires on schematic sheets, or place
  and route the board, unless explicitly asked. Sheet layout is done by hand.
