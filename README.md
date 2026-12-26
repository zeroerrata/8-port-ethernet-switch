<p align="center">
  <a href="https://zeroerrata.eu"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/zeroerrata-logo-dark.png">
    <img src="images/zeroerrata-logo.png" alt="ZeroErrata" height="56">
  </picture></a>
</p>

<h1 align="center">8-port 10/100 Ethernet switch</h1>

<p align="center"><b>A standalone, unmanaged eight-port Fast Ethernet switch on the Microchip KSZ8997: RJ45 jacks with magnetics, 12 V input, 4 layers.</b></p>

<p align="center">
  <img alt="rev 2" src="https://img.shields.io/badge/release-rev%202-1f6feb">
  <img alt="KiCad 10" src="https://img.shields.io/badge/KiCad-10-314cb6">
  <img alt="CERN-OHL-P-2.0" src="https://img.shields.io/badge/licence-CERN--OHL--P--2.0-2ea44f">
  <img alt="4 layers" src="https://img.shields.io/badge/layers-4-555">
</p>

<p align="center">
  <a href="images/renders/hero_iso.png"><img src="images/renders/hero_iso_1200.webp" alt="8-port 10/100 Ethernet switch: 3D render of the board, isometric view" width="820"></a>
</p>

<p align="center">
  <a href="images/renders/top.png"><img src="images/renders/top_1200.webp" alt="8-port 10/100 Ethernet switch: 3D render of the board, top side" width="400"></a>
  <a href="images/renders/bottom.png"><img src="images/renders/bottom_1200.webp" alt="8-port 10/100 Ethernet switch: 3D render of the board, bottom side" width="400"></a>
</p>

## About

A plug-and-play switch for eight 10BASE-T / 100BASE-TX ports. The Microchip (Micrel) KSZ8997 holds the eight PHYs, the switch fabric and the frame buffer in one 128-pin PQFP; it runs from strap pins alone, with auto-negotiation and auto MDI / MDI-X on every port and no host processor or EEPROM.

The eight RJ45 jacks with integrated magnetics and two LEDs each sit along the front edge. Each port's four MDI lines run as one 100-ohm bundle on the top layer, straight from the switch pins through a flow-through ESD array to the jack, with no via. A 12 V barrel input feeds two synchronous bucks for the 3.3 V I/O rail and the 2.15 V core and analog rails. The board is 162 x 90 mm, 4 layers, assembled on both sides.

## Features

- Microchip (Micrel) KSZ8997: 8 x 10/100 PHYs, switch and frame buffer, strap-configured (LED mode, 802.1p priority), 25 MHz crystal
- Eight HanRun HR911105A RJ45 jacks with integrated magnetics and link / speed LEDs, Bob-Smith termination to a chassis band tied to GND through 1 nF / 2 kV
- Semtech RClamp0524P ESD arrays in flow-through layout behind every jack; 100-ohm MDI pairs on the top layer over a solid ground plane, no vias
- 12 V DC barrel input (9-15 V) with PTC fuse, reverse-polarity Schottky, TVS and a C-L-C input filter; undervoltage lock-out at about 8.5 V
- Two TI TPS54202 synchronous bucks (3.3 V and 2.19 V) laid out after the data sheet's figure, ferrite-filtered transmit, receive and PLL rails
- TLV803 reset supervisor, power LED, test points on the supply rails and the critical nets, four M3 mounting holes

## Specifications

| | |
|---|---|
| Board | 162.0 x 90.0 mm, 4 copper layers, 1.6 mm |
| Finish | ENIG |
| Parts | 154 |
| Release | rev 2, 2026-12-26 |
| Switch | Microchip KSZ8997, 128-pin PQFP, unmanaged |
| Ports | 8 x 10BASE-T / 100BASE-TX, auto-negotiation, auto MDI / MDI-X |
| Power | 12 V DC (9-15 V), barrel jack 5.5 / 2.0 mm centre positive, about 3 W |
| Stackup | FR-4 1.6 mm, 100-ohm differential MDI pairs on the top layer over solid ground |
| Assembly | both sides; through-hole RJ45 jacks |

## Performance (simulated)

Predictions from the design data: a steady-state thermal model at 25 C ambient, a DC voltage-drop model of the supply copper, eye-diagram estimates of the MDI pairs, the switching loops of the bucks and a conducted-emission estimate. Not measured.

