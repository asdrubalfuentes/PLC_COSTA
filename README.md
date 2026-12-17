<div align="center">

# PLC_COSTA

**PLC propio para salas de bombas, basado en el microcontrolador RISC-V WCH CH32V307: entradas y salidas industriales, Ethernet, almacenamiento y reloj de tiempo real en una sola placa.**

![RISC-V](https://img.shields.io/badge/RISC--V-CH32V307VCT6-283272?logo=riscv&logoColor=white) ![MounRiver](https://img.shields.io/badge/IDE-MounRiver_Studio-0A66C2) ![C](https://img.shields.io/badge/lenguaje-C-A8B9CC?logo=c&logoColor=white) ![Estado](https://img.shields.io/badge/estado-prototipo-orange) ![License](https://img.shields.io/badge/license-MIT-green)

🇪🇸 **Español** · [🇬🇧 English](README.en.md)

</div>

## 🎯 Objetivo

Diseñar un **controlador lógico programable dedicado a salas de bombas** (edificios, condominios, plantas de agua) que reemplace a un PLC comercial con un equipo más económico, reparable localmente y adaptado exactamente a la aplicación: control de bombas, alternancia, niveles, presión y alarmas.

## ✨ Lo más destacado

- **MCU RISC-V de 32 bits** WCH CH32V307VCT6 (144 MHz, 288 KB de flash, Ethernet 10M integrado, 2 USB).
- **Mapa de E/S de la placa definido** (`User/main.h`): **6 entradas analógicas**, **2 salidas analógicas**, **17 entradas digitales** y **24 salidas digitales**.
- **Periféricos de un PLC real:** Ethernet con LED de enlace y actividad, ranura **microSD** (SDIO), **EEPROM I²C** FT24C32A, **flash SPI Winbond**, cristal de **RTC**, botón de usuario y USART de depuración.
- **Adquisición analógica eficiente:** ADC calibrado con **DMA circular** y promediado de 64 muestras por lectura, sin cargar a la CPU.

## 📍 Estado actual

Prototipo en etapa temprana. El firmware actual valida la base de hardware:

- Inicialización de reloj, GPIO y USART (`printf` a 115200 baud).
- Calibración del ADC y conversión continua por DMA, con promedio y envío del valor por consola.
- LEDs de vida alternando cada 100 ms.

Próximos pasos: lectura de todas las entradas, lógica de control de bombas, comunicación Modbus (RTU/TCP) y registro en microSD.

## 🛠️ Compilar y programar

1. Abrir el proyecto (`PLC_COSTA.wvproj`) en **MounRiver Studio**.
2. Compilar (*Build*); el binario queda en `obj/PLC_COSTA.hex` / `.elf`.
3. Programar con un **WCH-LinkE** por SWD (pines SWDIO/SWCLK) usando la configuración `PLC_COSTA.launch`.
4. Ver la salida por el USART1 a 115200 baud.

## 📁 Estructura

```
User/        aplicación: main.c, main.h (mapa de pines), interrupciones y sistema
Peripheral/  librería de periféricos CH32V30x de WCH
Core/        núcleo RISC-V
Startup/     arranque en ensamblador
Debug/       retardos y printf por USART
Ld/          script de enlace
```

## 🔗 Proyectos relacionados

- [orchetra](https://github.com/asdrubalfuentes/orchetra) — sistema de telemetría de pozos (LoRa, Modbus, PLC, HMI).
- [ayModbusConverter](https://github.com/asdrubalfuentes/ayModbusConverter) — pasarela Modbus TCP ⇄ RTU.

## 📄 Licencia

[MIT](LICENSE).

---

## 👤 Autor

**Asdrúbal José Fuentes** — fundador de **[AYSAFI · Ingeniería y Tecnología](https://aysafi.com)**, Coquimbo, Chile.

Ingeniería de punta a punta: diseño electrónico, firmware embebido, comunicaciones industriales (Modbus, LoRa, MQTT) y software web para automatización, telemetría e IoT. Tecnología desarrollada desde regiones, con foco en soluciones eficientes y sustentables.

📧 [asdrubal@aysafi.com](mailto:asdrubal@aysafi.com) · 🌐 [aysafi.com](https://aysafi.com) · 🗂️ [Más proyectos](https://github.com/asdrubalfuentes)

> ¿Necesitas algo parecido para tu planta, condominio o proyecto? Escríbeme.

<p align="center"><a href="https://aysafi.com"><img src="https://raw.githubusercontent.com/asdrubalfuentes/miHMI/main/assets/logos/src/LOGO%20AYSAFI%20-%20Horizontal.svg" alt="AYSAFI · Ingeniería y Tecnología" width="220"></a></p>
