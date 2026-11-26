---
title: Microcontroller Code
---

# Microcontroller Code: Force Sensing Board

**Zice Sun** · Team 103 · Project: **GripRx**

## Overview

This page holds the firmware I used to verify the force sensing board hardware for the Subsystem Hardware Verification assignment. It runs on the PIC18F57Q43 Curiosity Nano and was built in MPLAB X with the XC8 compiler and MPLAB Code Configurator (MCC) Melody. One `main.c` covers every test. A `TEST_MODE` setting at the top of the file selects the test, because some pins have a different job in each test.

| `TEST_MODE` | What it tests | Grading items |
|---|---|---|
| 1 | Programming over USB, debug LED and button, ribbon connector outputs and inputs | Microcontroller Programmability, Ribbon Connector Check |
| 2 | Load cell signal read by the ADC, plus the FORCE_OK and FORCE_ANA outputs to the motor board | Subsystem Checks (analog sensor) |

## Download

- [MPLAB X project, packaged (ZIP)](Microcontroller_Programmability.zip)

## Hardware Setup

The board runs from the 9 V adapter on J3, with jumper caps on JP1 (board +5 V to the Nano's VTG pin) and JP2 (VOFF to ground, which turns off the Nano's own regulator). USB stays connected for programming and for the serial terminal, which shows the `printf` output at 9600 baud.

## MCC Configuration

| Peripheral or pin | Setting | Use |
|---|---|---|
| Clock | HFINTOSC, 64 MHz | System clock |
| UART1 | RF0 TX, RF1 RX, 9600 baud, printf redirected | USB serial terminal |
| ADC | Basic mode, right-justified, VDD and VSS references, ADCRC clock, input RA0 (ANA0) | Filtered load cell signal (FORCE_FILT, TP5) |
| DAC1 | VDD and VSS references, output DAC1OUT1 on RA2 | FORCE_ANA to the motor board (J2 pin 6) |
| RD2 `DBG_LED` | Digital output | Debug LED D2 |
| RD3 `DBG_BTN` | Digital input (R11 pull-up on the board) | Debug button SW1 |
| RC2 `UART_F2U` | Digital output | J1 pin 1, to the UI board |
| RC3 `UART_U2F` | Digital input, weak pull-up | J1 pin 2, from the UI board |
| RD0 `UI_RUN` | Digital input (R9 pull-down on the board) | J1 pin 3, run signal from the UI board |
| RA3 `UART_F2M` | Digital output | J2 pin 1, to the motor board |
| RA4 `UART_M2F` | Digital input, weak pull-up | J2 pin 2, from the motor board |
| RA6 `FORCE_OK` | Digital output | J2 pin 3, force flag to the motor board |

## Test Mode 1: Programming and Ribbon Connectors

After programming, the debug LED blinks once a second, and pressing the debug button prints `button pressed`. This shows that the program loaded over USB is running on the board.

The ribbon connector test checks every pin assigned to me on the team block diagram:

| Connector pin | PIC pin | Direction | Test |
|---|---|---|---|
| J1-1 | RC2 | Output | Switches between 0 V and 5 V every second |
| J1-2 | RC3 | Input | Reads 1 when open (pull-up), 0 when connected to ground |
| J1-3 | RD0 | Input | Reads 0 when open (pull-down), 1 when connected to +5 V |
| J2-1 | RA3 | Output | Switches between 0 V and 5 V every second |
| J2-2 | RA4 | Input | Reads 1 when open (pull-up), 0 when connected to ground |
| J2-3 | RA6 | Output | Switches between 0 V and 5 V every second |
| J2-6 | RA2 | Output | DAC set to 0 or 255, about 0 V and 5 V |
| J1-8, J2-8 | — | Ground | Continuity to the board ground (TP3) |

## Test Mode 2: Analog Sensor

At startup the program averages 64 ADC readings with no load to find the zero point. Pressing the debug button zeroes it again. Every 200 ms it averages 16 readings of RA0 and prints the ADC count, the voltage at TP5 and the force in kilograms.

The load cell gives about 0.1 mV per kilogram (1.0 mV/V at 5 V excitation, 50 kg full scale). The INA125P has a gain of 604, so the amplified signal rises about 60 mV per kilogram from its 1.24 V reference. With the 12-bit ADC and a 5 V reference, that is about 49.5 counts per kilogram.

| Stage | Where it is measured | Expected with no load | Expected change |
|---|---|---|---|
| Before the amplifier | J4-2 to J4-3 | Under 1 mV | About +0.1 mV per kg |
| After the amplifier | TP4, then TP5 after the RC filter | About 1.24 V | About +60 mV per kg |
| Microcontroller reading | `V(TP5)` on the serial terminal | Matches the meter at TP5 | Follows the force |

The same mode also drives the outputs to the motor board. FORCE_OK (RA6, J2 pin 3) goes high and the debug LED turns on when the force reaches 5 kg. FORCE_ANA (DAC1 on RA2, J2 pin 6) outputs the force as 0 V to 5 V for 0 kg to 40 kg.

## Use of Generative AI

I used Claude (Anthropic) for this assignment. Claude checked and debugged my verification code and MCC setup, and drafted this page. I soldered and tested the board, configured MCC, built and programmed the firmware, and ran every test myself. Queries:

1. "Look at the requirements and give me the complete check-off process."

2. "Create a Power Check table based on my board's connections."

3. "UART messages isn't displaying on Putty. Check my MCC setup."

4. "Check that everything is OK now." (my MPLAB X project folder)

5. "Make the skeleton md file for the microcontroller code page."
