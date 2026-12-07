---
title: Hardware V2.0
---

# Hardware V2.0: Force Sensing Board

**Zice Sun** · Team 103 · Project: **GripRx**

## Overview

The Rev B force sensing board worked in the subsystem and team system verifications: it measured grip force, counted repetitions and released the motor through FORCE_OK. Bringing it up and connecting it to the other two boards still exposed four weak points. A Version 2.0 of the board would fix each one; the numbered boxes in Figures 1 and 2 mark where each change goes on the current schematic.

![Schematic sheet 1 of the force sensing board with three areas marked for Version 2.0: 1 the J2 ribbon connector to the motor board, 2 the Curiosity Nano power jumpers, 3 the test points](v2-sheet1-annotated.png)

**Figure 1.** Schematic sheet 1 (Rev B) with the Version 2.0 changes marked: 1, the J2 connector to the motor board; 2, the Curiosity Nano power jumpers; 3, the test points.

![Schematic sheet 2 of the force sensing board with the load cell connector and the INA125P instrumentation amplifier marked for Version 2.0](v2-sheet2-annotated.png)

**Figure 2.** Schematic sheet 2 (Rev A) with the load-cell input and instrumentation amplifier marked (change 4).

## 1. A stronger ground and no analog signal on the motor link

**What happened.** J2 carries one ground wire (pin 8) and the analog copy of the force, FORCE_ANA (pin 6). During the team system test, the motor board read FORCE_ANA as 11–15 kg while the real force was close to zero, whenever the motor was running. The motor current returning through the single ground wire shifted the motor board's ground relative to mine, and that offset appeared directly in the analog reading. The motor board's second over-force check kept tripping, so the motor stopped before its setpoint until its firmware filtered and effectively disabled that check.

**Version 2.0.** Use the spare pin 7 of J2 as a second ground, and remove FORCE_ANA from the ribbon. The force value already travels over the UART, where a ground offset of a volt does not change the number, and FORCE_OK remains the hardware safety line. If an analog copy is kept, it should be buffered and sent with its own ground return. This change frees RA2 (DAC1) and removes the only signal on the board that depended on both boards sharing exactly the same ground.

## 2. A board that can be programmed and tested from USB alone

**What happened.** With JP1 (+5 V to VTG) and JP2 (VOFF to GND) fitted, the Curiosity Nano's own regulator is off and the Nano runs from my L7805. When I powered the board from USB only, before plugging in the 9 V adapter, the Nano had no supply, and the board reset over and over, printing its start-up banner again and again on the terminal. It took time to see that the cause was the missing adapter and not the firmware.

**Version 2.0.** Replace the two jumpers with a diode-OR (two Schottky diodes from the USB VBUS and from the L7805 output) so the Nano is powered from whichever source is present, and add a power LED on the +5 V rail next to the Nano rather than only at the regulator. If the jumpers stay, the silkscreen should state the rule ("JP1 + JP2 fitted: 9 V adapter required").

## 3. Test points on every board-to-board signal

**What happened.** TP4–TP7 make each stage of the signal chain easy to check with a multimeter, but the UART lines and the safety lines have no test points. During integration, the key measurement was the idle voltage of the motor board's transmit line on J2 pin 2 (0.23 V with the cable in, 5 V with it out), which showed that the cable was plugged in rotated. I had to probe the back of the ribbon header to find it.

**Version 2.0.** Add test points for UART_F2U, UART_U2F, UART_F2M, UART_M2F, UI_RUN and FORCE_OK, labeled with the signal name. With them, a cable or pin problem can be found with a multimeter in a minute, without disconnecting anything.

## 4. A second source for the amplifier and a labeled load-cell input

**What happened.** The INA125P was on back-order when the school placed its order, and for a while the only fallback was to build the gain stage from the class op amp, which would have changed the gain and the accuracy. The load cell's four wires go into the J4 terminal block, and the wire colors had to be looked up each time it was reconnected.

**Version 2.0.** Lay out a second, pin-compatible footprint (or a small adapter footprint) for a currently stocked instrumentation amplifier, so the board can be built with either part, and put the gain resistor R2 in a socket so the gain can be adjusted during calibration. Print E+, S+, S− and E− with the matching wire colors next to J4 on the silkscreen.

## Summary

| # | Change | Why | Schematic area |
|---|---|---|---|
| 1 | Second ground on J2 pin 7; remove or buffer FORCE_ANA | Motor current shifted the ground and corrupted the analog force on the motor board | J2, RA2 |
| 2 | Diode-OR power for the Nano, power LED at the Nano | The board reset repeatedly when powered from USB with the jumpers fitted | JP1, JP2, VTG |
| 3 | Test points on all UART and safety lines | Integration faults were found by probing the ribbon header | Test points, J1, J2 |
| 4 | Second amplifier footprint, socketed gain resistor, labeled J4 | INA125P back-order; repeated load-cell wiring look-ups | U3, R2, J4 |
