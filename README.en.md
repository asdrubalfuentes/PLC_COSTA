<div align="center">

# PLC_COSTA

**A custom PLC for pump rooms, built on the WCH CH32V307 RISC-V microcontroller: industrial I/O, Ethernet, storage and a real-time clock on a single board.**

![RISC-V](https://img.shields.io/badge/RISC--V-CH32V307VCT6-283272?logo=riscv&logoColor=white) ![MounRiver](https://img.shields.io/badge/IDE-MounRiver_Studio-0A66C2) ![C](https://img.shields.io/badge/language-C-A8B9CC?logo=c&logoColor=white) ![Status](https://img.shields.io/badge/status-prototype-orange) ![License](https://img.shields.io/badge/license-MIT-green)

[🇪🇸 Español](README.md) · 🇬🇧 **English**

</div>

## 🎯 Goal

Design a **programmable logic controller dedicated to pump rooms** (apartment buildings, residential complexes, water plants) that replaces a commercial PLC with a cheaper, locally repairable unit tailored exactly to the application: pump control, duty alternation, levels, pressure and alarms.

## ✨ Highlights

- **32-bit RISC-V MCU** WCH CH32V307VCT6 (144 MHz, 288 KB flash, built-in 10M Ethernet, 2 USB ports).
- **Board I/O map defined** (`User/main.h`): **6 analog inputs**, **2 analog outputs**, **17 digital inputs** and **24 digital outputs**.
- **Real PLC peripherals:** Ethernet with link and activity LEDs, **microSD** slot (SDIO), FT24C32A **I²C EEPROM**, **Winbond SPI flash**, **RTC** crystal, user button and debug USART.
- **Efficient analog acquisition:** calibrated ADC with **circular DMA** and 64-sample averaging per reading, without loading the CPU.

## 📍 Current status

Early-stage prototype. The current firmware validates the hardware base:

- Clock, GPIO and USART initialisation (`printf` at 115200 baud).
- ADC calibration and continuous DMA conversion, with averaging and the value printed to the console.
- Heartbeat LEDs toggling every 100 ms.

Next steps: reading all inputs, pump control logic, Modbus communication (RTU/TCP) and logging to microSD.

## 🛠️ Build and flash

1. Open the project (`PLC_COSTA.wvproj`) in **MounRiver Studio**.
2. Build; the binary ends up in `obj/PLC_COSTA.hex` / `.elf`.
3. Flash with a **WCH-LinkE** over SWD (SWDIO/SWCLK pins) using the `PLC_COSTA.launch` configuration.
4. Watch the output on USART1 at 115200 baud.

## 📁 Structure

```
User/        application: main.c, main.h (pin map), interrupts and system
Peripheral/  WCH CH32V30x peripheral library
Core/        RISC-V core
Startup/     assembly start-up code
Debug/       delays and printf over USART
Ld/          linker script
```

## 🔗 Related projects

- [orchetra](https://github.com/asdrubalfuentes/orchetra) — well telemetry system (LoRa, Modbus, PLC, HMI).
- [ayModbusConverter](https://github.com/asdrubalfuentes/ayModbusConverter) — Modbus TCP ⇄ RTU gateway.

## 📄 License

[MIT](LICENSE).

---

## 👤 Author

**Asdrúbal José Fuentes** — founder of **[AYSAFI · Engineering & Technology](https://aysafi.com)**, Coquimbo, Chile.

End-to-end engineering: electronic design, embedded firmware, industrial communications (Modbus, LoRa, MQTT) and web software for automation, telemetry and IoT. Technology built outside the big capital cities, with a focus on efficient and sustainable solutions.

📧 [asdrubal@aysafi.com](mailto:asdrubal@aysafi.com) · 🌐 [aysafi.com](https://aysafi.com) · 🗂️ [More projects](https://github.com/asdrubalfuentes)

> Need something similar for your plant, building or project? Get in touch.

<p align="center"><a href="https://aysafi.com"><img src="https://raw.githubusercontent.com/asdrubalfuentes/miHMI/main/assets/logos/src/LOGO%20AYSAFI%20-%20Horizontal.svg" alt="AYSAFI · Ingeniería y Tecnología" width="220"></a></p>