| Quantity | Prediction |
|---|---|
| Total dissipation, worst board temperature | 2.5 W, about 59 C (66 C at the worst corner of the input ranges) |
| Switch IC junction temperature | 94 C (117 C at the worst corner; the package's thermal resistance is an estimate) |
| 100BASE-TX eye margin to the mask (16 pairs) | 41 % to 49 % |
| Worst supply drop in the copper | 73 mV at a transmit centre tap, all ports at full load |
| Buck hot loops, margin to CISPR 32 class B (estimate) | 0.73 nH, 19 dB |
| Conducted emission at the 12 V input, margin to class B (indication) | 35 dB at 500 kHz |

- Crosstalk between neighbouring tracks stays below 2.1 % of the victim swing.
- A 200 mA load step on the 2.19 V rail dips it by about 6 mV.

## Renders

<p align="center"><img src="images/renders/low_1200.webp" alt="8-port 10/100 Ethernet switch: 3D render of the board, low-angle view" width="600"></p>

Full resolution: [isometric view](images/renders/hero_iso.png), [top side](images/renders/top.png), [bottom side](images/renders/bottom.png), [low-angle view](images/renders/low.png).

## Files

| Folder | Contents |
|---|---|
| [`kicad/`](kicad) | KiCad 10 project: schematic, board, design rules, project libraries |
| [`docs/`](docs) | [schematic.pdf](docs/schematic.pdf), [board_layers.pdf](docs/board_layers.pdf) |
| [`fabrication/`](fabrication) | Gerber and drill files (zip), bill of materials, pick-and-place |
| [`images/`](images) | renders and copper layer pictures |
| [`analysis/`](analysis) | simulation and analysis results: bringup, coupled, dfm, dft, emc, esd, eye, hotloop, hotplug, hv, pdn, pdn_step, polarity, retpath, spice, thermal |

## Verification

- electrical rules check: 0 violations
- design rules check: 0 violations, 0 unconnected, 0 schematic-to-board differences
- Circuit simulations of the input protection and filter and of the core-rail setpoint, with part tolerances: see analysis/spice
- Thermal map, DC voltage drop, eye diagrams of the 16 MDI pairs, crosstalk, ESD current paths, return paths: see analysis/
- Differential impedance of the MDI pairs by two independent models (closed form and 2D field solver) on this stackup
- Every result is a prediction from design data; the board has not been measured unless stated.

## How to order

1. Upload `fabrication/gerbers_drill.zip` to your PCB fab; the stackup and finish are in the specifications above.
2. For assembly, use `fabrication/bom_jlcpcb.csv` and `fabrication/cpl_jlcpcb.csv` (JLCPCB format) or the KiCad-format `bom.csv` / `pos.csv`.
3. Check part stock and the footprints against the current data sheets before you order.

## Changes from rev 1

- 12 V jack J9: the ground is now on pin 3, the sleeve contact. In revision 1 it was only on pin 2, the switched contact, which opens when a plug is inserted, so the board did not power up from the jack.
- 25 MHz crystal: the load capacitors C40 and C41 are now 18 pF instead of 30 pF. The crystal is a 12 pF part; with 30 pF the clock ran an estimated 45 ppm low.
- Tracks, vias and all other parts are those of revision 1.
- A revision 1 board is repaired with a wire from J9 pin 3 to J9 pin 2; replacing C40 and C41 with 18 pF C0G 0402 corrects the clock.

## Known issues

Found by the design review of this release; boards built from these files carry them:

- The KSZ8997 is an older part with limited stock: LCSC had none on 2026-11-27; DigiKey and TME together listed 589 pieces on 2026-12-26. Buy it first and supply it to the assembler.
- Its data sheet dates from 2007: check the pinout and the strap defaults against it before the first order.
- The switch IC runs warm: 94 C predicted at 25 C ambient with an estimated thermal resistance; in a closed enclosure give it airflow or measure it on the first board.
- Each receive centre tap is AC-terminated with 100 nF to ground; a 0-ohm position (not fitted) ties it to the transmit centre tap if the bench shows that the jack needs it.
- The jack LED leads have no ESD array: they are moulded inside the jack, away from the plug and the cable.
- Two capacitors sit 0.7 mm from the board edge: order assembly with process rails or as a panel. A 0.10 mm stencil is recommended for the ESD arrays' small pads.

## Notes

- The renders show the ZeroErrata house look (black solder mask); the released fabrication package specifies the fab's standard mask colour. Choose the mask colour when you order. The RJ45 jacks are drawn with a library model of the same size.
- Firmware: none needed; the switch configures itself from its strap pins.

## Licence

Released under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (CERN-OHL-P-2.0): use, modify, make and sell it, also commercially. Provided as is, without warranty.

---

<p align="center">
  Designed by <a href="https://zeroerrata.eu"><b>ZeroErrata</b></a>: PCB design, verified before it is ordered.<br>
  <a href="https://zeroerrata.eu">zeroerrata.eu</a> · <a href="mailto:hello@zeroerrata.eu">hello@zeroerrata.eu</a>
</p>
