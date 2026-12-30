# protos-r1: test plan for the first boards

Status: draft, 2026-12-28. No board exists yet, nothing here is measured. Rails, order and limits come from the
[design notes](protos-r1.md) and the schematic. *Inferred* marks what we only conclude.

**Rules**

- One board first, start to end. The others stay unpowered until stage 5 passes.
- Stop at the first wrong value. Do not go on "to see what happens".
- No propellers, no ESC, no cameras and no SD card until the stage that asks for them.
- Write every value into the table at the end, also the good ones: the second board is compared with the first.

**Tools:** multimeter, USB-C supply with a current display, a 6 V supply, a 3S battery or supply, a current limiter
(start at 0.2 A if it can be set; if it is fixed at 1 A, a small 12 V bulb in series), a **1.8 V** serial adapter, a magnifier.

```mermaid
flowchart LR
  A[0. No power] --> B[1. USB-C, no card]
  B --> C[2. Battery input at 6 V]
  C --> D[3. 3S]
  D --> E[4. SD card, console]
  E --> F[5. Parts one by one]
  F --> G[6. Load and heat]
  G --> H[7. Core voltage, 1 GHz]
```

## 0. No power

1. Look: polarity of `VD1`, `VD2`, `VD3`, pin 1 of all chips, bridges at `DD1`, X-ray pictures of `DD1` and `DA5`.
2. Resistance to ground, both directions of the probes, at `XT3`, `XT4`, `XT5`, `XT7`, `XT8`, `XT9`, `XT10`, `XT21`.
   None may be a short. **`XT7` (core) may read very low and still be good:** compare the boards with each other.

## 1. USB-C, no SD card

USB feeds everything except the battery converter, so this tests the rest from a safe 5 V. `XT4` stays without its supply here.

| Order | Point | Expected | If not |
| --- | --- | --- | --- |
| 1 | `XT21` VBUS | About 5 V | Cable, `XS2`, `VD3`, the resistors at CC |
| 2 | `XT5` 4V5 | A little below VBUS | `DA6` |
| 3 | `XT7` VDDC | 0.90 V (0.88 to 0.92) | `DA1`; nothing after it can start |
| 4 | `XT11` CORE_PG | Near 4V5 | `DA1`, `R3` |
| 5 | `XT8` 1V8 | 1.80 V (1.74 to 1.86) | `DA2` |
| 5 | `XT9` 1V35 | 1.34 V (1.30 to 1.39) | `DA3` |
| 6 | `XT12` PWR_SEQ2 | High, about 1.8 V | See below |
| 7 | `XT10` 3V3 | 3.32 V (3.20 to 3.44) | `DA4`, if `XT12` is high |
| 8 | `XT32` 2V8_IMU | 2.8 V | `DA10` |

**All rails should come up without a card.** Core, 1.8 V and 1.35 V need no SoC at all. 3.3 V is switched on by the SoC's
always-on part through `PWR_SEQ2`. *Inferred:* it does so by itself, because the boot ROM needs 3.3 V to read a card.
The Duo 256M does not use this pin, so it cannot show it.

If only 3.3 V is missing:

1. Pin 38 (`PWR_VBAT_DET`, at `R14`): about 1.3 V. Below about 1.0 V the chip switches itself off.
2. Reset, first pad of `XT46`: 1.8 V. Low means the button, `C62` or a bridge.
3. `XT12` low with both good: soldering of `DD1`, the crystal, the supplies at the chip.

Touch `DD1` and the converters: warm is fine, too hot to touch is not.

## 2. Battery input at 6 V

**Why not 3S at once:** if `DA5` or its feedback is faulty, the full battery voltage can reach the 5 V rail and destroy everything behind it.
A current limiter does not prevent that. At 6 V the damage is unlikely.

1. USB unplugged. 6 V at `XT41`, `V` and `G`. **Check the polarity twice.**
2. `XT3` 6 V; `XT4` 5.0 V (4.9 to 5.1). If it follows the input instead of staying at 5.0 V: stop, `R17`, `R18`, `DA5`.
3. The rails of stage 1 again.

## 3. 3S

1. Through the current limiter. `XT4` must still read 5.0 V, then the other rails.
2. USB in and out with the battery connected: `XT5` must not drop out.

## 4. SD card and console

