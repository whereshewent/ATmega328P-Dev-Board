# ATmega328P Development Board & Firmware v1.4

A **60 mm × 40 mm** 2-layer microcontroller development board and embedded C firmware built around the **ATmega328P (TQFP-32)**, designed and verified in **Proteus 8 (ISIS & ARES)** and **Atmel Studio**.

> **Note:** This is an introductory course project verified through Proteus VSM circuit simulation, Atmel Studio debugging, and ARES DRC/CRC layout checks (not physically manufactured).

## Hardware Renders

### 3D View (Top & Bottom)

| Top Isometric View | Bottom Ground Plane View |
| :---: | :---: |
| ![3D Top View](images/3d_top.png) | ![3D Bottom View](images/3d_bottom.png) |

### 2D PCB Layers

| Top Copper & Silkscreen | Bottom Copper (`GND` Pour) |
| :---: | :---: |
| ![Top Layer](images/top_layer.png) | ![Bottom Layer](images/bottom_layer.png) |

### Circuit Schematic

![Circuit Schematic](images/schematic.png)

---

## Overview

This board is built around an **ATmega328P** running on an external **16 MHz** crystal oscillator (`22 pF` load caps) with `7805` `5V` linear regulation, `AVCC`/`AREF` decoupling, and standard `2×3` **ICSP** and `4-pin` **UART** headers. Onboard I/O includes an RC-debounced SPDT switch, tactile reset button, ADC potentiometer, status LED, and PWM piezo sounder. The accompanying bare-metal C firmware (`main.c`) was compiled, simulated, and verified in **Atmel Studio** alongside **Proteus VSM** to validate GPIO, ADC, UART, and timer-driven buzzer functionality. The 2-layer PCB features a continuous bottom-layer `GND` copper pour (`T12` signals, `T20` power) and passes all **CRC** and **DRC** checks with exported Gerber/Excellon files.
