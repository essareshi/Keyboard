# Custom 65% Mechanical Keyboard

A from-scratch design and build of a fully programmable 65% mechanical keyboard, featuring a custom PCB powered by a Raspberry Pi Pico running KMK firmware.

![Assembled Keyboard](./assets/assemble_7.png)

## Project Overview

The goal of this project was to move beyond pre-built kits and deeply understand the electrical and firmware principles behind a core input device.

The result is a robust, fully functional keyboard with custom key mapping, built on a soldered N-key rollover matrix with ghosting protection.

## Technical Specifications

| Feature | Implementation |
| :--- | :--- |
| **Microcontroller** | RP2040 (Raspberry Pi Pico) |
| **Firmware** | KMK |
| **Layout** | 65% (66 + 1(RE) keys) |
| **Ghosting Protection** | 1N4148 Through-Hole Diodes |
| **Connectivity** | Micro-USB |
| **Case** | 3D Printed (PLA) |
| **Key Switches** | Gateron EF Grayish (Tactile) |

## PCB Design

The custom PCB was designed in KiCad, incorporating the matrix layout, diode placements, and breaks for a spacebar stabilizer. The design prioritizes clean routing.

![PCB Schematic](./assets/schematic.png)

## Skills Demonstrated

**CAD & Mechanical Design (Fusion 360):** Designed the keyboard case and plate, focusing on ergonomic form, structural integrity, and precise tolerances for component integration.

**PCB Design (KiCad):** Architected the entire electrical system; developed the schematic, routed the PCB layout for an 8x9 switch matrix with diode ghosting protection, and generated production-ready Gerber files.

## Gallery

![](./assets/assemble_1.png)
![](./assets/assemble_2.png)
![](./assets/assemble_5.png)
![](./assets/assemble_6.png)