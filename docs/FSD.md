# Full System Design — AgroNode-FW

## 1. Purpose & Scope

### Goal
AgroNode-FW is the embedded firmware for a battery-powered soil monitoring node
deployed in agricultural fields as part of the EcoTwin project. The node reads
soil volumetric water content, soil temperature, air temperature, humidity, and
PAR (photosynthetically active radiation) every 15 minutes, encodes the readings
into a compact binary frame, and transmits them over LoRa to a gateway.
This firmware covers the field node only — the gateway and backend are separate repositories.

### In Scope (v1 — field test phase)
- Sensor acquisition: Teros-54 (soil VWC + soil temp), SHT31 (air temp + humidity), SEN0640 (PAR)
- Battery monitoring via ADC
- Binary frame encoding (19 bytes, little-endian)
- LoRa transmission via SX1276
- Low-power sleep between readings (FreeRTOS tickless idle + Stop mode)
- Error bitmask reporting per sensor group
- RTC-based timestamps
- Unit tests for frame encoder and all sensor parsers

### Out of Scope (v1)
- OTA firmware update
- GPS / location tagging
- Production PKI / encrypted LoRa payloads
- Fleet management or remote configuration

---

## 2. Target Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| MCU | STM32L476RG (LQFP64) | — |
| HAL | STM32Cube HAL + LL | v1.17.2 |
| RTOS | FreeRTOS | v10.5.1 |
| Build | PlatformIO + arm-none-eabi-gcc | gcc 12.3, pio 6.x |
| Test | Unity | v2.5.2 |

---

## 3. High-Level Architecture

```
[Teros-54]  [SHT31]  [SEN0640]  [VBAT ADC]
     │           │         │           │
     └───────────┴─────────┴───────────┘
                           │
                   [sensor_manager]       ← acquires all readings, sets ERR bitmask
                           │
                   [frame_encoder]        ← packs sensor_reading_t into 19-byte frame
                           │
                   [lora_driver]          ← transmits via SX1276 over LoRa
                           │
                      [Gateway]           ← separate repo (gateway-fw)
                           │
                      [MQTT Broker]       ← mosquitto
                           │
                      [iot-backend]       ← decoder, InfluxDB, Grafana
```

---

## 4. Functional Requirements

| ID | Requirement |
|----|-------------|
| FR-01 | The firmware shall read all sensors every 15 minutes |
| FR-02 | The firmware shall encode one 19-byte binary frame per reading cycle |
| FR-03 | The firmware shall transmit the frame over LoRa within 400 ms of encoding |
| FR-04 | The firmware shall enter low-power Stop mode between reading cycles |
| FR-05 | The firmware shall detect per-sensor failures and report them via the ERR bitmask |
| FR-06 | The firmware shall embed a Unix timestamp from the RTC in every frame |
| FR-07 | The firmware shall report battery voltage in every frame |
| FR-08 | The firmware shall roll over the SEQ counter (0–255, wraps to 0) |

## 5. Non-Functional Requirements

| ID | Requirement |
|----|-------------|
| NFR-01 | Firmware image must fit within 700 KB flash |
| NFR-02 | Average current draw in sleep must not exceed 15 µA |
| NFR-03 | Peak current during LoRa TX must not exceed 150 mA |
| NFR-04 | Frame encoding must be deterministic — same inputs always produce same byte sequence |
| NFR-05 | Must operate reliably over -20 °C to +60 °C ambient range |
| NFR-06 | Battery life target: 6 months on a 3000 mAh LiPo at 15-minute reading interval |

---

## 6. Data Model

### Sensor Reading Frame — 19 bytes, little-endian

```
Byte:  00   01   02   03   04   05   06   07   08   09   10   11   12   13   14   15   16   17   18
      VER  NID  SEQ  |----TIME (uint32)----|  |-VWC--|  |-STMP-|  |-ATMP-|  HUM  |--PAR--|  |-VBAT-|  ERR
```

| Offset | Field | Type | Bytes | Scale | Range | Description |
|--------|-------|------|-------|-------|-------|-------------|
| 0x00 | VER | uint8 | 1 | — | 0x01 | Protocol version — must be 0x01 |
| 0x01 | NODE_ID | uint8 | 1 | — | 0–255 | Unique node identifier (set in NVM config) |
| 0x02 | SEQ | uint8 | 1 | — | 0–255 | Rolling sequence counter, wraps to 0 |
| 0x03 | TIME | uint32 | 4 | — | Unix ts | Seconds since epoch (UTC), from RTC |
| 0x07 | SOIL_VWC | uint16 | 2 | /100 | 0–10000 | Soil volumetric water content (% × 100) |
| 0x09 | SOIL_TEMP | int16 | 2 | /10 | -400..850 | Soil temperature (°C × 10), signed |
| 0x0B | AIR_TEMP | int16 | 2 | /10 | -400..850 | Air temperature from SHT31 (°C × 10), signed |
| 0x0D | AIR_HUM | uint8 | 1 | — | 0–100 | Relative humidity % from SHT31 |
| 0x0E | PAR | uint16 | 2 | — | 0–2000 | PAR in µmol/m²/s from SEN0640 |
| 0x10 | VBAT | uint16 | 2 | /100 | 0–5000 | Battery voltage in mV/100 (e.g. 4200 = 4.20 V) |
| 0x12 | ERR | uint8 | 1 | bitmask | — | Sensor error flags (see below) |

