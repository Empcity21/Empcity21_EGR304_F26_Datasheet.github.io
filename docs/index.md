---
title: Welcome
---
<center>
<font size= "6">Zice Sun Datasheet</font><br>
as part of<br>
<font size= "8"> GripRx</font><br>
for<br>
<font size= "5"> Team 103 </font><br>

**Last updated: December 7, 2026**
</center>

## Introduction

This datasheet documents my individual contributions to the Team 103 
design project for EGR 304, Fall 2026.

### Project Summary

Team 103 is designing **GripRx**, a prescription-based automatic-resistance grip trainer for hand rehabilitation. The device measures the force a patient applies through a load cell and automatically sets its own mechanical resistance to the level prescribed by a therapist. The system is split into three boards, each built around a PIC18F57Q43 Curiosity Nano: a UI board, a force sensing board, and a motor board, connected in a daisy chain by 8-pin ribbon cables.

### My Contribution

I designed the **force sensing board**, the center board of the daisy chain. It measures grip force (load cell, INA125P instrumentation amplifier and a passive RC low-pass filter into the ADC), runs the training-session logic, and exchanges messages with the UI board and the motor board.

## Datasheet Pages

- [Block Diagram](01-Block-Diagram/Block-Diagram.md): individual block diagram of the force sensing board
- [Component Selection](02-Component-Selection/Component-Selection.md): candidate parts, choices and rationale for each major component, and the microcontroller pin table
- [Bill of Materials](03-BOM/BOM.md): every component on the board with order quantities, vendors, datasheets and purchase requests
- [Schematic](04-Schematic/schematic.md): two-sheet KiCad schematic of the force sensing board, with PDF and project downloads
- [Power Budget](05-Power-Budget/Power-Budget.md): worst-case current budget for the +5 V rail, regulator and 9 V wall adapter
- [PCB Design](06-PCB-Design/PCB-Design.md): two-layer KiCad layout of the force sensing board, with design checks and manufacturing files
- [Microcontroller Code](07-Microcontroller-Code/Microcontroller-Code.md): test firmware for the subsystem hardware verification, with the MCC configuration
- [Hardware V2.0](08-Hardware-V2/Hardware-V2.md): what I would change in a second version of the board, marked on the schematic
- [Resources](09-Resources/Resources.md): the final MPLAB X firmware project used in the team system

## Team Website

- [Team 103 GripRx website](https://egr304-2026-f-103.github.io/): team organization, user needs, product requirements, design ideation, team block diagram, software, Version 2.0 and reflection
