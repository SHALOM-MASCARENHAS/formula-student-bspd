# Brake System Plausibility Device (BSPD)

An analog safety circuit for Team Arion's Formula Student car. It opens the car's shutdown circuit when the driver brakes hard while the throttle is still open, or when a pedal sensor is disconnected. There is no microcontroller, because the rules require a standalone, non-programmable circuit.

![Assembled BSPD board](docs/board-photo.jpg)

**Status:** the December 2026 board is made and tested, and will be mounted on the car next. Its trip delay and reset hold have been calculated and simulated, but no measured times are recorded yet. Older files are listed under [Revisions](#revisions).

## What the rules ask for

From the Formula Bharat 2027 rules (v1.4), section T11.6, for combustion cars:

| Requirement | Rule |
|---|---|
| Open the shutdown circuit on hard braking with throttle more than 25 % over idle | T11.6.1 |
| Act if the fault lasts longer than 500 ms | T11.6.2 |
| Stay open until the low-voltage master switch is cycled, or reset itself once the fault has been gone for more than 10 s | T11.6.1 |
| Detect hard braking with a brake pressure sensor, with a threshold of 30 bar or less | T11.6.5 |

## How it works

This describes the November 2026 PSpice schematic.

![BSPD schematic](docs/bspd-pspice-schematic.png)

[Schematic as PDF](docs/bspd-pspice-schematic.pdf)

1. **Input:** each sensor signal passes through an RC filter and an op-amp buffer. A 1 MΩ pull-down takes the input to 0 V if the wire breaks.
2. **Brake and throttle check:** two comparators test the buffered signals against 1.0 V (throttle) and 1.5 V (brake). When both are above their limits, a NOR gate starts charging the delay capacitor.
3. **Trip delay:** once the capacitor passes 2.8 V, the `TRIGG` line goes low and triggers the 555 timer.
4. **Reset hold:** the timer output keeps the relay open. A P-channel MOSFET holds the timing capacitor down while the fault lasts, so the hold starts only after the fault clears.
5. **Broken wire check:** two more comparators trip below 0.3 V. This path skips the delay and the timer.
6. **Output:** the relay coil is energised only when everything is safe. Losing power also opens the shutdown circuit.

## The board

![PCB layout, top and bottom, with ground pour on both sides](docs/pcb-layout.png)

Top side on the left, bottom side on the right.

The PCB is a two-layer layout made in EasyEDA Pro, with a ground pour on both layers and 22 labelled test points.

[Board schematic (PDF)](docs/board-schematic.pdf) · [PCB layers (PDF)](docs/pcb-layers.pdf) · [Board outline (STEP, parts as plain blocks)](hardware/bspd-board.step) · [Parts list](bom/bspd_bom_2026-12.csv) · [EasyEDA project](hardware/BSPD_ITER1_FB_PSPICE.eprj2)

It follows the PSpice circuit, with these differences:

| | PSpice | Board |
|---|---|---|
| Throttle and brake limits | Fixed at 1.0 V and 1.5 V | Set with trimmers R2 and R1 |
| 2.8 V delay reference | Ideal source | 11 kΩ and 14 kΩ divider |
| Broken wire limit | 0.30 V | 0.31 V, from a 150 kΩ and 10 kΩ divider |
| Delay parts | R7 150 kΩ, C13 4.7 µF | R17 150 kΩ, C8 4.7 µF |
| Reset hold parts | R21 1 MΩ, C16 10 µF | R18 1 MΩ, C13 10 µF |
| Throttle input | Direct | Through a Schottky diode, D2 |
| Relay flyback diode | None | D1 |

R15 is not fitted on the board in the photo. It is a 10 kΩ pull-up in parallel with R23 (100 kΩ) on the 555 reset line, so the line is still pulled up, but it rises more slowly at power-on.

## Timing

| | Calculated, PSpice schematic | Calculated, board schematic | Simulated | Measured on the board |
|---|---|---|---|---|
| Trip delay | 0.58 s | 0.63 s | About 1.1 s | Not recorded yet |
| Reset hold, after the fault clears | 11 s at most | 11 s at most, from the 555 | About 9.6 s | Not recorded yet |

- **Trip delay:** R7 × C13 × ln(5 / (5 − 2.8)) = 150 kΩ × 4.7 µF × 0.82. This assumes the NOR gate output reaches 5 V.
- **Trip delay on the board:** the hysteresis resistors R13 and R16 raise the 2.8 V limit to about 2.96 V, which adds 0.05 s.
- **Reset hold:** 1.1 × R21 × C16 = 1.1 × 1 MΩ × 10 µF. This assumes the capacitor starts from 0 V. The MOSFET may leave some charge on it, which shortens the hold.

### Simulation result

![Timer output and relay output over 300 s](docs/sim-timer-and-relay.png)

Top: 555 timer output, high while the reset hold is active. Bottom: relay output, 12 V when the shutdown circuit is closed.

- The simulated times are read from this plot to about ±0.2 s, using the brake and throttle inputs saved in the PSpice project.
- The short drops after 120 s are the broken wire check. The relay opens at once and closes again as soon as the signal returns, with no hold.
- The simulated trip delay is about what the same circuit would give if the NOR gate output reached only 3.5 V instead of 5 V.
- The first hold, from 1 s to 16 s, does not match the saved inputs and is not explained yet.

## Open points

- [ ] The trip delay is longer than the 500 ms in T11.6.2, both calculated and simulated.
- [ ] The simulated reset hold is shorter than the 10 s in T11.6.1. It falls below 10 s when more than about 0.47 V is left on C16.
- [ ] A sensor wire shorted to the supply is not detected. T11.9.2 lists this failure for analog signals.
- [ ] The comparator references are ideal voltage sources in the simulation, so the hysteresis resistors have no effect there.
- [ ] The parts list has no part numbers for C8, C13 and most other passives, because the ones in the EasyEDA project do not match the values. The fitted timing parts still need to be checked.
- [ ] D2 lowers the throttle voltage that the board sees, and the drop changes with temperature. The trimmer has to be set with the diode in place.

## Revisions

| Revision | What is here | Main difference |
|---|---|---|
| May 2026 | [Older board parts list](bom/bspd_bom_2026-05-08.csv) | Uses a 74HC74 flip-flop as well as a 555 timer, and has two trimmers |
| November 2026 | [PSpice project](simulation/) and schematic | Uses a retriggerable 555 timer with no flip-flop |
| December 2026 (latest, made and tested) | [EasyEDA project and board outline](hardware/), board schematic, layout and [parts list](bom/bspd_bom_2026-12.csv) | The November circuit as a PCB |

## Opening the simulation

Open `simulation/BSPD_PSPICE_V1_ITER1_FB.opj` in OrCAD Capture (saved with version 26.1). The included profile runs a transient analysis for 300 s with a 100 µs maximum step.

The simulation has not been run from this repository. It still needs the custom `TLC555_6` timer symbol (`.olb`) and its model (`.lib`). The other custom libraries listed in the project file belong to parts that are not on this schematic.

## Still to add

- [ ] `TLC555_6` symbol and model files, and a waveform that also shows the brake and throttle inputs
- [ ] Gerber files
- [ ] Oscilloscope captures of the trip delay and the reset hold

## My role

I simulated the circuit, laid out the PCB and tested the board as part of Team Arion, Nitte Meenakshi Institute of Technology.
