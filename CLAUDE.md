# AgroNode-FW — Firmware

## Target Hardware
- MCU: STM32L476RG (LQFP64)
- Board: AgroNode-HW Rev 1.1 (custom PCB)
- Hardware revision: HW_REV_11
- Clock: 4 MHz MSI at boot → 80 MHz PLL during LoRa TX → 4 MHz MSI during sleep
- See @docs/HARDWARE.md for full schematic notes and pin map

## Toolchain & Build
- Build system: PlatformIO + arm-none-eabi-gcc 12.3
- Compile:  `pio run`
- Flash:    `pio run --target upload`
- Clean:    `pio run --target clean`
- Monitor:  `pio device monitor --baud 115200`

## Run Tests
- Unit tests (host): `pio test -e native`
- On-target tests:   `pio test -e target`
- Single test:       `pio test -e native -f test_frame_encoder`

## Code Style
- Language: C11, no C++
- See @.claude/rules/coding-style.md for full naming and file conventions
- HAL calls always go through the BSP layer — never call LL_ or HAL_ directly from application code
- No dynamic memory allocation anywhere — all buffers are statically allocated

## Memory Constraints
- Flash: 1 MB total — keep firmware under 700 KB (leave headroom for future OTA)
- RAM: 128 KB — FreeRTOS heap set to 48 KB, max stack per task 512 bytes
- No `printf` anywhere — use `LOG_INF` / `LOG_WRN` / `LOG_ERR` macros from `include/log.h`

## Hardware Interfaces
See @docs/HARDWARE.md for the full pin map. Key interfaces:
- UART2 (PA2/PA3):     debug console, 115200 8N1 (disabled in production build)
- UART1 (PB6/PB7):     Teros-54 soil sensor, SDI-12 timing emulated in software
- SPI1  (PA5/PA6/PA7): SX1276 LoRa module, CS on PA4, DIO0 interrupt on PB0
- I2C1  (PB8/PB9):     SHT31 humidity/temperature sensor at address 0x44
- ADC1_IN5 (PA0):      SEN0640 PAR light sensor (0–3.3 V analog output)
- ADC1_IN9 (PB1):      Battery voltage via 1:2 resistor divider

## Protocol Specs
See @docs/PROTOCOL.md for all frame definitions.
- All frames are little-endian
- LoRa topic: `agro/[node_id]/reading`
- Current frame version: 0x01

## IMPORTANT Rules
- See @.claude/rules/safety.md for the full list
- NEVER disable the watchdog (8 s timeout) in production code
- NEVER call `HAL_Delay()` — use `vTaskDelay()` or hardware timers
- ALWAYS check return codes from BSP and sensor driver functions
- ALWAYS update HARDWARE.md before reassigning any pin
- Do not commit `CLAUDE.local.md`, `.env`, or `secrets.h`

## Known Issues & Errata
See @docs/DEBUGGING.md for the full list.
Key active issue: BUG-003 — Teros-54 SDI-12 CRC occasionally fails at temperatures below 5 °C.

## Current Status
See @docs/HANDOFF.md for what is working, in progress, and next steps.

## Machine-Specific Config
See @CLAUDE.local.md for local programmer paths, COM ports, and credentials.
