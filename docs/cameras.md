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
| Flex | 24 contacts, 0.5 mm, 12.5 mm wide, 0.3 mm thick, 50 mm long | Same contacts, 100 mm long with the head, 8.5 mm wide between head and contacts |
| Contact side | Away from the lens | Away from the lens |
| Head | 8 x 8 mm | 10 x 10 mm, **15 mm high** with the lens |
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
| 8 | PWDN or NC | Open | GND | Ground |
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

**Placement (decided, owner, 2026-12-26; for the layout stage):** the down camera's connector
is on the bottom of the board, the front camera's on the top. (Starting point;
the owner decides side and place on the 3D model of the layout, 2026-12-28.) Each camera then points the
right way by itself and the two are hard to mix up. Consequences:

- Contact side, worked out from "contacts away from the lens", to be checked with a module in
  hand. Down camera, flex flat under the board, lens down: contacts face the board, so a
  bottom-contact connector. Front camera, lens forward: bottom-contact if the flex leaves the
  head upwards and bends back over the board, top-contact if it leaves downwards.
  Proposed for both: Hirose FH34SRJ-24S-0.5SH(50), C324726, contacts on both sides, 1 mm high,
  gold, for 0.3 mm flex (Read, catalogue 2018). It fits every case, but see the next point.
- **Which way up the flex goes in decides whether the numbers match (Read, Hirose's drawing, 2026-12-28).** Seen from above
  the connector, cable coming from above, its contact 1 is on the left. So:
  - DOWN, OV9281: **contacts towards the board**, contact n meets pin n.
  - FPV, SC2336: **contacts away from the board**, contact n meets pin n. With the contacts towards the board the order is
    reversed: 2.8 V would meet the unused contact 1, and 1.8 V `MDN0`.
  - **Rule for `XS4` (owner, 2026-12-28): the contacts face up, away from the board, whichever way the flex runs,** and are counted
    as seen from above: cable coming from above, 1 on the left. The route is chosen after the first placement, and the connector
    is turned to suit: flex leaving the head at the top, over and down: opening to the rear; leaving at the bottom, in a C from
    the canopy: opening to the front. Silkscreen: "contacts up".
  - A picture that is upside down is flipped in software (owner): the SC2336 has mirror and flip, register 0x3221, and
    Sophgo's one-lane driver sets it (Read, not tried).
- **Order on the board, OV9281 (owner, 2026-12-26): 1 to 24 from left to right, contacts down to the
  board.** The drawings show 24 to 1 only because they look at the contacts. This is seen facing the
  side of the board that carries the connector, with the end of the flex pointing down, so the cable comes
  from above. With the cable coming from below it is 24 to 1. KiCad shows the bottom side through the board, mirrored.
  Before ordering, compare with the connector's own numbering: print the footprint 1:1 and lay the flex on it.
- **The SC2336's order is the other way round (all SC2336 drawings, the one of the ordered module included; seen by the owner too, 2026-12-26):** contacts towards you, flex end
  down, 1 is on the left and 24 on the right; the OV9281 has 24 on the left. So with contacts down to the board and
  the cable from above, the SC2336 is 24 to 1 from left to right. Check with the module in hand.
- The price of contacts on both sides: a flex put in upside down also connects, with the order
  reversed. On the OV9281 the 1.2 V supply then meets a ground contact (10 to 15), and on the
  SC2336 1.8 V meets `MDN0` (16 to 9). A single-sided connector would simply not connect.
  So: the current limit on the camera supplies, pin 1 marked on both sides, and a change to
  single-sided connectors once both modules have been tried.
- Parts on both sides of the board, so assembly on both sides, unless the bottom connector is
  soldered by hand.

### Connector checklist

1. Draw or take the footprint as seen from the component side, never as a front view of the connector or
   of the flex. KiCad mirrors the bottom side by itself; do not mirror by hand (owner, 2026-12-26).
2. Silkscreen at each connector: camera name, contacts 1 and 24.
3. Before ordering, print both sides 1:1, the bottom one as seen from below. Lay the OV9281 flex on it; for the
   SC2336 a paper strip marked as in the drawing, folded as the cable will run.
4. Bare board, before a camera is plugged in, find the ground contacts with a meter: 2 and 15 for the OV9281; 5, 8,
   13, 15, 19 and 22 for the SC2336. Neither pattern reads the same from the other end.
5. First SC2336 power-up: links `R71` and `R73` stay off until the grounds of the module match too.

**Ports (owner, 2026-12-26): as in the tables above, down on 2 lanes, front on 1.** Perhaps
switched later, if the OV9281 runs on one lane: then it takes the 1-lane port and the FPV
camera the 2-lane port. What speaks for the switch and what is open:

- Why: the flow camera has the smaller picture, the FPV camera gains from two lanes, and
  Sophgo's sensor tree has far more 2-lane drivers to choose from.
- Test, once the [test kit](camera-kit.md) is here: the OV9281 in one-lane mode on the Duo 256M's camera port.
  It comes with the first `protos-r1` order, so `protos-r1` is made without this test. A rough budget at 10 bit, without blanking: 1280 x 800 at 60 frames is 614
  Mbit/s, 640 x 400 at 60 is 154, of the 800 the sensor allows per lane.
- The same test runs on `protos-r1` on the DOWN connector as it is: one lane set in the sensor (0x3039) and in the receiver,
  `lane_id` `{1, 0, -1, -1, -1}` in place of `{1, 0, 2, -1, -1}` (Read, Sophgo's drivers). If it works, the ports can most likely be
  switched on the next revision (owner, 2026-12-26). The 1-lane port itself is proven separately, by the SC2336.
- Two OV9281, the second one as the front camera: not wanted, it is mono (owner, 2026-12-26). Both would also answer at I2C
  0x60 on one bus.
- **Not testable on the Duo: the SoC's 1-lane port itself.** Its pads (72 to 75) are not
  connected there. That risk is the same either way; a switch would move it from the
  FPV camera to the flow camera.
- No jumpers on the MIPI pairs: each camera has one fixed port.

**Pairs on `protos-r1` (owner, 2026-12-30), chosen so that the tracks do not cross:**

| SoC pins | Pair | Signal | + and - |
| --- | --- | --- | --- |
| 72, 73 | 4 | Front data 0 | Swapped |
| 74, 75 | 3 | Front clock | Swapped |
| 76, 77 | 2 | Down data 1 | Straight |
| 78, 79 | 1 | Down clock | Straight |
| 80, 81 | 0 | Down data 0 | Swapped |

For Sophgo's receiver driver (Computed from its source, not tried): front `lane_id` `{3, 4, -1, -1, -1}`, `pn_swap` `{1, 1, 0, 0, 0}`;
down `lane_id` `{1, 0, 2, -1, -1}`, `pn_swap` `{0, 1, 0, 0, 0}`. The order is clock, data 0, data 1. Read: the driver takes any
pair of the port as the clock, and its GC05A2 driver uses pair 3.

## OV9281 notes

- Drawings: `docs/ov9281-module.avif` (160 degree lens, names the MIPI lanes) and
  `docs/ov9281-module-dvp-listing.avif` (66 degrees, parallel names) in the workspace.
  Same order; pin 1 differs in name.
- **Read in OmniVision's preliminary specification v1.1 (2016; found by web search, copy in
  `datasheets/ov9281/`, proprietary: do not publish).** It describes the chip, not the flex:
  - The six shared outputs are exactly those of the first drawing: D7/MDN1, D6/MDP1, D2/MDP0,
    D3/MDN0, D5/MCN, D4/MCP. So the drawing's MIPI names are right if its data order is.
  - Supplies: AVDD 2.6 to 3.0 V, DOVDD 1.7 to 3.0 V with 1.8 V recommended, DVDD 1.14 to 1.26 V.
    1.8 V on DOVDD is therefore right, whichever drawing one believes. DVDD rises after DOVDD
    and before the reset line is released.
  - MIPI is the default interface after reset (register 0x3039 = 0x32: MIPI, two lanes).
  - **One lane is supported** ("one/two-lane MIPI", 0x3039 bits 7:5), up to 800 Mbit/s per
    lane. All listed modes are for two lanes; no driver with one lane is known.
  - I2C address 0x60 with SID low, 0x10 with SID high; it also answers at 0x70 by default.
    None of them is the SC2336's 0x30.
  - The chip has no power-down pin, only XSHUTDOWN, active low: taken as contact 6, `RESET`.
- **Risk: the pairs are not on neighbouring contacts,** and lane 0 and the clock are
  interleaved. Linux drivers run 800 Mbit/s per lane. A lower rate improves the odds.
- Analog and digital ground: the specification wants them joined outside the module. This
  module joins them itself (measured, see below); our board grounds both contacts.

### Checking the flex, unpowered

**Measured by the owner on one module, 2026-12-26 (continuity only):** contacts 2 and 15 are
joined on the module; nothing else beeps; the metal plate behind the sensor is not connected
to any contact. The flex is printed `24` and `01` at the ends, as in the drawings.

- Agrees with the drawing: 2 and 15 are the only grounds, and 4, 10 and 11 are not shorted.
- Not confirmed by this: which contact is which supply, and the order of the signals.
- Diode test from contact 2: 1 = 0.49 V, 3 = 0.49 V, 4 = 0.51 V, 6 = 0.52 V. All four reach
  the chip, contact 1 included (so STROBE, not unused; left open on our board). Supplies and
  signals read alike, so this test does not tell them apart. 5, 8, 10 and 11 not measured.
- Capacitance of the supply contacts: tried, no reading, inconclusive.
- **The same contact order is on other OmniVision modules (Read, 2026-12-26):** two drawings of OV3660 modules for the ESP32-CAM
  and one of an OV5640 have grounds on 2 and 15, AVDD on 4, DVDD on 10, DOVDD on 11, and I2C, reset, clock and data in
  the same places. A photo of an OV3660 flex shows `24` on the left and `1` on the right of its contact side
  (found by the owner). So it is a common format, which makes the supplies below likely, not measured.
- **Do not plug other modules of this format into the DOWN connector:** the OV3660 wants 1.5 V on contact 10, ours is
  1.2 V, and those drawings show parallel data only, no MIPI. The silkscreen says `OV9281`, not `OV`.
- **Working assumption: the flex follows the seller's drawing.** The supplies and the signal
  order stay unproven until the first boards arrive (see the [test kit](camera-kit.md)).

Contacts towards you, flex end down: 24 is on the left, 1 on the right (both OV9281 drawings).

1. Resistance to 15: 4, 10 and 11 must not be a short. Done, see above.
2. Diode test, red probe on 15 or 2, black on each contact: a diode drop on every connected
   contact, open on unused ones. It does not separate supplies from signals.

This confirms grounds and unused contacts, not the supplies or the order of D0 to D9. For that:
look at the traces to the chip, or run the sensor.

### Checking it powered

First power-up with a current limit, one supply at a time: 1.8 V on 11, then 2.8 V on 4, then
1.2 V on 10, reset held low. Stop if any of them draws more than a few milliamps.

On a flex breakout with 2.8, 1.8 and 1.2 V, 1.8 V I2C and a clock on 13: the chip answers at
0x60; then the MIPI contacts show activity when streaming, and D-numbers can be told apart
in parallel mode.

## Camera test kit

Small boards that connect these and other cameras to `protos-r1` and to the Milk-V Duo:
[camera-kit.md](camera-kit.md).

## ISG1321 notes

Luckfox/Waveshare module, on hand: mono, global shutter, 1280 x 1080, 2 lanes.
Its 22 contacts, read from the Luckfox wiki 2026-12-26, are those of the 22-contact
Raspberry Pi connector (Arducam's table) counted from the other end: contact n here is
23 - n there. Nothing connected.

| ISG1321 | Signal | Raspberry Pi 22 | Duo `J9` |
| --- | --- | --- | --- |
| 1 | 3.3 V | 22 | 16 |
| 2 | SDA | 21 | 14, through the shifter |
| 3 | SCL | 20 | 13, through the shifter |
| 5 | Not connected | 18 | - |
| 6 | Reset (Pi: enable) | 17 | 11, through the shifter |
| 14, 15 | Clock +, - | 9, 8 | 9, 8 |
| 17, 18 | Data 1 +, - | 6, 5 | 6, 5 |
| 20, 21 | Data 0 +, - | 3, 2 | 3, 2 |
| 4, 7, 10, 13, 16, 19, 22 | GND | 19, 16, 13, 10, 7, 4, 1 | 1, 4, 7, 10 |

The vendor names only the Pico Zero (RV1106) as supported. The connector itself has nothing
specific to that chip; what ties it is the sensor driver. **That driver is open** (GPL,
`drivers/media/i2c/mia1321.c` in Luckfox's `luckfox-pico` repository, under the name
MIA1321) with full register tables: 1280 x 1080, 10 bit, 60 and 117 frames/s, two lanes,
link 576 MHz = 1152 Mbit/s per lane. Its device tree gives the
module a fixed 26 MHz oscillator of its own. It would have to be ported to our SoC. No one-lane
mode, so on our board it fits the 2-lane port only.

**I2C address 0x60 (Luckfox device tree), the same as the OV9281 with SID low.** Both on
`protos-r1` at once needs a workaround: hold the ISG1321 in reset, move the OV9281 to another
address through its register `SC_SCCB_ID1`, then release the ISG1321. Not tried; it needs
a separate reset line per camera, which the pin tables above have.

## SC2336 notes

- **Ordered (owner, 2026-12-26):** two pieces, listed as "1080P SC2336 Camera Module 2Lane
  MIPI for Esp32-P4 100MM Length 2MP". Two lanes in the title
  is no problem: the sensor also runs on one, and lane 1 stays open.
- **Drawing of the ordered module, sent by its seller (Read, 2026-12-28; dated 2025-02-07): all 24 contacts are as in the
  table above,** so the FPV connector fits it. Contacts on the back, 1 on the left (contacts towards you, flex end down).
  - It names the sensor SC2336 and gives 2.8 V on both 23 and 24, DVDD not connected: not the OV2710 variant.
  - Lens: 120 degrees (which angle is not said), focal length 3.0 mm, F2.4, distortion under 30 %, 650 nm IR filter.
    Computed from the focal length and the 5.2 x 2.9 mm picture: about 80 degrees horizontal without distortion, about
    100 with an evenly spaced wide lens. So 120 can only be the diagonal, if that.
  - Head 10 x 10 mm and 15 mm high, lens included; the 72 degree module is about 8 to 9 mm high. For the frame.
  - Steel plate on the back of the head and shielding film on both sides of the flex, all grounded: keep the
    back of the head off bare metal and carbon.
  - Still a drawing, not a measurement: the checks on arrival stay.
- Same order in every listing the owner found with a drawing, among them
  `datasheets/sc2336/aliexpress-SC2336-24pin-dfov72-drawing.webp` (72 degrees diagonal, 65
  horizontal) and `datasheets/sc2336/aliexpress-SC2336-24pin-fov93-drawing.avif` (93 degrees), and
  from OSPTEK (`github.com/osptek/camera-mipi-csi-sc2336`; copies in
  `datasheets/sc2336/`). `datasheets/` is in the private workspace, not here; the sensor
  datasheet is marked confidential, do not publish it.
- **A second source with a 50 mm flex (Read, saved by the owner, 2026-12-26; not ordered):** AliExpress listing "2MP HD 1080P SC2336 Camera
  MIPI Interface Support RK3576 ESP32p4", flex marked `LT-2336MIPI-50MM-V1.0`, three lenses in the photo. It uses the same 72 degree
  drawing as above, so all 24 contacts match the FPV connector, but it does not confirm that drawing independently.
- **Pin 23.** OSPTEK: the SC2336 flex joins 23 and 24; the OV2710 module of the same
  order takes 1.5 V on 23. The 93 degree drawing gives the OV2710's voltages (1.5 V and
  3.3 V) under an SC2336 title, so the wrong sensor may arrive. Hence 2.8 V on 24 only. The seller's drawing
  of the ordered module makes this unlikely; the 0 ohm option stays.
- **Not the ESP32-P4-EYE order,** whatever the listing title says. Espressif's own module
  (`HDF2710-47-MIPI`) has every signal elsewhere; here it would short 1.8 V (16) and
  2.8 V (24) to ground.
- Sensor datasheet V0.7: I2C 0x30; clock 6 to 40 MHz (the driver uses 27); AVDD 2.7 to
  2.9 V, 3.4 V absolute maximum; 26 mA at 2.8 V, 37 mA at 1.8 V (typical, 1080p30, 2
  lanes); 1 or 2 lanes, at most 1.0 Gbit/s recommended (taken as per lane).
- 720p60 on one lane (idea, not tried): Espressif's 2-lane table gives 1800 x 750 x 60 x
  10 bit = 810 Mbit/s, inside that limit, but needs its own register table. It crops to
  1312 of 1920 columns: 65 degrees becomes about 47; the ordered 120 degree
  lens goes from about 80 to 100 horizontal to about 60 to 70 (computed).
- On arrival: (1) unpowered, check that 23 and 24 are joined; (2) with clock and reset on,
  read 0x3107 and 0x3108 at I2C 0x30: an SC2336 gives 0xCB, 0x3A.

## Board safeguards

Agreed (owner, 2026-12-26), because the boards are ordered before the SC2336 is tested:

- 0 ohm links on the SC2336 supply contacts 16, 23 and 24.
- Camera supplies switched by the SoC (`CAM_PWR_EN`, pin 21) and current-limited.
- Test points on I2C, reset and clock of each camera.
- Swapped + and - of a pair is no problem: the driver has a swap per lane (Read,
  `pn_swap` in Sophgo's receiver driver).

Proposed: resets driven at 1.8 V; both cameras on one I2C
bus, powered together. Their addresses differ: 0x60 (or 0x10) and 0x30. No links in SDA and
SCL: unplug the flex instead.

## A two-lane Sony camera for FPV (idea, owner, 2026-12-26)

- Read in Sophgo's sensor tree, not tried: two-lane drivers for the IMX307 and IMX327, 1080p30, sensor clock 37.125 MHz; the
  IMX335 has a two-lane mode too. No one-lane driver for any Sony sensor. Sophgo publishes a picture tuning for the IMX307.
- So such a camera needs the 2-lane port, and the OV9281 has to move to the 1-lane port: only if its one-lane
  mode works (see "Ports").
- IMX307 module on a 24-contact flex, AliExpress (Read, drawings and photo saved by the owner, 2026-12-26; flex marked
  `AT-01F00L0A-V2`): 1 and 2 data 3 - and +, 4 and 5 data 2 - and +, 7 and 8 clock - and +, **10 and 11 data 0 + and -
  (the only pair with + first)**, 13 and 14 data 1 - and +, 3, 6, 9, 12, 15 GND, 16 NC, 17 AVDD, 18 DOVDD 1.8 V, 19 DVDD, 20 "5V/"
  (meaning not known), 21 SDA, 22 SCL, 23 RESETB, 24 MCLK. All four lanes are brought out, so two-lane use is possible.
  - **Contacts on the lens side**, 1 on the left; on the modules above they are on the back.
  - Head 23 x 20 mm, flex 12.5 mm wide, 120 mm long in all: bench only, too big for the small frame.
  - AVDD voltage is not in the drawing; other IMX307 listings say 2.9 V (web), our rail is 2.8 V. To check in Sony's data sheet.
  - Its own contact order again: adapter board only.
- Modules in the Raspberry Pi format have a common pinout, but the one with a stated size, Arducam's IMX462, is about 24 x 25 mm,
  against 10 x 10 mm for the SC2336. For the bench: through host piece 1 of the [test kit](camera-kit.md).
- Proposed: no change on r1.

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

**GC2053 modules of Kai Lap (KLT-MFA33, KLT-MFA16; Read in the maker's spec sheets, 2026-12-26, link from the owner:
[list](https://www.kailaptech.com/Product.aspx?id=2425&l1=825)): the same 24-contact 0.5 mm flex, a third
contact order.** 1 AVDD 2.8 V, 2 DOVDD 1.8 V, 3 DVDD 1.2 V, 4 PWDN, 5 FSYNC, 12 AGND, 13 SDA, 14 SCL, 15 MCLK, 16 and 17
data 1 + and -, 18 and 19 clock + and -, 20 and 21 data 0 + and -, 22 RESET, 24 DGND, the others open. Contact side: 24 on the
left, 1 on the right, as on the OV9281. Plugged in directly it would short 2.8 V (FPV, contact 24) or 1.8 V (DOWN,
contact 2 is ground) to ground: only through an adapter board.

**GC2053 module sold by UICPAL on AliExpress (Read, drawing and photo saved by the owner, 2026-12-26): a fourth order, not that
of Kai Lap.** 1 AF-VCC, 2 NC, 3 PWDN, 4 RST, 5 SDA, 6 SCL, 7, 8, 17 and 20 GND, 9 and 10 data 0 - and +, 11 and 12 data 1 - and +, 13
to 16 lanes 2 and 3, 18 and 19 clock - and +, 21 MCLK, 22 DOVDD 1.8 V, 23 DVDD 1.2 V, 24 AVDD 2.8 V. Contact side: 1 on the
left, 24 on the right, as on the SC2336; 2.8 V and data 0 also sit on the same contacts as there, the rest does not. In the FPV connector its
ground on 20 would hold the cameras' SDA low, so the down camera would stop working too: adapter board only.

**So a sensor's name does not tell its pinout.** Before buying any 24-contact module, compare the seller's pin
table contact by contact.

`sms_sc223a_1L` and `sms_sc200ai_1L` have one lane in the name but two data lanes in
their tables.