**Total: 19 bytes**

### ERR Bitmask

| Bit | Sensor | Meaning when set |
|-----|--------|-----------------|
| 0 | Teros-54 | Soil read failed — SOIL_VWC and SOIL_TEMP are 0x0000 |
| 1 | SHT31 | Air read failed — AIR_TEMP and AIR_HUM are 0x0000/0x00 |
| 2 | SEN0640 | PAR read failed — PAR is 0xFFFF |
| 3 | VBAT ADC | Battery read failed — VBAT is 0xFFFF |
| 4–7 | Reserved | Must be 0 |

---

## 7. Software Module Design

### Module: `sensor_manager`
- Responsibility: power up sensors, trigger all reads, collect results into `sensor_reading_t`, populate ERR mask
- Inputs: `SENSOR_READ_EVENT` from `task_sensor`
- Outputs: `sensor_reading_t` posted to `g_reading_queue`
- Error handling: if a sensor fails, sets the corresponding ERR bit and continues; never blocks indefinitely

### Module: `teros_driver`
- Responsibility: issue SDI-12 commands to Teros-54, parse ASCII response, return VWC and soil temp
- Inputs: none (pulls directly from UART1 via bsp)
- Outputs: fills `teros_data_t` with `vwc_pct_x100` and `soil_temp_c_x10`
- Error handling: returns `TEROS_ERR_TIMEOUT` after 500 ms, `TEROS_ERR_CRC` on checksum mismatch

### Module: `sht31_driver`
- Responsibility: trigger SHT31 measurement, read 6-byte response, verify CRC, return air temp and humidity
- Inputs: none (I2C1 via bsp)
- Outputs: fills `sht31_data_t` with `temp_c_x10` and `hum_pct`
- Error handling: returns `SHT31_ERR_NACK` if device missing, `SHT31_ERR_CRC` on bad CRC

### Module: `frame_encoder`
- Responsibility: pack `sensor_reading_t` into 19-byte binary frame
- Inputs: `sensor_reading_t`, `node_config_t`
- Outputs: `uint8_t frame[19]`
- Error handling: no failure modes — pure data transformation with no I/O

### Module: `lora_driver`
- Responsibility: configure SX1276, transmit frame, wait for TX-done IRQ
- Inputs: `uint8_t *frame`, `size_t len`
- Outputs: `LORA_OK` or `LORA_ERR_TIMEOUT`
- Error handling: returns error after 400 ms if TX-done IRQ not received; does not retry

---

## 8. Task Design (FreeRTOS)

| Task | Priority | Stack | Period / Trigger | Description |
|------|----------|-------|-----------------|-------------|
| `task_watchdog` | 4 (highest) | 256 B | Every 1 s | Feeds IWDG; monitors queue depths for deadlock detection |
| `task_comms` | 3 | 1 KB | Event (queue) | Receives encoded frame from queue, calls `lora_driver` |
| `task_sensor` | 2 | 512 B | Every 15 min (RTC alarm) | Calls `sensor_manager`, encodes frame, posts to comms queue |
| `task_idle` | 0 (idle hook) | — | Continuous | Enters Stop mode when all tasks blocked |

---

## 9. Testing

### Unit Tests (host, no hardware)
- Framework: Unity
- Location: `tests/`
- Covers: `frame_encoder` (all fields, all ERR combinations), `teros_driver` parser,
  `sht31_driver` CRC check, `battery_monitor` conversion
- Run: `pio test -e native`
- Target: zero failures, zero warnings

### Integration Tests (hardware required)
- Procedure: see @docs/BRING-UP.md
- Scope: full read cycle → frame → LoRa TX → gateway receives → MQTT published

### Acceptance Criteria
- [x] All unit tests pass on host
- [x] Frame byte sequence matches test vectors in `tests/test_vectors.json`
- [ ] End-to-end: reading visible in InfluxDB within 30 s of field node transmit
- [ ] Node runs for 48 h without watchdog reset or hardfault
- [ ] Stop mode current measured < 15 µA on bench

---

## 10. Resolved Design Decisions

| Decision | Choice | Reason |
|----------|--------|--------|
| Payload encoding | Raw binary, little-endian | Minimises LoRa airtime; gateway and MCU are both LE |
| Error reporting | ERR bitmask in frame | One byte covers all 4 sensor groups; backend can flag invalid fields |
| RTOS vs bare-metal | FreeRTOS | Simplifies sleep/wake sequencing across multiple peripherals |
| Dynamic allocation | Disabled | Prevents heap fragmentation; all buffers statically declared |
| LoRa SF/BW | SF10, 125 kHz | Range ~2 km in open field; 19-byte airtime ~370 ms < 400 ms budget |
| CRC | None at application layer | LoRa PHY CRC (2 bytes) is sufficient for this link |
| SDI-12 | Bit-banged on TIM2 + UART1 | STM32 UART can emulate SDI-12 1200 baud half-duplex with minor timing adjustments |
