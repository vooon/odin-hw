# protos-r1: design notes

Labels: **Decided** (owner), **Read** (documents or source), **Measured**
(bench), **Proposed** (assistant, not approved). Requirements come from the
workspace brief (`fc-project-context.md`, sections 7 to 12), which stays the
source of truth for them.

## Pages

| Page | File | Content |
| --- | --- | --- |
| 1 | `protos-r1` | Block diagram |
| 2 | `power-input` | Battery 2S-6S, buck, OR with USB |
| 3 | `power-soc` | SoC rails, sequencing, 2.8 V LDOs |
| 4 | `soc` | SG2002, crystal, straps, decoupling |
| 5 | `storage` | microSD, its supply, pad voltage |
| 6 | `usb-wifi` | USB-C, switch, Wi-Fi module |
| 7 | `cameras` | Two MIPI cameras |
| 8 | `sensors` | IMU, barometer, dToF |
| 9 | `connectors` | ESC, receiver, GPS, servo outputs, debug |
| 10 | `audio` | Microphone, speaker or beeper |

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
- Proposed: fit it, and size the core buck above the 1.2 A budget, which is
  not stated for overdrive.
- Caution: the datasheet's maximum for `VDDC` is 0.99 V. Overdrive at 1.00 V
  is Sophgo's own setting, but outside that table.

### Fast SD: switchable pad voltage

- Measured: at 3.3 V the card runs in High Speed mode, 22.5 MB/s read. The
  modes above it (UHS-I) need 1.8 V signalling. Read: the Duo ties
  `VDDIO_SD0_EMMC` (13) to 3.3 V and never removes card power.
- Needed: that supply switchable between 3.3 V and 1.8 V, a switched 3.3 V
  supply for the card, both returning to 3.3 V signalling with a card power
  cycle on any SoC reset, and driver work.
- **Side effect (Read):** the same supply feeds every pad of its domain: pins
  6 to 30 except the core pins. That includes UART0 (CRSF), the pads for UART1
  and UART2 (26 to 29) and the `EMMC_*` GPIOs. All of them drop to 1.8 V
  together with the card.
- Proposed: put dual-supply level translators on those signals, SoC side fed
  from the switched supply. The change happens once, when Linux starts the
  card, not in flight. Alternative: hold the domain at 1.8 V and use an SD
  level-translator chip; no part checked.
- The voltage select must come from a pad outside this domain.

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
| `AUX0` (30) | 4.7k down | 4.7k up, update key | Follow the Duo |
| `PTEST` (42) | Ground | Ground | Ground |
| `GPIO_ZQ` (35) | Ground | Open | Ground |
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

## Pin plan

**The prototype's pins cannot be copied.** The six motor lines now sit on
`PWR_GPIO[18..23]`, which are pins 51 to 56. On the Duo those same pads carry
the IMU (SPI2, which has no other pads) and the Linux console. The motor lines
must also be the only outputs of the `PWR_GPIO` port, so pins 35, 40, 41, 43,
44 and 47 to 49 cannot be GPIO outputs (LEDs, resets). Other functions and
inputs are fine there.

**Direction (owner, 2026-12-26):** IMU on SPI1, so the 2-lane camera keeps the
Duo's proven wiring; the 1-lane camera is unproven either way; JTAG must be
attachable. The assignment below is Proposed on that basis.

| Function | Pins | Pad function | Level |
| --- | --- | --- | --- |
| Motors 1-4, spare 5-6 | 51-56 | `PWR_GPIO_18..23` | 3.3 V (`VDDIO_SD1`) |
| CRSF | 18, 19 | `UART0_TX`, `UART0_RX` | SD domain |
| Debug connector: TMS, TCK | 26, 27 | JTAG | SD domain |
| Debug connector: TDI / console TX, TDO / console RX | 28, 29 | JTAG or `UART2_TX`, `UART2_RX` | SD domain |
| GPS | 43, 44 | `UART1_TX`, `UART1_RX` | 1.8 V |
| ESC telemetry in | 47 | `PWR_UART0_RX` | 1.8 V |
| IMU data out, in, clock | 62, 63, 64 | `SPI1_SDO`, `SPI1_SDI`, `SPI1_SCK` | 1.8 V |
| IMU select | 65 | `XGPIOB_26` | 1.8 V |
| IMU interrupt | 48 | `PWR_GPIO_1`, input | 1.8 V |
| Sensor I2C (barometer, dToF) | 83, 84 | `IIC1_SDA`, `IIC1_SCL` | 1.8 V |
| Camera I2C, both cameras | 85, 86 | `IIC2_SDA`, `IIC2_SCL` | 1.8 V |
| Camera clocks | 88, 87 | `CAM_MCLK0`, `CAM_MCLK1` | 1.8 V |
| 2-lane camera | 76-81 | `MIPIRX0..2`, clock on pair 1 | |
| 1-lane camera | 72-75 | `MIPIRX3..4` | |
| Current, battery voltage | 59, 60 | `ADC1`, `ADC2` | 1.8 V, dividers |
| SD pad voltage select | 67 | `XGPIOB_23` | 1.8 V |
| SD card | 6-8, 10-12, 14; power 15 | `SDIO0` | SD domain |
| Core voltage | 58 | `PWM_0` | 1.8 V |
| Audio | 2, 4; enable 17 | | |
| LEDs, USB switch, VBUS detect, camera resets | 20-25, 30 | `XGPIOA` | SD domain |
| Spare | 49 | ADC VIN1 or input | 1.8 V |

- **Differs from the Duo's camera wiring in one signal:** the reset leaves pin
  84 for a GPIO, because 84 is needed for the sensor I2C. Data, clock pair, I2C
  and `CAM_MCLK0` are the same. Resets from the SD domain need open drain with
  a pull-up to 1.8 V.
- Both cameras share one I2C bus, so their addresses must differ.
- Pin 67 is also the core-select strap: pulled down for the A53. Low must mean
  3.3 V card signalling, so the reset state suits both.
- ESC telemetry uses the always-on domain's own UART (Read: interrupt 49 on the
  small core). Unproven, but nothing depends on this signal.
- The real-time core's text log has no pin in this plan.
- 1.8 V inputs from 3.3 V or 5 V parts (GPS, ESC telemetry) need level shifting.

### Debug connector

- Read: the manual calls this pad group "CA53 JTAG (2W), RISCV JTAG (4W)". In
  the mux names `CV_` is the A53 and `CR_` is RISC-V. JTAG is the reset
  default of pins 26 to 29, so a probe can attach before any software runs.
- The A53's 2-wire port leaves pins 28 and 29 for the console, so both work
  together. A 4-wire session takes the console's pins; SSH remains.
- Bring out: 3.3 V reference (`VDDIO_SD0_EMMC`), ground, the four signals. No
  chip reset pin is planned: both reference boards tie `PWR_RSTN` to 1.8 V.
- The signals drop to 1.8 V with the SD domain, so the probe must follow the
  reference voltage.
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

## Open decisions

1. Pin plan: approve the assignment above.
2. SD: switchable pad supply with translators, or a level-translator chip.
3. Regulator for the SoC rails. It must allow the PWM0 feedback network.
4. IMU, barometer, dToF, camera connectors, USB switch.
5. Document number for the title block.
