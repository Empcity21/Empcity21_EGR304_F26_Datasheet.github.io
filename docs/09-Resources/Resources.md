---
title: Resources
---

# Resources

**Zice Sun** · Team 103 · Project: **GripRx**

## Final MPLAB X Project

[Download the final force sensing board MPLAB X project (ZIP)](Force_Board_Final_Firmware.zip)

This is the firmware that ran on the force sensing board in the team system verification. It reads the load cell through the INA125P and the ADC, tares at power-up, counts repetitions, drives the FORCE_OK safety line and the FORCE_ANA DAC output, talks to the UI board on UART1 and to the motor board on UART3, and prints its state to the USB terminal on UART5 every 0.5 s. The MCC configuration is described on the [Component Selection](../02-Component-Selection/Component-Selection.md#mcc-configuration) page. The test firmware for the subsystem hardware verification is on the [Microcontroller Code](../07-Microcontroller-Code/Microcontroller-Code.md) page.

To build it, open the folder in MPLAB X (v6.35, XC8 v3.10, PIC18F-Q DFP), then Clean and Build.

## Final System

![The force sensing board in the final GripRx system, with the load cell on terminal block J4 and ribbon cables to the UI and motor boards](../06-PCB-Design/pcb-in-system.jpg){ width="600" }

**Figure 1.** The force sensing board in the final system. Photos of the whole system are on the [team website](https://egr304-2026-f-103.github.io/09-Resources/).

## CAD

The force sensing board has no 3D-printed or machined parts, so there are no mechanical CAD files. The KiCad schematic and PCB project is on the [PCB Design](../06-PCB-Design/PCB-Design.md) page.
