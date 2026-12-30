# protos-r1: design notes

Labels: **Decided** (owner), **Read** (documents or source), **Measured**
(bench), **Proposed** (assistant, not approved). Requirements come from the
workspace brief (`fc-project-context.md`, sections 7 to 12), which stays the
source of truth for them.

## Format

**Direction (owner, 2026-12-26):** the SpeedyBee F405 AIO, V1 and V2 (25.5 x 25.5 mm
M2 holes, 33 x 33 mm, 3S-6S), is the model for a later AIO. Ours may
be a few cm bigger. `protos-r1` uses an external ESC, so it has no power stage.

**Decided (owner, 2026-12-26):**

- `protos-r1`: 30.5 × 30.5 mm mounting pattern for M2. **38 × 48 mm, R3; absolute maximum 40 × 50 mm (owner, 2026-12-28)**. The extra 4 mm is at the front only. The mount centre is 2 mm aft of the outline centre. Six layers (owner, 2026-12-30; the board file still has four until the new routing is accepted) and through vias. The frame will be designed around the board.
- Soft-mount grommets (owner, 2026-12-28), ideally in cut-outs open to the edge, as on tiny whoop controllers.
  Grommet, measured by the owner: outer diameter 4.0 to 4.2 mm, height 6.0 mm, neck 3.0 mm in diameter and 1.0 to 1.2 mm wide, 3 mm from one
  end and 2 mm from the other. **So the board can be 1.0 or 1.2 mm thick;** with six layers 1.2 mm is proposed.
- Edges (owner, 2026-12-28), seen from the top: up is the front, the direction of flight, and the silkscreen must
  have an arrow for it. ESC connector up, as on the ESC; USB left; SD card right. DD1 and DD4 rotated 180° to bring the MIPI pins towards the rear cameras while keeping SPI short. Account for DD4 orientation in firmware. Side and place of the
  camera connectors: to be decided on the 3D model.
- Battery 2S to 6S ("perhaps yes"). 1S would need a buck-boost converter and is an unlikely pair for an
  external ESC; it is a separate question for the AIO.

## Test points

**Decided (owner, 2026-12-26), for all our boards:** test points must be comfortable to probe
by hand: at least 1.27 mm apart, with readable silkscreen.

**Never closer than 1.27 mm between centres (owner, 2026-12-30):** otherwise no fixture PCB with spring
pins can be made. Where space runs out on protos-r1, the pads get smaller, not closer: Ø0.6 mm for rarely
checked points, Ø0.5 mm in the camera pairs.

Proposed values, for the layout stage:

- 1.27 mm between centres is the minimum, with 0.8 mm pads; 2.54 mm with 1.5 mm pads or
  plated holes wherever there is room, always on the camera test kit.
- Signal name beside each point, text at least 1.0 mm high with 0.15 mm lines; where that
  does not fit, a number and a table on the board's other side or in the notes.
- A ground point beside every group, and one ground hole large enough for a clip.
- All on one side where possible, reachable with cameras and cables plugged in.
- On fine-pitch connectors: silkscreen marks at contact 1, at every fifth and at the last one.
- **On the MIPI pairs (owner, 2026-12-26):** round pads of about 1 mm, one in each trace,
  both at the same distance along the pair. **The trace runs through the pad: in on one side,
  out on the other, never a pad hanging on a branch.** The pads are shifted outwards from the
  pair, so their centres are about 1.3 mm apart. Rough estimate: 0.2 pF per pad over a ground plane
  0.2 mm below, about 5 ps, small against edges of 100 ps and more. One set per pair. On
  the camera test kit always; on `protos-r1` where there is room.

## Pages

| Page | File | Content |
| --- | --- | --- |
| 1 | `protos-r1` | Block diagram |
| 2 | `power-tree` | Sources, converters, rails, loads (drawing only, no parts) |
| 3 | `power-input` | Battery 2S-6S, TVS, buck, OR with USB |
| 4 | `power-soc` | SoC rails, sequencing |
| 5 | `soc` | SG2002, crystal, straps, decoupling |
| 6 | `storage` | microSD, its supply, pad voltage |
| 7 | `usb-wifi` | USB-C, switch, Wi-Fi module |
| 8 | `cameras` | Two MIPI cameras |
| 9 | `sensors` | IMU and its supply, barometer, translator of the external I2C |
| 10 | `connectors` | ESC (connector and solder pads), receiver, GPS, servo outputs, debug |
| 11 | `audio` | Microphone, speaker amplifier |

Split Proposed.

## What must differ from the Duo 256M

The owner named both limits on 2026-12-25. Each is a circuit the Duo omits.

### 1 GHz: core voltage under PWM control

- Read: on the Duo, `PWM0_BUCK` (58) is unconnected and the core is fixed at
  0.93 V. It therefore runs the normal profile (A53 800 MHz, small core
  594 MHz). The overdrive profile (1000 / 786 MHz) needs 1.00 V.
- Read: Sophgo's reference has the circuit, marked not fitted: `PWM0_BUCK`
  through 1 kOhm, 2.2 uF to ground, then 40.2 kOhm into the feedback node of a
  0.6 V-reference buck with a 10 kOhm / 20 kOhm divider.
- Calculated with those values and a 1.8 V PWM, against the loader's table
  (`config_core_power` in `odin-fsbl`):

  | Loader value | 0x42 | 0x48 | 0x4F | 0x58 | 0x5C | 0x62 |
  | --- | --- | --- | --- | --- | --- | --- |
  | Table, V | 0.90 | 0.93 | 0.96 | 1.00 | 1.02 | 1.05 |
  | Calculated, V | 0.897 | 0.923 | 0.954 | 0.993 | 1.011 | 1.037 |

  So the loader expects this network. With the pin floating at reset the core
  gets 0.90 V. A buck with another reference voltage needs new values.
- **Changed, 2026-12-26 (found by the third review): R4 is 51 k (C25794, basic part), not 40.2 k.** Calculated with 1 %
  resistors, the 2 % reference and the I/O supply at 1.74 to 1.86 V; the data sheet's destructive limit for `VDDC` is 1.05 V:

  | R4 | Pin held low, nominal / worst | Loader code for 1.00 V | Worst at that code |
  | --- | --- | --- | --- |
  | 40.2 k | 1.046 / 1.076 V | 0x58 | 1.024 V |
  | 51 k | 1.015 / 1.044 V | 0x5F | 1.027 V |

  So a stopped PWM or a GPIO set low can no longer exceed the limit. The r1 loader must use 0x5F: with the stock 0x58
  the core gets 0.97 V, too little for the overdrive profile. The table above is for 40.2 k.
- Proposed: fit it, and size the core buck above the 1.2 A budget, which is
  not stated for overdrive.
- **Current at 1 GHz (estimated, 2026-12-29):** about 1.6 A, from the 1.2 A budget scaled by clock and voltage. The TLV62569P is rated 2 A with a 3 A
  switch limit (Read, TI); about 1.75 A peak with ripple, about 30 K rise (Calculated). The Duo S plans a 2 A buck for the same
  1.22 A budget (Read, its power tree). The data sheet recommends at most 0.99 V for `VDDC`; the loader's 1.00 V is just above that.
  Hence: wide copper for `VDDC`, and the feedback taken at the SoC.
- Caution: the datasheet's maximum for `VDDC` is 0.99 V. Overdrive at 1.00 V
  is Sophgo's own setting, but outside that table.

### Fast SD: level-translator chip

**Decided (owner, 2026-12-26):** no bank of SoC pins changes its voltage. `VDDIO_SD0_EMMC`
(13) stays at 1.8 V and a translator chip in the SD lines gives the card 3.3 V or 1.8 V
signalling. External connectors go through small buffers.

