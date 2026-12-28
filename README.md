# odin-hw

Hardware of the [Odin](https://odin-fc.dev) flight controller, drawn in
KiCad 10 to ЕСКД (GOST) schematic conventions.

| Path | What |
| --- | --- |
| `protos-r1/` | First prototype board, revision 1. Open `protos-r1.kicad_pro` |
| `lib/odin.kicad_sym` | Project symbol library |
| `lib/gost_landscape.kicad_wks` | Drawing sheet, a copy of the one KiCad ships |
| `docs/protos-r1.md` | Design notes: requirements, reference designs, pin plan, open decisions |
| `docs/protos-r1-testing.md` | Test plan for the first boards: power-up, console, parts one by one |
| `docs/cameras.md` | Camera modules: pinouts, checks, port choice |
| `docs/camera-kit.md` | Camera test kit: small boards to connect other cameras |
| `docs/sg2002-pins.md` | SG2002 QFN-88 pin table |
| `docs/drawing-style.md` | Drawing rules: designators, symbols, text |

**Stage: board layout.** The schematic is finished: page 1 is the block diagram, and each block opens its
page. No board file yet.

```sh
mkdir -p out
kicad-cli sch erc -o out/erc.txt protos-r1/protos-r1.kicad_sch
kicad-cli sch export pdf -o out/protos-r1.pdf protos-r1/protos-r1.kicad_sch
```

## Licence

Copyright 2026 Vladimir Ermakov.

This source describes Open Hardware and is licensed under the CERN-OHL-W v2,
SPDX `CERN-OHL-W-2.0`. You may redistribute and modify it and make products using it under
the terms of the CERN-OHL-W v2 (see `LICENSE`). It is distributed WITHOUT ANY
EXPRESS OR IMPLIED WARRANTY, INCLUDING OF MERCHANTABILITY, SATISFACTORY
QUALITY AND FITNESS FOR A PARTICULAR PURPOSE.

`lib/gost_landscape.kicad_wks` is copied from KiCad and keeps KiCad's own
licence for its templates.

Please also read `ETHICAL_USE.md`: a request from the author, not a licence
condition.
