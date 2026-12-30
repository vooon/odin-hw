# Camera test kit

Small boards that connect a camera to a board it was not made for. Status: idea and wiring,
no schematic yet. Labels as in [protos-r1.md](protos-r1.md); camera pinouts and their
sources in [cameras.md](cameras.md).

## Decided (owner, 2026-12-26)

- The kit connects Raspberry Pi cameras, the modules on hand, the Duo's camera and others to
  both 24-contact camera connectors of `protos-r1`.
- It is ordered together with the first `protos-r1`. Nothing waits for it.
- Two layers, on a panel of its own, not shared with the six-layer `protos-r1` (owner,
  2026-12-30: cheaper).
- Every piece carries both data lanes, so that a later switch of the camera ports needs no new
  boards.
- Test points that are comfortable to probe, the pairs included:
  [rules](protos-r1.md#test-points).

## Pieces (proposed)

Single-purpose boards on one panel, joined by ordinary 22-contact 0.5 mm cables. The link
between them is the 22-contact Raspberry Pi format. Any camera then goes to any host over one
path, without unused connectors hanging on the pairs.

```mermaid
flowchart LR
  D[protos-r1 DOWN<br>24 contacts, 2 lanes] --> H1[Host 1] --> L((Link<br>22 contacts))
  F[protos-r1 FPV<br>24 contacts, 1 lane] --> H2[Host 2] --> L
  M[Milk-V Duo 256M<br>16 contacts, 2 lanes] --> H3[Host 3] --> L
  L --> P[Raspberry Pi cameras,<br>ISG1321]
  L --> C1[Camera 1] --> OV[OV9281]
  L --> C2[Camera 2] --> SC[SC2336]
  L --> C3[Camera 3] --> G[GC2083 of the Duo]
```

- Cameras with 15 contacts (older Raspberry Pi type) use a common 15 to 22 contact cable.
- Host 1 with camera 2 is the way out if the 1-lane port of `protos-r1` fails: FPV video on the
  DOWN connector, without the flow camera.

| Camera | On DOWN or the Duo | On FPV |
| --- | --- | --- |
| OV9281 | Yes, its driver has to be ported | The same, and only if its one-lane mode works |
| SC2336 | Yes | Yes, Sophgo has a one-lane driver |
| ISG1321 | Yes, its driver has to be ported | No, two-lane modes only |
| Raspberry Pi cameras | Depends on the sensor's driver | Only sensors with a one-lane mode |

## Wiring

Link contacts in Raspberry Pi numbering (Read: Arducam's table; ISG1321: Luckfox wiki; Duo:
schematic v1.01, `J9`; OV9281 and SC2336: sellers' drawings). Nothing built.

| Link | Signal | OV9281 | SC2336 | Duo `J9` | ISG1321 |
| --- | --- | --- | --- | --- | --- |
| 1 | GND | GND | GND | GND | 22 |
| 2 | Data 0 - | 21 | 9 | 2 | 21 |
| 3 | Data 0 + | 19 | 10 | 3 | 20 |
| 4 | GND | GND | GND | GND | 19 |
| 5 | Data 1 - | 16 | 3 | 5 | 18 |
| 6 | Data 1 + | 18 | 4 | 6 | 17 |
| 7 | GND | GND | GND | GND | 16 |
| 8 | Clock - | 20 | 6 | 8 | 15 |
| 9 | Clock + | 22 | 7 | 9 | 14 |
| 10 | GND | GND | GND | GND | 13 |
| 11 | Lanes 2 and 3, open | - | - | - | 12 |
| 12 | Lanes 2 and 3, open | - | - | - | 11 |
| 13 | GND | GND | GND | GND | 10 |
| 14 | Lanes 2 and 3, open | - | - | - | 9 |
| 15 | Lanes 2 and 3, open | - | - | - | 8 |
| 16 | GND | GND | GND | GND | 7 |
| 17 | Reset, enable | 6 | 17 | 11 | 6 |
| 18 | Clock to the sensor (Pi: LED) | 13 | 14 | 12 | 5 |
| 19 | GND | GND | GND | GND | 4 |
| 20 | SCL | 5 | 21 | 13 | 3 |
| 21 | SDA | 3 | 20 | 14 | 2 |
| 22 | 3.3 V | - | - | 16 | 1 |

- Grounds: OV9281 2, 15; SC2336 5, 8, 13, 15, 19, 22; Duo 1, 4, 7, 10.
- Supplies: OV9281 2.8 V on 4, 1.8 V on 11, 1.2 V on 10; SC2336 2.8 V on 24, 1.8 V on 16.
- On `protos-r1` the second lane of FPV ends at the connector, contacts 3 and 4 open: the
  chip has five MIPI pairs, DOWN takes three, FPV gets two.
- The ISG1321 column uses Luckfox's numbers, which count from the other end. Its contacts 5, 8, 9,
  11 and 12 are open.
- GC2083: its contacts are taken to be those of `J9`; to be checked on the module.

## Power, levels, clock (proposed)

- The link carries 3.3 V. The Duo supplies it on `J9` 16. Hosts 1 and 2 get it by a separate
  two-wire lead, as the camera connectors of `protos-r1` have none.
- Camera pieces 1 and 2 make 2.8 V and 1.8 V, and 1.2 V for the OV9281, with small LDOs. The
  1.2 V one is enabled by the 1.8 V rail: the OV9281 wants DVDD after DOVDD.
- I2C, reset and sensor clock are 3.3 V on the link, 1.8 V on the hosts and at the sensors, so
  the pieces carry level shifters.
- The Raspberry Pi format has no sensor clock. It goes over link contact 18, open on the
  ISG1321 and a LED line on Raspberry Pi cameras, so the host pieces need a way to
  disconnect it.

## Layout rules

- Test points on supplies, I2C, reset and clock 2.54 mm apart, with names and a ground point.
- On each pair two round pads of about 1 mm, in line: the trace runs through the pad.
- Pairs 100 ohm differential over an unbroken ground plane, equal length, as short as possible.
  On two layers that needs a thin board, about 0.8 mm (Proposed), and ground beside the
  pairs: to be computed first.
- The two 24-contact pinouts fit each other mechanically and not electrically: print the
  camera name, pin 1 and every fifth contact at each connector.
- Print at 1:1 and lay the real flexes on it before ordering.

## Open

- Duo's 16-contact connector: contact side, orientation. Its flex is about 8 mm wide (owner, 2026-12-26), so the
  pitch is almost certainly 0.5 mm: 16 contacts are then nominally 8.5 mm wide, at 1 mm pitch 17 mm.
- Cables: contacts on the same or on opposite sides. The wrong type reverses the numbering and
  puts 3.3 V on ground.
- ISG1321: check the pinout with a meter, measure its I2C level.
- The fab's charge for several designs on one panel.
