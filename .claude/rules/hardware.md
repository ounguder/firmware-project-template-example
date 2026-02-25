# Hardware Rules — AgroNode-FW

## Peripheral Ownership

Each peripheral is owned by exactly one software module.
No two modules may access the same peripheral without a mutex.
**Before reassigning any pin: update HARDWARE.md first, then update this table.**

| Peripheral | Pins | Owner Module | Notes |
|-----------|------|-------------|-------|
| UART1 | PB6 / PB7 | `teros_driver` | SDI-12 timing emulated; 1200 baud, half-duplex |
| UART2 | PA2 / PA3 | `debug_console` | 115200 8N1; disabled in production build |
| SPI1 | PA5 / PA6 / PA7 | `lora_driver` | Max 10 MHz; CS on PA4, active low |
| I2C1 | PB8 / PB9 | `sht31_driver` | 400 kHz fast mode; only one device on bus |
| ADC1_IN5 | PA0 | `par_sensor` | PAR light, 0–3.3 V; 12-bit, oversampled ×8 |
| ADC1_IN9 | PB1 | `battery_monitor` | VBAT via 1:2 divider; sampled every 60 s |
| TIM2 | — | `teros_driver` | SDI-12 bit-bang timing — do not use for other purposes |
| RTC | — | `rtc_manager` | LSE crystal; provides Unix timestamps for frame header |

## Power Domains

| Rail | Controlled By | GPIO | Active | Stabilisation Delay |
|------|-------------|------|--------|-------------------|
| VCC_3V3 | Always on | — | — | — |
| VCC_SENSOR | `power_manager` | PC8 | High | 80 ms (Teros-54 startup time) |
| VCC_LORA | `power_manager` | PC10 | High | 10 ms (SX1276 POR) |

- Power down VCC_SENSOR before entering Stop mode — Teros-54 draws 3 mA even idle
- Power down VCC_LORA before Stop mode — SX1276 draws 1.6 mA in sleep mode
- Sequence on wake-up: enable VCC_LORA → wait 10 ms → enable VCC_SENSOR → wait 80 ms → begin reads

## Timing Constraints

| Operation | Budget | Hard Deadline | Consequence if Missed |
|-----------|--------|--------------|----------------------|
| LoRa TX window | 400 ms | Yes | Gateway misses the burst window — data lost |
| Teros-54 full read | 800 ms | No | WDG must be fed inside `teros_driver` if > 4 s |
| SHT31 measurement | 15 ms | No | — |
| Watchdog feed interval | < 8 s | Yes | MCU reset |
| RTC sync (NTP via LoRa) | Once per 24 h | No | Timestamp drift < 30 s acceptable |

## ADC Reference

- VREF: 3.3 V (tied to VCC_3V3 via 100 nF decoupling)
- Resolution: 12-bit (0–4095)
- Oversampling: ×8, right-shifted by 3 → effective 13-bit
- PAR conversion: `par_umol = (adc_raw * 3300) / 4095` (sensor output is linear 0–3.3 V = 0–2000 µmol/m²/s)
- Battery conversion: `vbat_mv = ((adc_raw * 3300) / 4095) * 2` (1:2 divider)
- Battery full = 4200 mV, empty = 3300 mV, report as percentage in frame

## Hardware Errata

See @docs/DEBUGGING.md for the full errata list. Key items:
- STM32L476 errata 2.2.4: I2C SCL stretched during STOP — add 1 µs delay after STOP
- SX1276: FIFO corrupts if CS deasserted before final SCK falling edge — hold CS 100 ns after last byte
- AgroNode-HW Rev 1.0: I2C pull-ups missing on PB8/PB9 — Rev 1.1 fixed this (4.7 kΩ added)
