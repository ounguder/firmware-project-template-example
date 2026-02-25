# Hardware Reference — AgroNode-HW Rev 1.1

## Board Overview
- MCU: STM32L476RG (LQFP64), 1 MB flash, 128 KB RAM
- Board: AgroNode-HW Rev 1.1 (custom 4-layer PCB, 60 × 40 mm)
- Supply: 3.7 V LiPo (3000 mAh) → MCP1700 LDO → 3.3 V
- Solar charging: CN3791 MPPT charger (not controlled by firmware)
- Programming: SWD via 4-pin header (SWDIO, SWDCLK, GND, 3V3)
- Rev 1.0 → 1.1 change: added 4.7 kΩ pull-ups on PB8/PB9 (I2C1)

---

## Pin Map

| Pin | Signal | Direction | Peripheral | Notes |
|-----|--------|-----------|-----------|-------|
| PA0 | PAR_ANALOG | IN | ADC1_IN5 | SEN0640 output, 0–3.3 V |
| PA1 | — | — | — | Reserved |
| PA2 | DBG_TX | OUT | UART2 | Debug console TX, 115200 baud |
| PA3 | DBG_RX | IN | UART2 | Debug console RX, 115200 baud |
| PA4 | LORA_CS | OUT | GPIO | SX1276 chip select, active low |
| PA5 | SPI1_SCK | OUT | SPI1 | LoRa SCK, max 10 MHz |
| PA6 | SPI1_MISO | IN | SPI1 | LoRa MISO |
| PA7 | SPI1_MOSI | OUT | SPI1 | LoRa MOSI |
| PA13 | SWDIO | BIDIR | SWD | Programming/debug — do not reassign |
| PA14 | SWDCLK | IN | SWD | Programming/debug — do not reassign |
| PB0 | LORA_DIO0 | IN | EXTI0 | SX1276 TX-done / RX-done IRQ, rising edge |
| PB1 | VBAT_ADC | IN | ADC1_IN16 | Battery voltage via 1:2 divider (R1=R2=100 kΩ) |
| PB6 | TEROS_TX | OUT | UART1 | SDI-12 TX (half-duplex via direction pin) |
| PB7 | TEROS_RX | IN | UART1 | SDI-12 RX |
| PB8 | I2C1_SCL | OUT | I2C1 | SHT31 clock, 400 kHz, 4.7 kΩ pull-up to 3.3 V |
| PB9 | I2C1_SDA | BIDIR | I2C1 | SHT31 data, 4.7 kΩ pull-up to 3.3 V |
| PC8 | PWR_SENSOR | OUT | GPIO | VCC_SENSOR enable, active high |
| PC10 | PWR_LORA | OUT | GPIO | VCC_LORA enable, active high |
| PC13 | LED_STATUS | OUT | GPIO | Green LED, active low, for debug only |

---

## Power Architecture

```
LiPo 3.7 V (3000 mAh)
       │
   [CN3791]  ←── Solar panel (6 V, 2 W)
       │
     3.7 V ──────────────────────────────── VBAT_ADC (via R1/R2 divider)
       │
   [MCP1700 LDO]
       │
     3.3 V ──── STM32L476 (always on)
             ├── PC10 ──── [P-MOSFET] ──── VCC_LORA ──── SX1276
             └── PC8  ──── [P-MOSFET] ──── VCC_SENSOR ──── Teros-54, SHT31, SEN0640
```

- MCU quiescent in Stop mode: ~2.5 µA (measured on Rev 1.1 bench)
- SX1276 in sleep mode via VCC_LORA off: 0 µA additional draw
- Sensor rail in sleep: 0 µA (VCC_SENSOR off)
- LoRa TX peak: ~120 mA at 3.3 V for ~370 ms
- Estimated battery life: ~7 months at 15-min interval (calculated, not yet validated)

---

## External Components

| Component | Interface | Address / CS | Function | Datasheet |
|-----------|-----------|-------------|---------|-----------|
| SX1276 | SPI1 | CS: PA4 | LoRa transceiver, 868 MHz | `docs/datasheets/SX1276.pdf` |
| SHT31-DIS | I2C1 | 0x44 | Air temp + humidity | `docs/datasheets/SHT31.pdf` |
| Teros-54 | UART1 (SDI-12) | — | Soil VWC + soil temp | `docs/datasheets/Teros-54.pdf` |
| SEN0640 | ADC1_IN5 | — | PAR light sensor, analog out | `docs/datasheets/SEN0640.pdf` |
| MCP1700-3302E | — | — | 3.3 V LDO regulator | — |
| CN3791 | — | — | Solar MPPT charger | `docs/datasheets/CN3791.pdf` |

---

## Flash Memory Map

| Region | Start Address | Size | Contents |
|--------|-------------|------|---------|
| Vector table | 0x08000000 | 1 KB | IRQ vector table (STM32 default) |
| Application | 0x08000400 | 1022 KB | Firmware image |
| NVM config | 0x080FF800 | 2 KB | Node ID, calibration offsets, LoRa params |

NVM config page is the last 2 KB of flash. Erased + rewritten by `config_save()`.
Never write to NVM during LoRa TX or sensor reads (flash write halts all bus access for ~3 ms).

---

## Clock Tree

- MSI (4 MHz): startup and sleep clock
- PLL: 4 MHz MSI × 20 / 1 = 80 MHz system clock (active only during LoRa TX)
- LSE: 32.768 kHz crystal (X1) for RTC — provides 1 Hz tick and alarm wake-up
- UART2 clock source: APB1 (PCLK1) — 4 MHz in sleep → 80 MHz during active
- SPI1 clock: APB2 (PCLK2) / 8 = 10 MHz during active phase
- I2C1 clock source: HSI16 (16 MHz, independent of PLL — needed for I2C timing spec)

---

## Hardware Errata & PCB Rework Notes

| Rev | ID | Issue | Workaround | Status |
|-----|----|-------|------------|--------|
| 1.0 | HW-001 | I2C pull-ups missing on PB8 / PB9 | Bodge 4.7 kΩ resistors between PB8→3V3 and PB9→3V3 | Fixed in Rev 1.1 |
| 1.0 | HW-002 | LORA_DIO0 (PB0) has no pull-down — floats during LoRa sleep | Enable internal pull-down in firmware: `GPIO_PULLDOWN` | Firmware workaround in place |
| 1.1 | HW-003 | SEN0640 output saturates at 3.35 V in direct sunlight, exceeding ADC VREF | Add 10 kΩ / 1 kΩ voltage divider on PA0 in Rev 1.2 | Open — software clamp at 4095 for now |
