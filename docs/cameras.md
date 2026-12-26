# Camera modules and their pinouts

Labels as in [protos-r1.md](protos-r1.md). **Decided (owner, 2026-12-26):** the
modules we design for are the two below, each on its own connector.

**The pinouts are supposed, not proven:** all come from sellers' drawings (Read);
nothing was measured or powered. The SC2336 module is expected about February 2027,
after the first boards are ordered.

| | Down (flow) | Forward (FPV) |
| --- | --- | --- |
| Sensor | OV9281, mono, global shutter | SC2336, colour, rolling shutter |
| Module | On hand, marked `DC-5CM-9281-3463V1` | Two ordered 2026-12-26, see the SC2336 notes |
| Port | 2-lane | 1-lane, lane 0 only |
| Mode | 1280x800 | 1080p30 (Sophgo driver `sms_sc2336_1L`, not tried) |
| Driver for our SoC | None, to be ported | Exists |
| Flex | 24 contacts, 0.5 mm, 12.5 mm wide, 0.3 mm thick, 50 mm long | Same |
| Contact side | Away from the lens | Away from the lens |
| Head | 8 x 8 mm | 10 x 10 mm, about 8 to 9 mm high |
| Supplies | 2.8 V, 1.8 V, **1.2 V** | 2.8 V, 1.8 V |

## Pinouts

| Pin | OV9281 | Connect to | SC2336 | Connect to |
| --- | --- | --- | --- | --- |
| 1 | STROBE or NC | Test point | NC | Open |
| 2 | GND | Ground | NC | Open |
| 3 | SDA | Camera I2C | MDN1 | Open |
| 4 | AVDD 2.8 V | 2.8 V | MDP1 | Open |
| 5 | SCL | Camera I2C | GND | Ground |
| 6 | RESET | GPIO | MCN | 1-lane port, clock - |
| 7 | VSYNC | Open | MCP | 1-lane port, clock + |
| 8 | PWDN or NC | Resistor options | GND | Ground |
| 9 | HSYNC | Open | MDN0 | 1-lane port, data - |
| 10 | DVDD 1.2 V | 1.2 V | MDP0 | 1-lane port, data + |
| 11 | DOVDD | 1.8 V | NC | Open |
| 12 | D9 | Open | NC | Open |
| 13 | MCLK | `CAM_MCLK0` | GND | Ground |
| 14 | D8 | Open | MCLK | `CAM_MCLK1` |
| 15 | GND | Ground | GND | Ground |
| 16 | D7 / MDN1 | 2-lane port, data 1 - | DOVDD | 1.8 V |
| 17 | PCLK | Open | RST | GPIO |
| 18 | D6 / MDP1 | 2-lane port, data 1 + | NC | Open |
| 19 | D2 / MDP0 | 2-lane port, data 0 + | GND | Ground |
| 20 | D5 / MCN | 2-lane port, clock - | SDA | Camera I2C |
| 21 | D3 / MDN0 | 2-lane port, data 0 - | SCL | Camera I2C |
| 22 | D4 / MCP | 2-lane port, clock + | GND | Ground |
| 23 | D1 | Open | AVDD 2.8 V | Open, 0 ohm option |
| 24 | D0 | Open | AVDD 2.8 V | 2.8 V |

**The connectors look alike but must not be swapped.** An OV9281 module in the SC2336
connector gets 2.8 V on `D0` and 1.8 V on `D7`; an SC2336 module in the OV9281
connector gets 2.8 V and 1.2 V on its MIPI outputs. Mark both on the silkscreen with
the sensor name and pin 1.

## OV9281 notes

- Drawings: `docs/ov9281-module.avif` (160 degree lens, names the MIPI lanes) and
  `docs/ov9281-module-dvp-listing.avif` (66 degrees, parallel names) in the workspace.
  Same order; pin 1 differs in name.
- DOVDD: the first drawing says 2.8 V in the pin table and 1.8 V in its specification;
  the second says 1.8 V twice. Taken as 1.8 V.
- MIPI over the shared parallel contacts is what the first drawing shows; that the
  sensor switches to it by I2C is not confirmed.