1. Console at `XT46`: `TX`, `RX`, `G`. **1.8 V levels: a 3.3 V adapter can damage the SoC.**
2. Card with an image **built for r1**. The Duo's image sets pins that have other uses here.
3. Expected: loader, then U-Boot, then a login prompt.
4. Nothing at all: `XT2` (`BOOT`) must be high at power-up; card supply `XT19` 3.3 V; the same card content in the Duo with its own image, to
   rule out the card.
5. Start at the normal speed of the card and 3.3 V signals. Higher speeds later.
6. High Speed (46.9 MHz) through `DD2`: write a large file, read it back, compare checksums; no CRC errors in the kernel log. `DD2`
   delays the signal by about 4 ns there and back, 10 ns at worst, of a 21 ns period, and nothing tunes it out. On errors: lower
   the clock or set a fixed delay in the driver.
7. Before UHS is switched on: compare the receiver's link quality with and without writing to the card. A harmonic of 93.75
   and 187.5 MHz falls on 2437.5 MHz (Computed).

## 5. Parts one by one

| # | Part | Passed when |
| --- | --- | --- |
| 1 | USB | The PC finds the board, SSH works |
| 2 | IMU `DD4` | Chip ID, then a steady data rate; 1 g on the right axis when tilted |
| 3 | Barometer `DD5` | Chip ID; pressure changes when the board is lifted by 1 m |
| 4 | Voltage and current inputs, board revision | Battery voltage within 2 % of the multimeter; revision reads r1 |
| 5 | Receiver at `XT42` | Channels follow the sticks; lost link is reported |
| 6 | Motor outputs, **no propellers** | Pins quiet at power-up; each of M1 to M4 turns the right motor; RPM replies |
| 7 | GPS at `XT43`, UART3 at `XT45` | Data received |
| 8 | Wi-Fi `A1` | `XT25` 3.3 V when switched on; joins a network on 5 GHz |
| 9 | Cameras, one at a time | `XT67` to `XT69` right **before** a camera is plugged in; then a picture |
| 10 | Microphone and speaker | Recording and tone |

## 6. Load and heat

1. Control loop with the IMU while Linux streams video over Wi-Fi: loop timing, no missed samples.
2. The same for 30 minutes, board in the open: temperature of the SoC, `DA5`, `VD2`; no freeze. The Duo 256M settled at 48 °C with video, without Wi-Fi.
3. Ripple at `XT5`, `XT7`, `XT9` and `XT32`, with a short ground spring at `XT6` (a plain pad).

## 7. Core voltage and 1 GHz

Only after stage 6 has passed at the normal clocks. Never tried anywhere: the Duo 256M has a fixed core voltage of 0.93 V.
Until this stage the loader leaves `PWM0_BUCK` (pin 58) alone, and the core stays at 0.90 V.

1. Clocks unchanged. Let the loader set code 0x42, then 0x5F, and measure `XT7` each time. With `R4` = 51 k expected for 0x5F: 1.00 V.
   **Not Sophgo's 0x58:** it gives 0.97 V here, too little for the overdrive profile.
2. **Stop above 1.03 V.** The data sheet's destructive limit is 1.05 V. Calculated worst case with the pin held low: 1.044 V.
3. Ripple at `XT7` with the PWM running, compared with stage 6; PWM signal at `XT13`.
4. Then the overdrive clocks (A53 1000 MHz, small core 786 MHz). Repeat stage 6 in full: loop timing, 30 minutes of video, temperature.
5. Restart ten times, by reset and by power: the core must be back at 0.90 V before the loader raises it.

## Results

| Point | Expected | Board 1, ohm | Board 1, USB | Board 1, 6 V | Board 1, 3S | Board 2 |
| --- | --- | --- | --- | --- | --- | --- |
| `XT3` VBAT | Input | | | | | |
| `XT4` 5V | 5.0 V | | Not supplied | | | |
| `XT5` 4V5 | Just under 5 V | | | | | |
| `XT7` VDDC | 0.90 V | | | | | |
| `XT8` 1V8 | 1.80 V | | | | | |
| `XT9` 1V35 | 1.34 V | | | | | |
| `XT10` 3V3 | 3.32 V | | | | | |
| `XT32` 2V8_IMU | 2.8 V | | | | | |
| Input current | | | | | | |