- **High Speed first, UHS optional (owner, 2026-12-30).** The card has to work when plugged in, without settings: the
  kernel takes the fastest mode that both the card and the device tree allow. The device tree starts with High Speed
  only; SDR50 (93.75 MHz) and SDR104 (187.5 MHz, both from the vendor's 375 MHz source, Computed) come later, if at all.
  Video needs 2.5 MB/s at most. The chip stays: it costs little and protects the card contacts from static. If UHS proves useless, a
  later revision may put the bank back to 3.3 V and save this chip and some buffers.
- With UHS the kernel would need an automatic step down for a card that keeps failing; we found none in 7.3 (Read). It does
  tune the sampling point and tunes again after a CRC error.
- Why: at 3.3 V the card only reaches High Speed mode, 22.5 MB/s read (Measured). The
  SoC's modes above it, SDR50 and SDR104, are specified at 1.8 V only (Read, manual).
- The bank is specified at 1.8 V as well as at 3 V (Read, data sheet 2.5.7 and 2.5.8).
- Chip, proposed: NXP NVT4858HKZ, C3035811. Read: host side 1.08 to 1.98 V, card side 1.62
  to 3.6 V, SDR104, up to 208 MHz, 8 kV ESD protection on the card side. The TXS0206 takes
  3.3 V on the host side but stops at 60 Mbit/s per line, so it would gain nothing.
- **Channels swapped for the tracks (owner, 2026-12-30):** `DD2` pins 16/13 carry `D3`, 2/11 `D1`, 4/9 `CMD`; `D0`,
  `D2` and `CLK` stay. So the six lines from the SoC need no vias. The `CMD` and data channels are the same circuit
  (Read, NXP data sheet rev. 2.1, figure 2 and tables); that they may be swapped is our conclusion, NXP does not say
  it. Not checked for the second source. Between SoC and card nothing is swapped.
- Second source with the same pinout: Nexperia NXS0506GU, C27795240 (Read, both data sheets).
- Card-side supply of the chip: 3.3 V or 1.8 V, chosen by pin 30, low = 3.3 V, with a TPS2116 in
  manual mode. It takes its 3.3 V from the switched card supply, so it goes off with the card.
  It waits for its output to fall before it connects 1.8 V: 1 k across 1 uF, under 1 ms; the 1 k
  draws 1.8 mA at 1.8 V and 3.3 mA at 3.3 V (computed).
- The card's 3.3 V is switched by pin 15. An SoC reset must cut it, so that the card starts
  again at 3.3 V signalling.
- `VDDIO_SD0_EMMC` now belongs to the 1.8 V group. `PWR_SEQ2` still holds back the 3.3 V
  of the USB block and of the motor pads.
- **Not proven:** the boot ROM reading a card through the chip. Also check the read timing
  in High Speed mode, where the chip's delay counts twice (about 2 ns typical, 5 ns at most, each way) and
  nothing tunes it out.
- Needs driver work in Linux: the vendor code switches an on-chip supply this package does
  not use. Until then the card runs at 3.3 V signalling.

- **Card socket (decided, owner, 2026-12-26):** the short-body kind (短体) used on the Duo 256M and the
  Avaota F2: it covers only the contacts, about 11.4 x 5.5 mm, and 9.7 mm of the card stays
  outside. Hot glue holds the card if vibration proves a problem.
  - **With detect contacts (owner, 2026-12-26: cheaper):** LCKELEC LCK-TF-027H37508-WLG, C50380694, 3.75 mm high,
    1,043 in stock, 0.21 USD, to 85 C. Changed from the 3.0 mm version (C50380692, same pads) on 2026-12-28 (owner): the card lies over
    parts, and its contact level is now 2.56 mm above the board instead of 1.86. HOAUC HYCW104-TF08-375B, C2962029, 3.75 mm, 12,934 in stock, 0.23 USD,
    has the same recommended pads (Read, both drawings), so it is the second source.
  - All of these are "extended" parts at JLCPCB; the stock index lists no microSD socket as basic or preferred.
  - **Detect switch:** POL and DET are its two ends; drawn with POL to ground and DET to pin 14. The drawings
    do not say when it closes. Their geometry suggests closed with a card in (two springs 0.27 mm apart, the card
    seems to push the inner one against the outer one): an inference, to be checked on a socket with a meter.
  - **R40, 10 k from pin 14 to ground, stays fitted (owner, 2026-12-26)**, whatever the switch does: a contact that
    opens for a moment from vibration would otherwise tell Linux that the card with its root file system is gone.
  - The "Card Detection" field at LCSC is not reliable: it says "No" for Hanbo TF-027-H300 (C5310495), whose
    drawing has the switch.
- **No soldered SD NAND (owner, 2026-12-28):** small and expensive (512 MB about 13 USD, 4 GB about 46 USD, stock index). Users can buy
  128 to 256 GB cards cheaply and record video on board; the card can also be taken out for recovery. UHS-II cards run at UHS-I speed at most:
  the socket has one row of contacts.
- **No card detect (owner, 2026-12-26):** the board cannot run without its card. Pin 14 must read
  low, which means "card present" (Read: vendor device tree, active low; the Duo pulls it low
  through a transistor when a card is in; the pin has a pull-up inside). Whether the boot ROM
  looks at it is not known, so the pin keeps its function and has 10 k to ground.
- No separate ESD parts on the card lines:
  the translator has them built in.

### Buffers on external signals

One direction per buffer. Drawn on the sheet `connectors`.

| Signal | Buffer |
| --- | --- |
| Receiver, GPS: into the SoC; ESC telemetry | One SN74LVC3G17DCU (C68245) fed from 1.8 V; Schmitt trigger, inputs take 5 V |
| Receiver, GPS: out of the SoC | SN74LV1T34 (C78541) fed from 3.3 V |
| External I2C | PCA9306DCU level translator, C33196 |
| Motors 1-4 | **None:** bidirectional DShot answers on the same wire. `VDDIO_SD1` stays at a fixed 3.3 V; 100 ohm in series |
| Debug connector | None: 1.8 V signals with a 1.8 V reference pin |

## Read from the reference designs

Milk-V Duo 256M v1.01 and Sophgo `SG2002-QFN88-38-4L`:

| Topic | Duo 256M | Sophgo reference | For us (Proposed) |
| --- | --- | --- | --- |
| Rails | 3.3 V buck first; core, 1.8 V, 1.35 V bucks from it | All from 5 V; 1.8 V is an LDO | Either works; decide with the regulator |
| SoC 3.3 V | P-MOSFET opened by 1.8 V | Buck enabled by `PWR_SEQ2` | Gate by `PWR_SEQ2`: 3.3 V before 1.8 V can damage the chip |
| `PWR_SEQ1` | Unused | Unused; core always on, 1.8 V by RC delay | Neither board proves it |
| `PWR_VBAT_DET` (38) | 4.7k / 3.3k from 3.3 V | 30k / 10k from 5 V, "must be connected", shutdown below 1.0 V | See below |
| `PWR_RSTN` (39) | 1.8 V | 1.8 V | Same; the Duo resets by pulling pin 38 low |
| `GPIO_RTX` (67) | 4.7k to 1.8 V, header pin to ground selects the A53 | Low or floating | Pull down: A53 |
| `UART0_TX` (18) | 4.7k up | 4.7k up; low is the ROM's failure mode | Keep; the receiver must not pull it low |
| `EMMC_DAT0` (22), `EMMC_DAT3` (23) | Header pins | Boot device straps: 1/1 eMMC, 1/0 NOR, 0/0 NAND | Loads must not fight the straps |
| `AUX0` (30) | 4.7k down | 4.7k up, update key | 4.7k down; SD signalling voltage |
| `PTEST` (42) | Ground | Ground | Ground |
| `GPIO_ZQ` (35) | Ground | Open | VBUS divider, input |
| `VDDC_RTC` (37) | 100 nF only | 100 nF only | 100 nF only: internal LDO output |
| Crystal | 25 MHz, 18 pF, 1 MOhm | 25 MHz, 12 pF, 1 MOhm | Capacitors by the crystal's load |
| Camera | Lanes on pads 0 to 2, clock on pad 1 | 4-lane, pads 0 to 4 | 2-lane camera as on the Duo |

- **`PWR_VBAT_DET` can switch the chip off in flight.** Below about 1.0 V the
  chip starts its own power-down. The reference divider gives 1.25 V at 5 V
  and trips near 4.0 V, only 0.5 V under a 4.5 V rail. Choose the divider for
  our rail, and count it in the brown-out design.
- **The 2-lane camera port is proven.** The Duo 256M uses pads 0 to 2, and that
  is the configuration that streamed on the bench (`lane_id = 1, 0, 2`). Pads
  3 and 4 are unconnected there, so the 1-lane port and two cameras at once
  stay untested.

## SoC rails: regulator options

**Four single bucks, sequenced as on Sophgo's reference board.** Power tree sheet reviewed by
the owner, 2026-12-26: looks correct.

- The Duo's scheme does not fit as it is: its core is fixed at 0.93 V; its other rails come
  out of its 3.3 V buck, so a dip there takes everything down; its `PWR_VBAT_DET` watches
  that 3.3 V, so there is no early warning of a falling battery.
- Triple bucks proposed earlier (EA3036C, read: 1 A per channel) cannot feed the 1.2 A core.
- An I2C PMIC does not know the SG2002's start voltages, and the loader sets the core
  through PWM0, not I2C.
- Part: TLV62569 family (TI): 2 A, 2.5 to 5.5 V in, **0.6 V reference, as Sophgo's PWM0
  network expects**, enable threshold 1.2 V at most, so a 1.8 V signal drives it. The `P`
  version has a power-good output (TLV62569PDDCR, C398365).
- Order: core first, straight from 4V5; its power-good enables 1.8 V; `PWR_SEQ2` enables
  3.3 V. DRAM 1.35 V: with 1.8 V (the data sheet gives no order for it).
- **`PWR_SEQ1` cannot start the board by itself** (Read): it belongs to the always-on 1.8 V
  domain, so 1.8 V must exist before it works. Using it needs a separate always-on 1.8 V
  LDO. The data sheet allows core and 1.8 V to come up without it, but 3.3 V must be
  switched by `PWR_SEQ2`.
- So `PWR_SEQ1` stays unused (owner sees no case for it, 2026-12-26), as on both reference
  boards: a test point only. It serves products that sleep with only the 1.8 V always-on
  domain powered. It cannot become a spare output, being in the motor lines' GPIO port.
- **Drawn, 2026-12-26 (sheet `power-soc`, layout adjusted by the owner).** Values by TI's data sheet:
  2.2 uH; 2 x 22 uF on the core, 22 uF on the others. Calculated with 1 % resistors and the 2 %
  reference: core 0.90 V (0.88 to 0.92), 1.8 V (1.74 to 1.86), DRAM 1.344 V (1.30 to 1.39),
  3.32 V (3.20 to 3.44). `CORE_PG` is pulled up to 4V5, since its own rail is below the
  enable threshold.
- Proposed: supply monitor divider 27 k / 10 k on `PWR_VBAT_DET`, so the SoC shuts down when 4V5
  falls to about 3.7 V; the pin sees 1.38 V at 5.1 V.
- The camera supplies are on `cameras`, the IMU regulator is on `sensors`.
- Open: the order at power-off (3.3 V first, core last) when the battery is pulled.

## Power input

**Proposed, 2026-12-26** (owner agrees that back EMF calls for margin):

- Battery to 5 V: TPS54360B (C524806), rated to 60 V. The 32 to 40 V converters would sit at their
  limit: a TVS diode for 6S (26 V standoff) holds a spike only to about 42 V at full current.
- TVS at the battery input: **SMF26A, 200 W, SMF package (C1973422; decided by the owner, 2026-12-30, instead of the
  larger SMAJ26A).** Same 26 V standoff and 42.1 V clamp, at 4.8 A (Read: catalogue line, not the data sheet). The ESC's
  470 u takes the switching spikes and the converter stands 60 V.
- **Plugging in a full 6S pack without the ESC is not safe (Computed, 2026-12-30, ngspice and a separate integration agree):**
  the ceramic input capacitors ring with the lead. Leads of 150 to 800 nH, 20 to 60 mOhm:

  | At the board's input | Capacitors keep 72 % at 25 V | Keep 50 % |
  | --- | --- | --- |
  | No TVS | 41 to 59 V | 50 to 79 V |
  | SMF26A | 41 to 54 V | 48 to 66 V |
  | SMAJ26A | 40 to 51 V | 47 to 61 V |
  | SMF26A and 47 u electrolytic, 0.3 Ohm | 27 to 35 V | 27 to 37 V |

  Capacitors are rated 50 V, the converter 60 V. A larger TVS does not solve it, an electrolytic does. With the ESC's 470 u
  connected: 27 V at most. **Decided (owner, 2026-12-30): on the bench a supply with
  current limit and a 100 u / 50 V capacitor at the plug, mostly USB; no extra part on the board.**
- **Rule (owner, 2026-12-26): do not protect against every possible thing.** Board space and solder
  points count; look for the smaller part.
- Design levels (owner, 2026-12-26: no continuous 60 V needed): 25.2 V continuous, about 42 V for
  short spikes. Only the converter chip is rated higher; input capacitors are 50 V parts.
- Estimated, not measured: the ESC's 470 u capacitor absorbs switching spikes (under 1 mJ each)
  and damps the ringing at plug-in, which without damping can reach twice the battery voltage. It
  does not absorb braking: 0.14 J from 25 to 35 V, against roughly 26 J in one 5 inch propeller
  and motor at 25000 rpm. That energy goes into the battery.
- **Battery or USB: TPS2116 (C3235557), decided (owner, 2026-12-26);** USB gets a TVS diode in any
  case. Read: 1.6 to 5.5 V, 6 V absolute maximum, 2.5 A; blocks current back into either
  input; switches over in about 8 us at 5 V.
  - Battery first: MODE to VIN1 (the converter), PR1 from a divider of VIN1. 30 k / 10 k gives
    4.0 V (3.68 to 4.32 V over the reference's tolerance). Below that the switch takes USB even
    if none is connected (Read), so it must not trip on a sagging 2S battery.
  - **USB input: 1 u and a TVS diode, PTVS5V0S1UR (C478011, SOD-123W,
    400 W); no damping network (owner, 2026-12-26).**
    Calculated for a live 5.25 V cable of 0.5 to 2 uH: 6.5 to 7.3 V at the pin for 3 to 7 us, over
    the 6 V limit but with very little energy; accepted. Without the TVS it is 8.8 to 9.7 V, so
    the TVS stays. To check with an oscilloscope on the first board.
  - 100 u at the output: TI asks for about that much where current could flow backwards.
- The ESC carries a 470 u, 35 V, 105 C Rubycon capacitor (owner).
- **Drawn, 2026-12-26 (sheet `power-input`, for the owner's review).** Converter by TI's procedure
  for 2 A: 600 kHz (162 k), 10 uH, 2 x 47 u, divider 53.6 k / 10.2 k for 5.00 V, compensation
  10 k, 15 n and 56 p, catch diode PMEG6030EP (C456127, SOD-128, 60 V, 3 A), roughly 0.8 W at
  6S and 2 A.
  - EN is left open, so the converter runs down to about 4 V and a weak 2S battery never
    switches it off by a threshold of ours. Below about 5.5 V its output follows the battery.
  - The compensation does not count the 100 u behind the switch; that makes the loop slower.
    Check the load step on the first board.
  - Diode and LED symbols have pin 1 = cathode, as KiCad's footprints and LCSC do (changed 2026-12-28; the
    numbers are hidden, no wire moved).

## ESC connection

**Decided (owner, 2026-12-26):** the usual 8-pin connector, and **solder pads for the same eight
signals as well**, as on the ESC itself: some people solder every wire.

- Signals: VBAT, GND, CURR, TELEM, M1 to M4.
- Proposed: pads in a row at the board edge, in the same order as the connector, each with its name on
  the silkscreen. The traces run through the pads to the connector, so the motor signals have no
  branches.
- The connector may stay unfitted when the wires are soldered.
- The pin order of ESC connectors differs between makers. **Ours: `G V 1 2 3 4 C T`**, as the Flywoo GOKU
  G45M on hand is wired on the bench. Its manual lists the pads in this order but says that the maker does
  not publish the order of the connector: compare the cable before the first use, `V` is battery voltage.

## Pin plan

**The prototype's pins cannot be copied.** The six motor lines now sit on
`PWR_GPIO[18..23]`, which are pins 51 to 56. On the Duo those same pads carry
the IMU (SPI2, which has no other pads) and the Linux console. The motor lines
must also be the only outputs of the `PWR_GPIO` port, so pins 35, 40, 41, 43,
44 and 47 to 49 cannot be GPIO outputs (LEDs, resets). Other functions and
inputs are fine there.

**Decided (owner, 2026-12-26):** the assignment below. IMU on SPI1, so the 2-lane
camera keeps the Duo's proven wiring; the 1-lane camera is unproven either way;
JTAG is attachable.

| Function | Pins | Pad function | Level |
| --- | --- | --- | --- |
| Motors 1-4 | 51, 54, 55, 56 | `PWR_GPIO_18`, `_21`, `_22`, `_23` | 3.3 V (`VDDIO_SD1`) |
| UART3 for a sensor board, or outputs 5-6 (motor or servo) | 52, 53 | `UART3_TX`, `UART3_RX`; `PWR_GPIO_19`, `_20`; servo: `PWM_5`, `PWM_6` | 3.3 V (`VDDIO_SD1`) |
| CRSF | 18, 19 | `UART0_TX`, `UART0_RX` | 1.8 V |
| GPS (proposed); debug connector: TMS, TCK | 26, 27 | `UART1_TX`, `UART1_RX`; JTAG | 1.8 V |
| Debug connector: TDI / console TX, TDO / console RX | 28, 29 | JTAG or `UART2_TX`, `UART2_RX` | 1.8 V |
| External I2C, small core: compass, dToF (proposed) | 43, 44 | `IIC4_SCL`, `IIC4_SDA` | 1.8 V, translated to 3.3 V |
| ESC telemetry in | 47 | `PWR_UART0_RX` | 1.8 V |
| IMU data out, in, clock | 62, 63, 64 | `SPI1_SDO`, `SPI1_SDI`, `SPI1_SCK` | 1.8 V |
| IMU select | 65 | `XGPIOB_26` | 1.8 V |
| IMU interrupt | 48 | `PWR_GPIO_1`, input | 1.8 V |
| Internal sensor I2C, small core: barometer | 83, 84 | `IIC1_SDA`, `IIC1_SCL` | 1.8 V |
| Camera I2C, Linux: both cameras | 85, 86 | `IIC2_SDA`, `IIC2_SCL` | 1.8 V |
| Camera clocks | 88, 87 | `CAM_MCLK0`, `CAM_MCLK1` | 1.8 V |
| 2-lane camera | 76-81 | `MIPIRX0..2`, clock on pair 1 | |
| 1-lane camera | 72-75 | `MIPIRX3..4`, clock on pair 3 | See `cameras.md` |
| Current, battery voltage | 59, 60 | `ADC1`, `ADC2` | 1.8 V, dividers |
| SD card signalling voltage | 30 | `XGPIOA_30` | 1.8 V |
| Small core status LED | 67 | `XGPIOB_23` | 1.8 V |
| SD card | 6-8, 10-12, 14; power 15 | `SDIO0` | 1.8 V |
| Core voltage | 58 | `PWM_0` | 1.8 V |
| Audio | 2, 4; enable 17 | | |
| Wi-Fi and camera supplies, camera resets, USB switch, Linux LED (see "Control signals") | 20-25 | `XGPIOA` | 1.8 V |
| VBUS detect | 35 | `PWR_GPIO_24`, input | 1.8 V, divider |
| Board revision | 49 | ADC VIN1, divider | 1.8 V |

- **DShot is made by the 8051 core** (`dshot-core` in the workspace); the small core only gives it
  the throttle values and reads the replies. At every frame the 8051 writes whole 32-bit words
  to the port's data and direction registers, so it must be the only one with outputs on
  `PWR_GPIO`. Inputs and pins switched to another function are not affected.
- **UART3 or outputs 5 and 6 (decided, owner, 2026-12-28; replaces the decision of 2026-12-26 to use them for motors or servos only):**
  a fourth UART for a sensor board is worth more. UART3 is only on pins 52 and 53 here, the other pins that carry it are taken, so motors 2 to 4
  moved to 54 to 56. Net names stay `M5` (52, TX) and `M6` (53, RX). Software picks the use; for DShot or a servo (`PWM_5`, `PWM_6`; read, not tested)
  the pads work as before. A pin switched to another function is out of the 8051's set of lines, whose pin map has to follow this change.
  - UART3 has no interrupt on the small core (Read): poll it there, or read it from Linux. Not tested.
  - Read, pin list: both pins are driven high at reset, against the TX of a sensor on pin 53. So `R63` is 1 k (owner), `R62` 100 ohm.
  - Pads `G 4V5 RX TX`, the order of the GPS and receiver pads (owner, 2026-12-28): many sensor boards (optical flow, lidar) have their own
    processor, take 5 V and send on a UART. The line is 3.3 V: no 5 V signal on RX. Their current adds to the 4V5 load. Servo power from outside.
- **Differs from the Duo's camera wiring in one signal:** the reset leaves pin
  84 for a GPIO, because 84 is needed for the sensor I2C. Data, clock pair, I2C
  and `CAM_MCLK0` are the same. Resets are 1.8 V, as the
  cameras need.
- Pin 67 is also the core-select strap: pulled down for the A53. Its LED goes through a
  transistor. Pin 30 is pulled down at reset, and low means 3.3 V card signalling.
- **ESC telemetry stays (owner, 2026-12-26):** AM32 should report on it. Measured: the wire and its
  joints on the bench are good, and the line is low only while the ESC is powered, so the cause is on
  the ESC's side: probably its AM32 version, which drives the wrong pin (bench log). The F421 driver
  drives the line high itself when idle or uses the chip's pull-up, so a missing pull-up is not the cause.
  The board has 10 k all the same, for other ESCs (see "Connectors page").
- ESC telemetry uses the always-on domain's own UART (Read: interrupt 49 on the
  small core). Unproven, but nothing depends on this signal.
- **I2C is split by the core that uses it (decided, owner, 2026-12-26):** all sensors are read
  by the small core, the cameras are set up by Linux, and two cores must not drive one I2C
  controller. So I2C1 and I2C4 are the small core's and I2C2 is Linux's.
- **Three buses, no mux (owner, 2026-12-26):**
  - Cameras share I2C2, all at 1.8 V. Their addresses differ (see the table). Both cameras
    must be powered together, so that an unpowered one cannot hold the bus.
    To cut one off, unplug its flex.
  - Internal sensors on I2C1, powered from 1.8 V: the barometer, VDD and VDDIO.
    Test points on SDA and SCL, to try another part by hand. No EEPROM (owner, 2026-12-26):
    offsets are calibrated after each reflash and parameters are on the SD card; the serial
    number comes from the SoC's fuses, as already done on the CV1800B Duo.
  - External I2C on its own controller, so a cable fault cannot reach the barometer.
    Proposed: I2C4 on 43 and 44 through a PCA9306 (Read: 1.8 V to 3.3 V, no direction pin,
    400 kHz; pull-ups on both sides).
  - Price of I2C4: the GPS moves to UART1 on 26 and 27, shared with JTAG. Proposed: about
    1 k in series between the GPS input buffer and pin 27, so that a debug probe can override
    it. The GPS does not work during a debug session; the console does.
  - Pin 44 is also the power button; its 7-second reset is off by default (Read).
  - The SoC's I2C is specified for 100 and 400 kbit/s only (Read, manual).
- The real-time core's text log has no pin in this plan.
- Every signal to an external connector is 1.8 V at the SoC, except the motors: see
  "Buffers on external signals".

### SoC page

**Drawn, 2026-12-26 (sheet `soc`, for the owner's review).** All 89 pins compared with the table above.

- Signal names used by the other pages are the global labels on this sheet. `CAMD_` is the down
  camera, `CAMF_` the front one, `SENS_` the internal sensor I2C, `EXT_` the external one.
- Front camera: clock on pair 4 (72, 73), data on pair 3 (74, 75). Read, manual 19: the second
  camera port's clock and data lanes are chosen by registers. Not tested.
- Decoupling values from Sophgo's reference board, plus 100 nF for each 1.8 V supply pin.
- Crystal X322525MOB4SI (C9006), 12 pF load, so 18 pF to ground on each side with about 3 pF
  of stray capacitance assumed.
- Reset: TS-1088 button (C720477), 10 k to 1.8 V and 100 nF, about 1 ms at power-up. Both
  reference boards tie the pin straight to 1.8 V. Not tested.
- **Two plain status LEDs, both kept (owner, 2026-12-26);** no addressable RGB LED: no pin left for it.
- LEDs from 3.3 V through HL1/2, R30/31 (1 k) and the collectors of VT1.1/VT1.2, one Nexperia PUMH13,115 (C426875, SOT-363; owner, 2026-12-29). Its 4.7 k input and 47 k base-emitter resistors retain the pull-down on core-select strap 67. Linux: B2, E1, C6; RT: B5, E4, C3. [NXP data sheet, rev. 4, tables 1–2](https://www.datasheetarchive.com/datasheet/PUMH13/NXP-Semiconductors?term=pumh13&version=1). LED types not chosen; forward voltage 2.2 V or less.
- M1 to M4 on pins 51, 54, 55, 56 in that order; may be reordered among these for the layout, the order
  is set in software. Pins 52 and 53 are UART3.

### Test points

**Drawn on the three finished sheets (owner asked for more, 2026-12-26).** Bare pads, symbol `XT_Pad`.

- Power input: `VBAT`, `5V`, `4V5`, and a ground hole for a scope clip.
- SoC power: `VDDC`, `1V8`, `1V35`, `3V3`, `CORE_PG`, `PWR_SEQ2`, `PWM0_BUCK`, ground.
- SoC: `PWR_SEQ1`, `BOOT`, `WIFI_PWR_EN`, `USB_SEL`, ground.
- Proposed for the pages to come: the IMU's five signals, `SDA` and `SCL` of the sensor and camera
  buses, the card supply and the card signal supply. In-line pads on the camera pairs.
- None on the SD card data lines, the crystal and the regulators' feedback pins.
- If the layout gets tight, the sensor and I2C points go first, the supplies last.

### Storage page

**Drawn, 2026-12-26 (sheet `storage`, for the owner's review).**

- Card supply: TPS22919, C2149796, with its output discharge connected.
- **Order for the driver:** set pin 30 low (3.3 V) first, then switch the card off with pin 15. With 1.8 V
  still selected the translator stays powered from `1V8` and feeds the unpowered card through its lines.
- **R38 is not fitted (2026-12-26, see the measurement below).** Pin 15 drives ON through 1 k (R37); R38, 10 k from ON to 1.8 V, keeps its place only.
- No 1.8 V signalling until a reset is shown to cut the card.
- **Pin 15 is a strap for the polarity of the card's power signal.** Read, SG2002 manual: `conf_info` (0x03000004) bit 27 is
  the pin's level at reset, `sd_ctrl_opt` (0x03000294) bit 16 the polarity: 0 high = card on, 1 low = card on. Sophgo's
  drawing gives the pin as pulled down, then driven high or low.
  - **Measured, 2026-12-26, Duo 256M, two power-ons:** pin open: 0x5700010B and 0x00000000; pin pulled up by the GY-91's
    `SDA` resistor (jumper GP7 to GP14): 0x5F00010B and 0x00010000. The polarity follows the pull-up. Our loader and kernel
    sources do not write that register, so the chip or its boot ROM does it.
  - **Measured, 2026-12-26, logic analyser on GP14, with the strap at 1:** the pin is high for 14.8 ms (1.015 to 1.030 s after a warm
    restart, 1.125 to 1.140 s after power-on), then **driven low until U-Boot makes it an input** at about 1.45 s. The first-stage
    loader starts at 1.21 s and reads U-Boot until 1.37 s (its own time records). That fits polarity 1, low = card on: a
    power cycle of 15 ms, then on.
  - **The analyser changes the strap.** With it connected and the jumper off, the strap read 1 after the power-on and the chip read the pin as
    high while the analyser showed low: it seems to pull the line up weakly (inference). So the recordings with "pin open"
    count as strap 1, and strap 0 was only seen with a multimeter (below).
  - **Consequence: R38 must not be fitted.** Fitted, it sets the strap to 1, the ROM drives low while the card is read, and through R37 (1 k) that leaves about
    0.16 V at the TPS22919's active-high ON (off below 0.35 V): no boot from SD.
  - **Without a pull-up (measured with the owner, 2026-12-26, multimeter only on GP14):** after power-on the pin goes to 3 V for a moment, then
    back to 2 mV; the same start reads 0x5700010B and 0x00000000: strap 0, high = card on. The length was not measured; far longer
    than 15 ms, since the meter caught it, so most likely from about 1.03 s until U-Boot takes the pin at 1.45 s.
  - Then the TPS22919 needs no other change, and a reset cuts the card.
  - **For our U-Boot on r1:** its pin table makes pin 15 a GPIO input on the Duo; on r1 that would switch the card off. Leave the pin
    with the SD controller, or drive it high in the same step.
  - An inverting transistor (PDTC143ZT) is no way out: its input resistors pull the strap to 0.

### USB and Wi-Fi page

**Drawn, 2026-12-26 (sheet `usb-wifi`, for the owner's review).**

- USB switch: TS3USB221A, C128396. Select needs 0.46 x VCC, 1.52 V at 3.3 V (Read), so 1.8 V drives it
  directly. High = connector. With more margin: FSUSB42UMX, C11145, 1.3 V.
- USB-C connector: HRO TYPE-C-31-M-12, C165948; KiCad has the footprint.
- Wi-Fi supply: TLV62569PDDC, as for the SoC rails. Its enable needs 1.2 V at most (Read), so pin 22 drives it.
- VBUS detect: 22 k / 10 k, 1.56 V at 5 V (computed); the pin's own pull-down lowers it a little.
- The Wi-Fi module is `A1`: `A` is the prefix for modules.

### Sensors page

**Drawn, 2026-12-26 (sheet `sensors`, for the owner's review).**

- IMU supply: LP5907MFX-2.8, C186700, SOT-23-5 (5,611 in stock, 0.50 USD on 2026-12-26), from `4V5`. The
  same part is meant for the cameras' analog supply (decided earlier: 2.8 V, one part number for all
  sensors). Read: 6.5 uV noise, 82 dB rejection at 1 kHz.
- Second source with the same pins: TPS7A2028PDBVR. Flix2, which has the same IMU, uses it twice, for
  the IMU and for the camera (Read, [schematic rev. 4](https://quadcopter.dev/flix2rev4.pdf)). The JLCPCB
  index lists only a part with the suffix `-TP`, C49452003, with different data.
- Its enable is on the 1.8 V rail (Read: 1.2 V is enough), so the IMU's two supplies come and go together.
- **5.1 k, no 4.7 k (owner, 2026-12-26):** fewer part numbers, the USB CC resistors are 5.1 k already. The
  barometer's data sheet asks for 5 k or more. Rise time at 400 kHz, limit 300 ns, estimated: 130 ns at 30 pF.
- The internal bus is `INT_SCL` and `INT_SDA`, the external one `EXT_SCL` and `EXT_SDA`.
- Pull-ups: 5.1 k on both 1.8 V buses, 2.2 k on the external 3.3 V side (estimated 190 ns at 100 pF). A compass or distance sensor
  module usually has its own as well.
- PCA9306DCU (VSSOP-8), C33196, wired as TI shows: VREF2 and EN joined, 200 k to 3.3 V, 100 n.

### Connectors page

**Drawn, 2026-12-26 (sheet `connectors`, for the owner's review).**

- ESC: JST SH 1.0 mm, SM08B-SRSS-TB (C160407), and a row of eight pads.
- **Motor lines (owner, 2026-12-26): 100 ohm in series, no ESD protection,** as on common flight controllers.
- UART3, or outputs 5 and 6: pads `G 4V5 RX TX`, no connector (owner); 1 k in series on RX, 100 ohm on TX.
- **No ESD protection on this page (owner, 2026-12-26):** only USB has it.
- 100 k to 3.3 V on the receiver and GPS inputs of the buffer: they must not float when nothing is connected
  (Read, TI).
- **10 k on the ESC telemetry input.** Four ESC processors share the wire in single-wire mode. Read, AM32 source:
  the STM32G071 version has an open-drain output with only the chip's own pull-up; the AT32F421 version, as
  on the G45M, drives both ways while sending. Computed at 100 pF: 2.2 us rise, with 100 k it would be 22 us,
  longer than a bit at 115200 baud (8.7 us).
- Out of the SoC: SN74LV1T34DCK (C78541). Read: 1.37 to 1.39 V is a high level at 3.3 V supply, so 1.8 V is enough.
  The Schmitt buffer used for the inputs does not fit here: at 3 V supply it needs up to 1.87 V (Read).
- External I2C: four pads, no connector (owner, 2026-12-26), in the Qwiic order `G 3V3 SDA SCL`, for a distance
  sensor on a breakout. The same bus as on the GPS pads, which have no 3.3 V.
- Debug: seven pads `RST 1V8 G TMS TCK TX RX`, no connector; 2.0 mm pitch, for a 7-pin spring clip (owner, 2026-12-28). `TX` and `RX` are the console (UART2) and also TDI and TDO; 1.8 V, straight from the SoC.

### Cameras page

**Drawn, 2026-12-26 (sheet `cameras`, for the owner's review).**

- Connectors: FH34SRJ-24S-0.5SH(50), C324726, for both cameras.
- Supplies, all SOT-23-5, one symbol: 2.8 V LP5907MFX-2.8 (C186700, as for the IMU), 1.8 V LP5907MFX-1.8 (C92498), 1.2 V
  TPS7A2012PDBVR (C2864597; the LP5907 for 1.2 V costs 0.64 USD, 1,358 in stock).
- Load, read in the sensors' data sheets, both cameras: 2.8 V 50 mA, 1.8 V 40 mA, 1.2 V 52 mA. Computed: about 0.14 A
  from 3.3 V, 0.11 A from 4V5.
- **Differs from the power tree:** the cameras' 1.8 V comes from 3.3 V through a regulator, not from the 1.8 V rail through a
  switch. A shorted flex then meets the regulator's limit (Read: 0.5 A typical) and does not pull down the SoC's
  1.8 V. The 1.2 V regulator runs from the cameras' 1.8 V and starts after it, as the OV9281 wants.
- Switched off, the regulators discharge their outputs (Read, TI).
- I2C pull-ups 5.1 k to the cameras' 1.8 V, so an unpowered camera is not fed through them.
- 100 ohm in series with each camera clock, at the SoC.
- **No 0 ohm links in SDA and SCL** (they were proposed): unplugging the flex does the same.
- Contact 8 of the OV9281 (`PWDN or NC`) stays open: the chip has no such pin.

### Audio page

**Drawn, 2026-12-26 (sheet `audio`, for the owner's review).**

- Amplifier: PAM8302AASCR, C113367, MSOP-8 (11,081 in stock, 0.32 USD). Its shutdown input needs 1.2 V (Read), so pin 17
  drives it.
- Read: the SoC's output swings 1.55 Vpp at full scale. 22 k in front of the amplifier's own 10 k give 13.4 dB; computed
  0.8 W into 8 ohm, 1.7 W into 4 ohm, no clipping at 5 V. With 10 k in place of 22 k full scale would clip.
- The amplifier's second input goes through the same parts to the SoC's ground, so noise between the two grounds cancels.
- No ferrite filter on the speaker wires: keep them short and twisted.
- Microphone supply: 1.8 V through 100 ohm and 10 u, with 100 n at the microphone.
- Microphone coupling: 100 n. Read: the SoC's input resistance falls from 20 k at 0 dB to 2.5 k at 18 dB, so the
  corner moves from 80 to 640 Hz.

### Control signals

**Decided (owner, 2026-12-26).** Eight signals and seven free pins on port A (20 to 25, 30), so one
input goes to pin 35. Nothing is left over on port A after this.

| Signal | Pin | At reset (Read) | Effect at reset |
| --- | --- | --- | --- |
| SD card signalling voltage | 30 | Pulled down | 3.3 V, as needed. Also 5.1 k to ground (4.7 k on the Duo) |
| Camera supplies on | 21 | Driven low | Off |
| Down camera reset | 20 | Pulled down, then driven high | Cameras are off; 10 k in series limits the current into the unpowered sensor |
| Front camera reset | 24 | Pulled up | Held low by an external 5.1 k to ground |
| Wi-Fi supply on | 22, boot strap | Pulled up | On |
| USB switch | 23, boot strap | Pulled up, then driven high | High = USB connector, for loading over USB |
| Linux status LED | 25 | Driven high | Lit: a sign of power |
| VBUS detect, input | 35 | Pulled down | Divider from VBUS; read by polling |
| Small core status LED | 67 | Pulled down | Off; through a transistor, so it does not disturb the core-select strap |

- **Idea for a later revision, not r1 (owner, 2026-12-30):** move slow signals to an I2C expander on the Linux bus. Pins 20 to
  25 are the complete 4-bit eMMC port (Read, pin list), so this would make room for soldered storage or a boot flash. To check then:
  the straps on 22 and 23, and safe levels until Linux sets the expander. It does not free the second SDIO port (51 to
  56): motors and UART3 are there.
- **Pins 22 and 23 are the boot device straps** (see the reference designs table) and must both
  read high at reset. So they drive only high-impedance inputs (regulator enable, switch
  select), with no pull-down and nothing that can hold them low. Corrected after the
  owner's approval: down camera reset and Wi-Fi supply changed places.
- **One GPIO port, one core with outputs (rule, owner, 2026-12-26).** A port has a single output register for all its pins and no
  separate set and clear registers (Read, manual 21.5.4), so two cores writing one port can
  undo each other's change. The IMU select (65) is on port B, so the SD voltage moved from
  pin 67, also port B, to pin 30. Outputs now: port A
  Linux, port B the small core, `PWR_GPIO` the 8051.
- Pin 35 (`GPIO_ZQ`) is an input here. The Duo grounds it and Sophgo's board leaves it open; both
  run, so a divider to ground should do. Not tested.
- The reset levels of 20 to 25 come from the eMMC and flash functions of these pads. To check
  on the Duo with a meter or analyser, during boot from SD and in USB loading mode.
- No pin for the M8812EU2's reset: a test point.
- If one more output is needed: both camera resets on one pin. Not motor outputs 5 and 6.

### Buttons

**Decided (owner, 2026-12-26):** a reset button only. No boot button on `protos-r1`: the SD card
can always be taken out and written elsewhere. A boot button is reserved for later boards.

- Proposed: the button pulls `PWR_RSTN` (39) low; the pin is 1.8 V with a pull-up inside (Read).
  The Duo resets by pulling pin 38 low instead.
- For the later boot button (Read): `UART0_TX` (18) low at power-up is the ROM's failure mode; it
  is the receiver's line here, so a test point on it now is enough.

### Board revision

**Decided (owner, 2026-12-26):** a resistor divider from 1.8 V on the spare ADC input, pin 49,
so that the board tells its revision itself, readable in the first boot stage. No EEPROM and
no straps shared with other functions. Values must work with 10 % resistors.

| Level | `R32`, to 1.8 V | `R33`, to ground | Share of 1.8 V | At the pin | Worst case | Use (proposed) |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | not fitted | 4.7 k | 0.000 | 0.00 V | 0 to 0.02 | Not valid: also reads so with no resistors |
| 1 | 33 k | 3.9 k | 0.106 | 0.19 V | 0.068 to 0.146 | **r1** |
| 2 | 6.8 k | 2.2 k | 0.244 | 0.44 V | 0.189 to 0.303 | r2 |
| 3 | 5.6 k | 3.9 k | 0.411 | 0.74 V | 0.343 to 0.480 | r3 |
| 4 | 3.9 k | 5.6 k | 0.589 | 1.06 V | 0.520 to 0.657 | r4 |
| 5 | 2.2 k | 6.8 k | 0.756 | 1.36 V | 0.697 to 0.811 | r5 |
| 6 | 4.7 k | 39 k | 0.892 | 1.61 V | 0.852 to 0.930 | r6 |
| 7 | 4.7 k | not fitted | 1.000 | 1.80 V | 0.98 to 1 | Reserved |

- LCSC, 0402, 1 % (stock checked 2026-12-28): 2.2 k C25879, 3.9 k C51721, 4.7 k C25900, 5.6 k C25908, 6.8 k C25917,
  33 k C25779, 39 k C25783. For a new revision change `R32` and `R33`, value and LCSC number, and the text next to them.
- Calculated for both resistors 10 % off in opposite directions plus 2 % of full scale for the
  ADC (assumed). Between neighbouring levels at least 4 % of full scale stays free. A reading
  in a gap means a fault, not the nearest revision.
- The ADC must use the 1.8 V supply as its reference (`reg_saradc_vrefsel` = 1), so that
  supply errors cancel out.
- The pad's pull-down is on at reset (about 87 k, 51 to 169 k, Read) and must be switched off
  first: it shifts the middle levels.
- 100 nF at the pin. This ADC is the always-on domain's, at `0x0502C000`. Nothing in our
  first-stage loader reads it yet; not tried on the bench.

### Analog inputs

**Direction (owner, 2026-12-26):** use the SoC's own ADC. Read: 12 bit, up to 320 k conversions
per second. The full scale is not stated for the internal reference; with the 1.8 V supply as
reference one step is 0.44 mV.

- Both signals are strong (owner): the battery comes through a divider, the current from the
  shunt amplifier on the ESC. That output is made for the 3.3 V ADC of usual flight
  controllers, so **it needs a divider too**: about 1:2, which brings 3.3 V to 1.65 V. One step
  is then 0.88 mV at the ESC's output, about the same as a 12-bit ADC on 3.3 V.
- The 4 to 19 mV measured on the bench were without propellers, so at very little current.
- **Protection (owner, 2026-12-26: back EMF of the motors can be high).** The pins take 1.98 V at
  most (Read). Proposed:
  - Battery: 2 x 110 k in series / 10 k, ratio 1:23. Two resistors on the high side (owner, 2026-12-30): twice the creepage distance, half the voltage on each,
    and one of them shorting does not put the battery on the pin. A full 6S gives 1.10 V, and the 42 V to which a 6S TVS diode
    limits a spike gives 1.83 V, so the divider alone keeps the pin safe. One step is 10 mV at
    the battery. The ratio 1:15 first planned would give 2.6 V at 42 V.
  - Current: 10 k / 10 k, so 3.3 V gives 1.65 V. With the battery on this contact by mistake, the
    10 k limits the current to about 2.3 mA.
  - Both: a low-leakage diode pair (BAV199W, SOT-323, C260860) to 1.8 V and ground behind the divider, then 1 k in
    series and 100 nF at the pin. The diodes alone hold only about 2.4 V, so they are the second
    line; the 1 k limits what reaches the chip.
- Each input: 100 nF at the pin. Average in
  software. The current scale is a parameter, set against a known load.
- No amplifier and no external ADC.

### I2C addresses

7-bit addresses. No two parts on one bus collide.

| Bus | Part | Address | Source |
| --- | --- | --- | --- |
| I2C1 | SPA06-003 barometer | 0x77; 0x76 with SDO pulled to ground | Data sheet |
| I2C4 | VL53L5CX | 0x29 (ST writes 0x52, the 8-bit form); can be changed | Data sheet |
| I2C4 | VL53L7CX, VL53L8CX | 0x29 | ST's driver headers |
| I2C4 | Compass QMC5883L | 0x0D | PX4 driver |
| I2C4 | Compass IST8310 | 0x0E; 0x0C seen by one GPS reviewer | PX4 driver; web |
| I2C4 | Compass QMC5883P | 0x2C | Web (Adafruit) |
| I2C2 | SC2336 | 0x30, set by its SID pin, pulled down inside | Data sheet, Sophgo driver |
| I2C2 | OV9281 | 0x60 with SID low, 0x10 with SID high; also 0x70 by default | OmniVision specification |

The IMU is on SPI and has no address here.

### Debug connector

- Read: the manual calls this pad group "CA53 JTAG (2W), RISCV JTAG (4W)". In
  the mux names `CV_` is the A53 and `CR_` is RISC-V. JTAG is the reset
  default of pins 26 to 29, so a probe can attach before any software runs.
- The A53's 2-wire port leaves pins 28 and 29 for the console, so both work
  together. A 4-wire session takes the console's pins; SSH remains.
- Brought out: 1.8 V reference (`VDDIO_SD0_EMMC`), ground, the four signals and reset (owner, 2026-12-28): `PWR_RSTN`, the net of
  the reset button. A probe or a serial adapter can restart a stuck board; pull it low only. It resets the whole chip (Read), so whether a
  probe stays connected during reset is not known. Test point `XT15` is gone, the pad replaces it.
- The signals are 1.8 V: the probe and the USB serial adapter must be 1.8 V types.
- **Not known:** whether the small C906 can be reached while the A53 is the
  main core, whether "2W" is ARM's SWD, and whether the chip's debug firewall
  is open. The first two decide whether this connector helps with the
  real-time firmware. Testable on the Duo: header pins 4 (`GP2`, TMS), 5
  (`GP3`, TCK), 1 (`GP0`, TDI) and 2 (`GP1`, TDO).

### Small core interrupts

Read (firmware header and vendor spreadsheet): UART0 30, UART1 31, I2C0-4 32 to
36, SPI0 37, SPI1 38, GPIO A-D 41 to 44, `PWR_GPIO` 48, always-on UART 49. SPI2,
SPI3 and UART2-4 have none. The SG2002 manual counts SPI from 1 in its interrupt
tables: its "SPI2" is our SPI1.

## Parts

**Rule (owner, 2026-12-26):** most parts should be stocked by LCSC or JLCPCB, so
they are bought off the shelf. The SG2002 is the exception: the owner buys a
small lot through another service, whose manager offered to help.

**Price against quality (owner, 2026-12-26):** at these volumes cents do not
matter; genuine, good-quality parts matter more, in balance with the price (5
times the price for a small gain is too much). No clones.

### IMU

**Decided (owner, 2026-12-26):** TDK ICM-40609-D, LCSC C5360621, on SPI1 at 1.8 V I/O. TDK sells it
for drones, it is cheap and stocked, Betaflight supports it, and Flix's driver
library has had a driver since 2026-07, which helps the Flix port. The
ICM-42688-P has lower noise but costs five times as much, which the owner, paying
out of pocket, does not accept.

Stock and unit price are from a third-party index of the JLCPCB catalogue
(jlcsearch, 2026-12-26); check them at LCSC before ordering.

| Part | LCSC | Stock | USD | Gyro noise, mdps/rtHz | Betaflight's position |
| --- | --- | --- | --- | --- | --- |
| ICM-40609-D | C5360621 | 5575 | 3.9 | 4.5 | supported |
| ICM-42688-P | C1850418 | 3157 | 20.0 | 2.8 | recommended for new designs |
| IIM-42652 | C2988404 | 2043 | 12.4 | not checked | supported |
| BMI088 | C194919 | 7219 | 6.8 | not checked | not supported |
| LSM6DSV32X | C22461202 | 3730 | 4.4 | not checked | supported since 2026-09, disputed |
| LSM6DSV16X | C5267406 | 2867 | 3.6 | 2.8 | removed 2026-05 for performance; its build flag is back since 2026-09 |
| BMI270 | C2836813 | 5668 | 2.4 | 7 | not recommended |
| ICM-45686 | none | 0 | | 3.8 | supported |
| LSM6DSK320X | none | 0 | | not checked | the alternative to the ICM-42688-P |

- What autopilots use (Read from the board definitions, 2026-12-26; one board
  often lists several parts, for redundancy or for revisions). PX4, 119 boards:
  ICM-42688-P 50, BMI088 48, ICM-20602 34, ICM-45686 22, IIM-42653 12, LSM6DSV 9,
  BMI270 7. ArduPilot, 288 boards: the TDK driver that covers ICM-426xx, 456xx and
  40609 on 186, BMI088 66, BMI270 39.
- Data sheet noise does not settle it: the LSM6DSV16X equals the ICM-42688-P
  there, yet Betaflight's developers dropped it.
- Avoid C46550687 (HXY) and C54308212 (TOKMAS): other makers' parts sold under
  the ICM-42688-P number, about 3.5 USD. No test of them was found.
- The ST part and the ICM-45686 share the 14-pin 2.5 x 3 mm package and, as far as
  read, the SPI, supply and INT1 pins. The ICM-42688-P's own pin table was not
  read (only page 1 of its data sheet was available): check it before drawing.

#### ICM-40609-D connections

Read from the data sheet, DS-000330 rev. 1.2 (in the workspace's `datasheets/`).
Drawn on the sheet `sensors`.

| Pin | Signal | Connection |
| --- | --- | --- |
| 23, 24, 9, 22 | SCLK, SDI, SDO, nCS | SoC pins 64, 62, 63, 65 |
| 12 | INT1 | SoC pin 48, data ready |
| 19 | INT2 / FSYNC | Test pad |
| 13 | VDD | 2.8 V regulator of the IMU, LP5907; 0.1 uF and 2.2 uF |
| 8 | VDDIO | 1.8 V; 10 nF |
| 18, 11, 20 | GND, RESV, RESV | Ground |
| 1-7, 10, 14-17, 21 | NC | Leave open |

- VDD and VDDIO are separate, 1.71 to 3.6 V each, so 2.8 V and 1.8 V are allowed.
  Supply noise limit: 10 mV peak to peak. The 6-axis current is 0.77 mA.
- SPI up to 24 MHz, modes 0 and 3. Gyro +-2000 deg/s, 4.5 mdps/rtHz;
  accelerometer +-32 g, 100 ug/rtHz; both to 32 kHz output rate.
- No external clock input: pin 19 is only INT2 or FSYNC. The ICM-42688-P's clock
  feature (used on the SpeedyBee V2) is not available here.
- FSYNC could time-stamp a camera frame sync in the IMU data. No SoC pin is needed
  for that, but whether our cameras give such a signal is not known.
- For firmware: `INT_ASYNC_RESET` (register 0x64, bit 4) must be cleared or the
  interrupt pins do not work properly; at 4 kHz and above the 8 us pulse and no
  de-assert time are required.

### Barometer

**Decided (owner, 2026-12-26):** Goertek's SPL/SPA family, not the Bosch BMP581:
above the dToF's range errors of tens of centimetres do not matter, so lower
noise is not worth paying for.

**Part:** SPA06-003, LCSC C30589048 (59,726 in stock, 0.74 USD on 2026-12-26). The
SPL06-001 is obsolete; the SPL07-003 (C3253727, 23,888, 0.88 USD) is the fallback.

Read from the data sheet, version 2.0 (in the workspace's `datasheets/`; it is marked
confidential, so do not commit or publish it). Drawn on the sheet `sensors`.

| Pin | Signal | Connection |
| --- | --- | --- |
| 4, 3 | SCK, SDA | Sensor I2C, SoC pins 84 and 83, pull-ups 5 k or more to 1.8 V |
| 5 | SDO | Open: address 0x77 (0x76 if pulled to ground) |
| 2 | CSB | 1.8 V, which selects I2C |
| 8 | VDD | 1.8 V, 100 nF (range 1.7 to 3.6 V) |
| 6 | VDDIO | 1.8 V, 100 nF |
| 1, 7 | GND | Ground |

- Noise 0.5 Pa typical, 1.2 Pa maximum at 28 ms a reading; 0.3 Pa at 105 ms. Drift
  +-0.5 Pa/K (about 4 cm per degree). Range 300 to 1100 hPa. The BMP581 has 0.15 Pa
  at 46 Hz and the same drift.
- For firmware: identity register 0x0D reads 0x11, the value Betaflight also
  expects from the SPL07-003; the SPL06-001's driver lacks the coefficients c31 and
  c40 this part needs.
- **On I2C, not SPI (owner, 2026-12-26):** the data is slow, the IMU keeps SPI1 to
  itself, and the bus is needed for the dToF anyway. SPI would need another chip
  select, and spare pin 49 cannot be an output (it is in the motor lines' GPIO
  port). The part also starts in I2C mode until its CSB goes low, which on a shared
  bus may disturb the IMU at power-on, as suspected with the prototype's GY-91.
- Proposed, layout: away from the SoC's heat, the board edges, prop wash and the
  motor lines; leave room for foam over it, shared with the microphone (see "Microphone").
- Proposed, firmware: reject readings outside 300 to 1200 hPa and sudden jumps, not
  only bus errors. Measured 2026-12-26 on the owner's Flywoo F405 (Betaflight
  2026.6.2, at rest on USB): altitude from -753 m to +7716 m within 20 s with 0
  I2C errors reported.

### Magnetometer

**Direction (owner's view, 2026-12-26):** none on the board; motor and ESC currents
would disturb it, and most current flight controllers of this class have none. Bring
I2C out on the GPS connector for a GPS module with a compass, which can sit
away from the currents. It is on the external I2C,
read by the small core.

### GPS

**On hand (owner, 2026-12-26):** Flywoo GOKU GM10 Nano V3.1, no compass. Flywoo also sells
GM10 versions with one.

- Read, web search (sellers' pages, not the maker's; nothing measured): u-blox M10 chip, 12 x 16 x 4.5 mm, 2.5 g,
  3.3 to 5 V supply, four pads: RX, TX, supply, ground. One seller gives 115200 baud.
- Compass versions, same kind of source: Nano V3 with compass (2.6 g), Mini V3 and Pro V3;
  Flywoo names the QMC5883L, one review of the Pro V3 found an IST8310. So software
  should detect the chip.
- **Decided (owner, 2026-12-26):** a row of six solder pads: `G`, `4V5`, `RX`, `TX`, `SDA`,
  `SCL`. The module on hand uses the first four. SDA and SCL are the external I2C, 3.3 V.
- To check before layout: the signal levels, and on a compass version where its I2C pull-ups go.

### dToF

**Direction (owner, 2026-12-26):** optional, off the board: an ST VL53L5CX, L7CX or
L8CX on an existing breakout. So `protos-r1` has solder pads, not the chip.

- Proposed: on the external I2C with the compass, read by the small core,
  at 3.3 V on the outside (common breakouts take 3.3 V; check the one used).
  Signals: supply, ground, SDA, SCL; INT and LPn if pins allow, else polled.
- The sensor needs its firmware loaded over I2C at every power-on (Read, SparkFun).

### Cameras

**Decided (owner, 2026-12-26):** down camera OV9281 (modules on hand) on the 2-lane
port, forward camera SC2336 on the 1-lane port, each on a 24-pin 0.5 mm flex connector.
Pinouts, checks and safeguards: [cameras.md](cameras.md).

For the power page: the cameras need 2.8 V, 1.8 V and, for the OV9281 only, 1.2 V,
switched and current-limited.

### Wi-Fi

**Decided (owner, 2026-12-26):** the BL-M8731BU3 on the board (RTL8731BU, the module on
hand that already runs on the bench; "8733" is only its driver's name). It must be
possible to solder a BL-M8812EU2 instead, which draws up to 1.8 A at 5 V.

Read (`datasheets/wifi/` in the private workspace, not here; the BU3's own data sheet is not
among them):

| | BL-M8731BU3 | BL-M8812EU2 |
| --- | --- | --- |
| Supply | 3.3 V +-0.2 V | 5.0 V +-0.25 V, ripple below 200 mV |
| Maximum | Not found for the BU3; 450 mA for its sister BL-M8731BU2; it declares 500 mA over USB | 1800 mA |
| Transmitting | BU2: 296 mA (5 GHz, 6 Mbit/s, 15 dBm) | 649 mA typical, 952 mA peak (one antenna, 29 dBm); 927 / 1510 mA (two, 27.5 dBm) |
| Receiving, or link up | BU2: 85 to 98 mA | 208 mA typical |
| Size | 13 x 12.3 x 1.9 mm (seller) | 32 x 32 x 3.5 mm, 18 pads, or an 11-contact flex connector |
| Signals | 1 GND, 2 NC, 3 VDD 3.3 V, 4 D-, 5 D+, 6 GND (OpenIPC) | 2 DP, 3 DM, 5 RESET (low active, 3.3 V, 47 k up), 6, 7 VDD5.0, 1, 4, 8 to 18 GND |
| Antenna | IPEX connector on the module (OpenIPC) | Two IPEX connectors |
| Mounting | 6 half holes, see "Footprints and part numbers" | **Not reflow** (its thermal pad suffers): solder by hand; needs a heat sink |

- The BL-M8731BU2 and BL-M8733BU1 have 22 pads: their footprint does not fit the BU3.
- **BU3 pin numbers confirmed (owner, 2026-12-26):** the module on the bench is soldered by
  [OpenIPC's pinout](https://docs.openipc.org/use-cases/fpv/net-cards/rtl8731bu/) and works.
- **BU3 pin 2 is not connected to the antenna on our version, the one with the IPEX connector** (Measured, owner, 2026-12-30:
  multimeter, no connection between pin 2 and the connector's centre contact). OpenIPC calls it NC too. On the sister
  BL-M8731BU2 pin 2 is ANT (Read), so on versions without IPEX it is probably the antenna output. A multimeter does not see a
  small series capacitor. So: a pad with no trace; top and L2 are free there, the bottom and L3 stay without copper right
  under the pad, because it costs nothing.
- The BU3 has no reset or enable pin: only its supply can restart it. So its regulator's
  enable goes to a GPIO (Proposed), which also saves power with a USB cable connected.
- 10 uF and 100 nF at its supply pin (Measured: without the 100 nF the board froze).

Consequences, all Proposed:

- **The M8812EU2 is fed from battery pads.** The owner has seen modules with a DC-DC
  "backpack" that takes battery voltage (2026-12-26), so our board needs no converter for
  it. To check before buying: input range up to 6S (25.2 V), 5.0 V +-0.25 V at 1.8 A or
  more (OpenIPC reports above 2 A at high power settings). A USB port cannot be relied on for 1.8 A. Nothing is lost: the SoC has one USB port, so
  with a data cable connected no Wi-Fi module works anyway (owner, 2026-12-26).
- A supply on the USB connector without data (charger, power bank) can still run the
  BL-M8731BU3, so VBUS alone must not force the switch to the connector; software decides.
- 5 V budget (estimate; SoC rails at their full budget, 88 % conversion): SoC 0.65 A,
  SD card 0.15 A, cameras 0.1 A, receiver and GPS 0.2 A, together about 1.1 A. Plus
  BL-M8731BU3 at 0.35 A: **1.4 A**. One converter for 2 A.
- The brief's idea to set the battery rail above USB so that the battery wins is not
  needed: a priority switch chooses the source, and the rail is set to 5.0 to 5.1 V.
- Pads for the M8812EU2: battery, ground, D+, D-. Its RESET has a pull-up on the module and stays open.
- The BL-M8731BU3 gets its own 3.3 V regulator for 1 A, apart from the SoC's 3.3 V.
- **One USB pair, two modules (owner, 2026-12-26):** the traces run through the M8812EU2's pads, then through two
  solder jumpers, closed by a trace, to the small module. For the M8812EU2 cut both; the small module can
  stay in place. The jumpers sit right behind the pads, so what is left of the trace is short.
- The M8812EU2 is as large as an AIO board, so it sits above or beside ours on short
  wires or its flex, not on a footprint inside our outline.

### Control receiver (ExpressLRS)

**Decided (owner, 2026-12-26):** no receiver on the board, only four pads at 2.54 mm pitch.
**The BETAFPV ELRS Lite is used, and no area is kept free for it (owner, 2026-12-28):** it is glued on with double-sided foam tape or
hangs on its wires. Its ceramic antenna is a little worse on the bench than a
module with an external one (owner), such as the HGLRC, which fits the same pads.

| | BETAFPV ELRS Lite, flat antenna (on hand, runs on the bench) | HGLRC ELRS 2.4G |
| --- | --- | --- |
| Size | 11 x 10 x 3 mm, 0.46 g (maker, by web search) | 11.2 x 12.5 mm, 0.6 g (dealers, for the RX-T version) |
| Antenna | Ceramic, on the module | External T antenna on an IPEX connector |
| Supply | 5 V | 5 V |
| Pads | 5 V, ground, TX, RX; order not recorded | G, V, T, R (owner) |

Proposed:

- Leave the receiver's boot pad reachable: with it grounded at power-on, the board itself
  can flash the receiver over its UART (Measured on the prototype).
- Pad order, seen from the side the module is glued to: `G`, `4V5`, `RX`, `TX`, named from
  the board's side as on any flight controller (T to RX, R to TX). It faces the HGLRC's
  G, V, T, R, so four straight jumpers fit and none cross.
- UART0, pins 18 and 19, is at 1.8 V, so both lines go through buffers. `UART0_TX` (18) must be high at reset; the receiver on hand
  does not pull it low (Measured).
- ELRS and the BL-M8731BU3 can both use 2.4 GHz. Run the Wi-Fi on 5 GHz in flight.

### USB connector and extension

**Decided (owner, 2026-12-26):** besides the USB-C connector, four solder pads for an
extension cable, `5V`, `D+`, `D-`, `G`, so that the connector can move out of the body to
the back of the drone, as on the owner's Master 3X.

Proposed:

- The pads lie on the D+/D- traces between the USB-C connector and the USB switch, not on
  a branch. Order as named, D+ and D- side by side, ground next to the pair.
- **Place (owner, 2026-12-26): on the other side of the board, behind the connector.** The doubled D+ and D-
  contacts of the USB-C connector have to be joined there anyway.
- `5V` is VBUS, on the connector side of the battery/USB source selection, so the pads can
  never receive battery power.
- The remote USB-C socket needs its own two 5.1 k pull-downs on CC1 and CC2 (no CC wire in
  the cable); without them a C-to-C cable gives no power. A USB-C socket board that
  already has them will do.
- ESD protection on our board, after the pads; it then covers both connectors. **Part (owner,
  2026-12-26): USBLC6-2P6, C15999, SOT-666,** on D+ and D-; nothing on the CC pins.
- Read, for comparison: the Duo 256M has no protection on D+/D- and VBUS; the Duo S has one ESD
  diode each on D+, D-, CC1 and CC2, none on VBUS. Both have a Schottky diode and a converter for
  18 V behind VBUS, where we have the TPS2116 with its 6 V limit, hence our TVS.
- Only one of the two connectors may be used at a time: they are in parallel. With the
  extension fitted, the on-board connector may stay unfitted.
- Cable short, D+/D- twisted; the usable length at 480 Mbit/s is to be tested.

### Microphone

**Decided (owner, 2026-12-26):** ZTS6216, LCSC C481302, an analog MEMS microphone, with
automatic level, because a drone is loud and a fixed gain overloads.

Two separate limits, so two measures (Proposed):

- **The microphone itself must stand the noise** (its acoustic overload point, AOP); no
  automatic level behind it can repair clipping there. No MEMS part with a built-in
  automatic level was found (one web search).
- **The level is set after it, by the SoC.** Read: the codec's input amplifier spans 0 to
  48 dB, and the vendor's audio library has automatic gain control. The amplifier's gain
  must be allowed down to 0 dB; software gain alone comes after the converter and
  cannot undo its clipping.
- Read: pin 2 (`PAD_AUD_AINL_MIC`) takes at most 1.75 Vpp. Calculated: with a -38 dBV/Pa
  microphone and 0 dB gain that is 128 dB SPL, so a 125 dB part fits without a divider.

| Part | LCSC | Stock | USD | Sensitivity | SNR | AOP |
| --- | --- | --- | --- | --- | --- | --- |
| **ZTS6216** | C481302 | 31,784 | 0.74 | -38 dBV/Pa | 65 dB | 125 dB SPL (10 % distortion) |
| IM68A130 | C6639389 | 552 | 2.4 | -38 dBV/Pa | 68 dB | 130 dB SPL (Infineon's page, web summary) |
| MAX9814, amplifier with automatic gain, not a microphone | C41714 | 4645 | 2.5 | | | not needed |

- ZTS6216, read from data sheet DS-1.4 (`datasheets/ZTS6216.pdf` in the workspace, marked
  confidential: do not publish). Pins: 1 OUT, 2 and 3 GND, 4 VDD; drawn on the
  sheet `audio`. 2.75 x 1.85 x 1.0 mm, **sound hole on top**, so no hole in the board.
  Supply 1.5 to 3.6 V, 0.12 mA, supply rejection 65 dB at 1.8 V. Withstands reflow at 260 C.
- Supply: filtered 1.8 V, as the codec's own, 100 nF. Coupling capacitor small, about
  100 nF into the 20 kOhm input (80 Hz), to cut wind and rumble before the amplifier.
- **Ordinary X7R capacitors, no C0G (owner, 2026-12-26):** this is not hi-fi. The data sheet advises against Class 2
  dielectrics near the microphone, because they turn vibration into voltage; the motors' own sound is expected
  to be far louder than that (assistant's reading, not measured).
- **Placement, decided (owner, 2026-12-26): next to the barometer, one piece of foam over both.** Both have their
  hole on top.
  - Proposed: open-cell foam, so that pressure and sound pass; away from the propellers' downwash and from heat.
  - Proposed: `INT_SCL`/`INT_SDA` not beside the microphone's output trace.

### Speaker

**Decided (owner, 2026-12-26):** a small speaker rather than a beeper, not on the board: two solder
pads for its wires. It is likely not as loud as a beeper.

Proposed:

- A mono class D amplifier fed from 4V5, input from pin 4 (`PAD_AUD_AOUTR`), switched by pin 17,
  which is pulled down at reset, so it is off until software wants it.
- Neither speaker wire is ground: mark the pads `SPK+` and `SPK-`.
- For finding a lost drone: the ESC runs AM32, which can beep with the motors, but not as loudly
  as a dedicated beeper (owner).
- No beeper output: every pin is used, and pads 5 and 6 are for UART3 or outputs (owner). A
  beeper with its own battery, sounding when the pack is lost, needs only 5 V and ground.

## Review of the whole schematic

**2026-12-26, all pages, from the exported netlist (assistant).** ERC: no violations. All 89 SoC pins agree with the pin plan.
No wiring error found. The layout and the footprints are not covered.

- **Motor lines at reset (Read, pin list):** pins 51 to 53 (motor 1, `M5`, `M6`) are driven high. Read, AM32's bootloader: an ESC
  that starts with its line high stays in the bootloader, until the line is low for 20 ms. So our firmware holds all
  motor lines low for at least 50 ms before the first frame (Proposed). No part needed.
- **Power-off when the battery is pulled:** the data sheet wants 3.3 V below 2 V before 1.8 V has dropped by 10 %. Estimated:
  below 4.0 V the source switch leaves the converter, and about 0.3 ms later the regulators stop (2.3 V); 3.3 V needs 0.4 to 2 ms to
  fall. So the order is **not guaranteed**. More capacitance would cost space. Proposed: no change on r1,
  measure 3.3 V, 1.8 V and the core with an oscilloscope while the battery is pulled.
- Corrected: the power tree sheet. It had the cameras' 1.8 V, the IMU regulator and the SD card on other rails than the
  circuit pages.
- **Third review (another model, 2026-12-26), checked against the data sheet and the netlist.** No wrong pin found; not checked
  by it: `A1`, `VT1`, `VT2`, `XS2`, `XP1`, `ZQ1`; compared since, see "Footprints and part numbers".
  - Core voltage with `PWM0_BUCK` low: correct, R4 changed (see "1 GHz").
  - Power-off, core against 1.8 V: with 1.2 A assumed, the core is below 0.5 V in about 20 us, while 1.8 V is still up; the
    data sheet warns of eFuse errors in that case. The Duo's converters lose their input together too. Measure on r1.
  - `PWR_VBAT_DET`, early warning at 1.3875 V while the pin sees 1.35 V at 5.0 V: no fault. Read: that comparator is off after
    reset (`RTC_PWR_DET_COMP`), its threshold is 1.20 V plus 0 to 31 steps of 12.5 mV. Firmware sets code 4, 1.25 V, which
    is 4.6 V on 4V5, before it selects the comparator. 22 k instead of 27 k would lower the automatic shutdown; not done.
  - Wi-Fi jumpers `XT26`, `XT27`: use KiCad's bridged solder jumper footprint; it is a net tie, so two nets are allowed.

## Footprints and part numbers

**Assigned 2026-12-28 (Proposed, for the owner's review).** All 294 parts have a footprint; 69 LCSC numbers, all in
stock, about 18.6 USD of parts per board without the SoC and the Wi-Fi module (jlcsearch, 2026-12-28).

- **`A1`, BL-M8731BU3: no drawing by the maker found.** Positions are scaled from the pinout drawing on OpenIPC's page
  (its width comes out at 12.28 mm for 12.3) and agree with their photo within 0.15 mm. Centre distances:

  | Pins | Drawing | Photo | By ruler (to 0.5 mm) or pin header (owner, 2026-12-28) | Used |
  | --- | --- | --- | --- | --- |
  | 1 to 2 | 2.00 | 2.06 | about 2.0 | 2.00 |
  | 5 to 6 | 2.48 | 2.59 | 2.54 | 2.48 |
  | 4 to 5 | 3.50 | 3.58 | about 3.5 | 3.50 |
  | 3 to 4 | 2.78 | 2.86 | closer to 3.0 | **2.89** |

  Pads 1.6 to 1.7 mm tall cover the difference. No copper on any layer around pin 2. **Before ordering, lay the module on a 1:1 print.**
- No LCSC number: `DD1` (SG2002) and `A1`; both have to be supplied to the assembler.
- Checked: every symbol pin has a pad of the same name; pad positions of all 28 chips, connectors, diodes and the crystal
  against LCSC's footprints, no mirrored one, and the pin names too. Not checked: LCSC's data for the SG2002 (it has none).
- Low stock: NVT4858HKZ 2,550, microSD socket 1,043 (second source 12,934), TLV62569PDDCR 4,389.

| Parts | Choice |
| --- | --- |
| Resistors | 0402, 1 %, UNI-ROYAL |
| Capacitors to 4.7 u | 0402; 100 n is one 50 V X7R part everywhere, `VBAT` included |
| 10 u, 22 u | 0805, X5R, 25 V |
| 47 u, 100 u | 1206, X5R, 10 V and 6.3 V. The 100 u loses a good part of its value at 5 V; TI's advice for the TPS2116 is about 100 u |
| 4.7 u at `VBAT` | 1210, X7R, 50 V, Murata |
| 2.2 u inductors | FTC252012S2R2MBCA, 2.5 x 2.0 mm, 3 A or more |
| 10 u inductor | FXL0630-100-M, 7.0 x 6.6 mm, saturates at 5.5 A as the sheet asks; FXL0530 (5.4 x 5.2 mm, 3.5 A) would save space |
| LEDs | Everlight 0603, yellow-green and red, both about 2 V |
| Test points | 1.0 mm round; 0.5 mm in the camera pairs; ground hole 2.0 mm with a 1.0 mm drill; USB extension pads 1.5 mm; battery pads 2.5 mm |
| Wire pads | 1.5 x 2.2 mm at 2.0 mm pitch, names on the silkscreen; receiver 2.54 mm as decided |

Own footprints, in `lib/odin.pretty`:

- **SG2002: 9 x 9 mm, 0.35 mm pitch, thermal pad 7.7 mm** (Read, data sheet p. 20 and 21). **Our soldered pad is 6 x 6 mm (2026-12-28), as on Sophgo's
  reference board:** the ring around it takes the supply vias; they lie under the chip's grounded metal and must be covered or plugged. KiCad's only QFN-88 is 10 x 10 mm
  with 0.4 mm and does not fit. The data sheet gives no land pattern: pad length and paste are ours. Pads 0.18 mm wide,
  0.17 mm apart: ask the board maker for the solder mask between them (JLCPCB: 0.10 mm for green, 0.13 mm for black; ours leaves 0.11).
  No thermal vias and no bottom copper in the footprint: they are placed in the layout (owner, 2026-12-28).
- FH34SRJ-24S, from Hirose's catalogue. Which contact meets which pin: [cameras.md](cameras.md).
- microSD socket, from its drawing; the pad `POL` is 0.6 mm instead of 0.7 mm high, for wider gaps to its neighbours.
- ZTS6216, from its data sheet; the rows of wire pads.

### Replacing parts

**Rule (owner, 2026-12-28):** the BOM gets a column "may be replaced by", filled from this table, so that the assembler does not have to guess.
Groups and limits: Proposed. Always the same footprint. A part that is not listed here: ask.

| Column text | Parts | Limits |
| --- | --- | --- |
| **Any brand** | 100 n | 50 V, X7R: `C22` is on `VBAT` |
| | 1 u, 2.2 u, 4.7 u in 0402; 10 n; 10 u and 22 u in 0805 | X5R or X7R, the rated voltage of the listed part or higher |
| | Resistors in 0402 | 1 %. No 5 %: they set supplies, measure voltages and tell the board revision |
| | `HL1`, `HL2` | Same colour, about 2 V |
| **Within limits** | `C20`, `C21`, 4.7 u at `VBAT` | 50 V or more, X7R, known brand; soft termination welcome |
| | `C26`, `C27`, 47 u under the SD card | 10 V or more, X5R or X7R, **at most 2.0 mm high** |
| | `C31`, 100 u | 6.3 V or more, X5R or X7R |
| | `C60`, `C61` 18 p; `C3`, `C9`, `C13`, `C17`, `C24`, `C74` | C0G (NP0) only |
| | `C23`, 15 n | X7R or C0G |
| | `L1` to `L4`, `L6`, 2.2 u | Shielded, saturation current 3 A or more, resistance not higher than the listed part |
| | `L5`, 10 u | Shielded, saturation current 5.5 A or more, resistance and height not above the listed part |
| | `XS1`, microSD socket | HOAUC HYCW104-TF08-375B, C2962029. **Only 3.75 mm high:** the 3.0 mm version fits the pads, but the card then touches `C26` and `C27` |
| **Exact part, ask first** | All chips (`DA`, `DD`), `A1`, `VD1` to `VD6`, `VT1`, `ZQ1`, `XP1`, `XS2` to `XS4`, `SB1` | Another packing or reel suffix of the same part is fine |

## Open decisions

1. SD: supply switch for the card side of the translator; boot through it unproven.
2. Power-off order of the SoC rails.
3. Which DC-DC backpack for the M8812EU2.
4. Document number for the title block.