- **Risk: the pairs are not on neighbouring contacts,** and lane 0 and the clock are
  interleaved. Linux drivers run 800 Mbit/s per lane. A lower rate improves the odds.
- To check now, on the modules on hand, unpowered: that 2 and 15 are ground, that 4, 10
  and 11 are not shorted to ground, and how the MIPI traces run on the flex.

## SC2336 notes

- **Ordered (owner, 2026-12-26):** two pieces, listed as "1080P SC2336 Camera Module 2Lane
  MIPI for Esp32-P4 100MM Length 2MP". Flex length 100 mm by the title. Not recorded: whether
  the listing shows the 24-contact order below, and the lens angle. Two lanes in the title
  is no problem: the sensor also runs on one, and lane 1 stays open.
- Same order in every listing the owner found with a drawing, among them
  `datasheets/Se05a7815d3c344498dbbc32f652db54el.webp` (72 degrees diagonal, 65
  horizontal) and `datasheets/S6db28caddf7e462ca6bebd41faabca499.avif` (93 degrees), and
  from OSPTEK (`github.com/osptek/camera-mipi-csi-sc2336`; copies in
  `datasheets/sc2336/`). `datasheets/` is in the workspace, not in git; the sensor
  datasheet is marked confidential, do not publish it.
- **Pin 23.** OSPTEK: the SC2336 flex joins 23 and 24; the OV2710 module of the same
  order takes 1.5 V on 23. The 93 degree drawing gives the OV2710's voltages (1.5 V and
  3.3 V) under an SC2336 title, so the wrong sensor may arrive. Hence 2.8 V on 24 only.
- **Not the ESP32-P4-EYE order,** whatever the listing title says. Espressif's own module
  (`HDF2710-47-MIPI`) has every signal elsewhere; here it would short 1.8 V (16) and
  2.8 V (24) to ground.
- Sensor datasheet V0.7: I2C 0x30; clock 6 to 40 MHz (the driver uses 27); AVDD 2.7 to
  2.9 V, 3.4 V absolute maximum; 26 mA at 2.8 V, 37 mA at 1.8 V (typical, 1080p30, 2
  lanes); 1 or 2 lanes, at most 1.0 Gbit/s recommended (taken as per lane).
- 720p60 on one lane (idea, not tried): Espressif's 2-lane table gives 1800 x 750 x 60 x
  10 bit = 810 Mbit/s, inside that limit, but needs its own register table. It crops to
  1312 of 1920 columns: 65 degrees becomes about 47; the 93 degree lens, if that is the
  diagonal, goes from about 85 horizontal to 64.
- On arrival: (1) unpowered, check that 23 and 24 are joined; (2) with clock and reset on,
  read 0x3107 and 0x3108 at I2C 0x30: an SC2336 gives 0xCB, 0x3A.

## Board safeguards

Agreed (owner, 2026-12-26), because the boards are ordered before the SC2336 is tested:

- 0 ohm links on the SC2336 supply contacts 16, 23 and 24.
- Camera supplies switched by the SoC and current-limited. The control pin is not in the
  pin plan yet.
- Test points on I2C, reset and clock of each camera.
- Swapped + and - of a pair is no problem: the driver has a swap per lane (Read,
  `pn_swap` in Sophgo's receiver driver).

Proposed: resets driven at 1.8 V; both cameras on one I2C
bus, powered together. Their addresses must differ: check the OV9281 against 0x30. 0 ohm
links in each camera's SDA and SCL.

## Other sensors with a one-lane driver

Read from Sophgo's sensor tree, none tried. No small, cheap SC1336 or SC1346 module was
found (owner).

| Sensor | Mode | Clock in the driver |
| --- | --- | --- |
| SC1336 | 720p60 | 24 MHz |
| SC1346 | 720p60 | 27 MHz |
| SC2336P, SC2331, GC2053, MIS2008 | 1080p30 | 27 MHz |
| CV2003 | 1080p30 | 24 MHz |
| GC1084, GC1054 | 720p30 | 27 MHz |

`sms_sc223a_1L` and `sms_sc200ai_1L` have one lane in the name but two data lanes in
their tables.
