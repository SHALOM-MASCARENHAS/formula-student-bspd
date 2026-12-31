# Brake System Plausibility Device (BSPD)

An analog safety circuit for Team Arion's Formula Student car. It opens the car's shutdown circuit when the driver brakes hard while the throttle is still open, or when a pedal sensor is disconnected. There is no microcontroller on the board, because the rules require a standalone, non-programmable circuit.

**Status:** simulated in OrCAD PSpice, laid out in EasyEDA, fabricated, checked for correct tripping, and fitted on the car.

## What the rules ask for

From the Formula Bharat 2027 rules (v1.4), section T11.6, for combustion cars:

| Requirement | Rule |
|---|---|
| Open the shutdown circuit on hard braking with throttle more than 25 % over idle | T11.6.1 |
| Act if the fault lasts longer than 500 ms | T11.6.2 |
| Stay open until the low-voltage master switch is cycled, or reset itself once the fault has been gone for more than 10 s | T11.6.1 |
| Detect hard braking with a brake pressure sensor, with a threshold of 30 bar or less | T11.6.5 |

## How it works

```mermaid
flowchart LR
    T[Throttle sensor] --> B[Op-amp buffer]
    P[Brake pressure sensor] --> B
    B --> C[Threshold comparators]
    B --> F[Open-wire comparators]
    C --> L[NAND / NOR logic]
    F --> L
    L --> D[500 ms RC delay]
    D --> Q[D flip-flop latch]
    Q --> R[Low-side driver and relay]
    N[555 timer, 10 s hold] --> Q
    R --> S[Shutdown circuit]
```

The delay stops a brief overlap of brake and throttle from tripping the circuit. The latch keeps the shutdown circuit open after a trip.

## Design values

These come from the April 2026 V2 design notes.

| Function | Parts | Calculation | Value |
|---|---|---|---|
| Throttle threshold | 7.50 kΩ / 2.49 kΩ from 5 V | 5 × 2.49 / 9.99 | 1.25 V, 24.9 % of 5 V |
| Brake threshold | 7.50 kΩ / 1.37 kΩ from 5 V | 5 × 1.37 / 8.87 | 0.77 V |
| Open-wire threshold | 9.09 kΩ / 1.00 kΩ from 5 V | 5 × 1.00 / 10.09 | 0.50 V |
| Trip delay time constant | 47 kΩ, 10 µF | R × C | 0.47 s |
| Reset hold | 100 kΩ, 100 µF, 555 timer | 1.1 × R × C | 11 s |

The 8 May 2026 parts list in [`bom/`](bom/bspd_bom_2026-05-08.csv) is a later revision. It adds two trimmers and changes several resistor values, so the table above does not describe it part for part.

## Results

| | Checked |
|---|---|
| Simulation (OrCAD PSpice) | Comparators, 500 ms delay, 10 s reset hold and relay drive logic |
| Hardware | The board tripped correctly and was fitted on the car |

The trip delay on the finished board has not been recorded here yet.

## Still to add

- [ ] Schematic (PDF)
- [ ] PCB layout image and Gerber files
- [ ] PSpice files and waveform screenshots
- [ ] Photo of the board, and of the board on the car
- [ ] Oscilloscope capture of the trip delay

## My role

I simulated the circuit, laid out the PCB and tested the board as part of Team Arion, Nitte Meenakshi Institute of Technology.
