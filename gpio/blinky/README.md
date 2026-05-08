# ESP32 IDF Firmware Basics

## Overview

This repository contains foundational ESP-IDF firmware experiments and learning exercises for the ESP32 platform.

The purpose of this repository is to build a strong understanding of:

- ESP-IDF workflow
- GPIO programming
- FreeRTOS basics
- Peripheral drivers
- Embedded firmware architecture
- Flashing and monitoring
- ESP32 runtime behavior
- Networking fundamentals
- Driver-level programming

Unlike Arduino-style sketches, the examples in this repository are intended to explore the lower-level architecture and workflow of ESP-IDF.

This repository acts as a firmware experimentation and learning space alongside larger system-level projects.

---

# Why ESP-IDF?

ESP-IDF (Espressif IoT Development Framework) is the official development framework for ESP32 microcontrollers.

ESP-IDF provides:

- Native ESP32 APIs
- Integrated FreeRTOS
- Driver-level hardware access
- OTA support
- Partition table management
- Networking stack integration
- Event-driven architecture
- Modular component-based firmware design

This makes ESP-IDF significantly more suitable for scalable embedded systems and IoT projects.

---

# Repository Goals

The objective of this repository is to:

- Learn ESP-IDF systematically
- Explore ESP32 peripherals individually
- Understand embedded firmware internals
- Build reusable firmware examples
- Create a reference library for future projects

---

# Current Experiments

## GPIO

### 1. Internal LED Blink

Project Directory:

```text
gpio/gpio_output_blink/
```

This project demonstrates a minimal GPIO output firmware using the onboard LED connected to GPIO2 on the ESP32 DevKit V1.

The example was used to explore:

- ESP-IDF project workflow
- Firmware build process
- Flashing firmware to ESP32
- Serial monitor usage
- GPIO driver APIs
- FreeRTOS task scheduling
- Runtime boot logs
- ESP32 application startup flow

---

# Concepts Explored in Blink Example

## GPIO Driver Usage

The firmware uses the ESP-IDF GPIO driver to:

- configure GPIO direction
- control output level
- reset pin configuration

Important APIs explored:

```c
gpio_reset_pin()
gpio_set_direction()
gpio_set_level()
```

---

## FreeRTOS Task Delay

The firmware uses:

```c
vTaskDelay(pdMS_TO_TICKS(1000));
```

instead of Arduino-style:

```c
delay(1000);
```

This demonstrates that ESP-IDF firmware already runs under FreeRTOS scheduling.

During task delay:

- other tasks may execute
- networking stack may run
- background services continue running

---

## Serial Logging

The firmware outputs runtime logs using:

```c
printf()
```

Logs are viewed using:

```bash
idf.py -p /dev/ttyUSB0 monitor
```

Example output:

```text
LED ON
LED OFF
```

---

## Build and Flash Workflow

Typical workflow used:

```text
Edit
→ Build
→ Flash
→ Monitor
```

Commands used:

```bash
idf.py build
idf.py -p /dev/ttyUSB0 flash
idf.py -p /dev/ttyUSB0 monitor
```

---

## Boot Process Observation

The serial monitor also exposed the ESP32 boot sequence:

```text
ROM Bootloader
    ↓
2nd Stage Bootloader
    ↓
Partition Table
    ↓
Firmware Loading
    ↓
FreeRTOS Startup
    ↓
app_main()
```

This helped establish the foundational understanding required for future OTA implementation.

---

---

# Repository Structure

```text
esp32-idf-firmware-basics/
├── gpio/
│   └── gpio_output_blink/
├── uart/
├── i2c/
├── spi/
├── adc/
├── pwm/
├── wifi/
├── freertos/
├── interrupts/
└── sensors/
```

As the repository grows, each module will contain focused standalone ESP-IDF examples.

---

# Development Environment

## Framework

ESP-IDF v5.5

## Target Board

ESP32 DevKit V1

## Operating System

Ubuntu Linux

---

# ESP-IDF Workflow

Typical firmware development workflow:

```text
Edit
→ Build
→ Flash
→ Monitor
```

---

# Common Commands

## Activate ESP-IDF Environment

```bash
getidf
```

---

## Build Firmware

```bash
idf.py build
```

---

## Flash Firmware

```bash
idf.py -p /dev/ttyUSB0 flash
```

---

## Open Serial Monitor

```bash
idf.py -p /dev/ttyUSB0 monitor
```

---

## Flash and Monitor Together

```bash
idf.py -p /dev/ttyUSB0 flash monitor
```

---

# Important Concepts Explored

## FreeRTOS-Based Execution

ESP-IDF applications run on top of FreeRTOS.

Unlike Arduino:

```text
setup()
loop()
```

ESP-IDF applications use:

```c
void app_main(void)
```

The firmware runs under a scheduler-driven multitasking environment.

---

## Component-Based Firmware Architecture

ESP-IDF organizes firmware into:

```text
components
```

Examples:

- GPIO drivers
- WiFi stack
- OTA system
- HTTP server
- NVS

This enables scalable firmware design.

---

## Boot Process

The ESP32 firmware boot flow:

```text
ROM Bootloader
    ↓
2nd Stage Bootloader
    ↓
Partition Table
    ↓
Application Firmware
    ↓
FreeRTOS Startup
    ↓
app_main()
```

---

# Firmware Build Outputs

ESP-IDF generates:

| File | Purpose |
|---|---|
| bootloader.bin | Second-stage bootloader |
| partition-table.bin | Flash memory layout |
| application.bin | Application firmware |

---

# Partition Tables and OTA

ESP-IDF firmware uses flash partition tables.

Typical OTA partition layout:

```text
nvs
otadata
phy_init
factory
ota_0
ota_1
```

This architecture enables:

- A/B firmware updates
- rollback support
- safe OTA updates
- recovery from failed firmware

---

# Future Areas of Exploration

Planned experiments include:

- WiFi initialization
- HTTP client/server
- MQTT
- ADC reading
- PWM generation
- Interrupt handling
- SPI communication
- I2C sensors
- UART communication
- FreeRTOS tasks and synchronization
- OTA firmware updates

---

# Learning Philosophy

The objective of this repository is not only to make peripherals work, but also to understand:

- why the firmware behaves a certain way
- how the ESP32 runtime works
- how FreeRTOS scheduling works
- how memory and flash are managed
- how modular firmware systems are designed

The repository emphasizes architecture and systems understanding rather than only functionality.

---

# Author

**Aditya Raman**

Embedded Systems | IoT | Systems Programming

- Focus Areas: Embedded Systems, IoT, Networking, Firmware Design
- Tech Stack: C/C++, ESP-IDF, Networking, Socket Programming, Git

