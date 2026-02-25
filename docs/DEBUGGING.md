# Debugging Reference — AgroNode-FW

## Hardware Errata

| Component | ID | Description | Workaround | Status |
|----------|----|-------------|------------|--------|
| STM32L476 | Errata 2.2.4 | I2C SCL stretched during STOP condition — next START may fail | Add 1 µs delay after I2C STOP before next transaction | Applied in `bsp/i2c.c:bsp_i2c_stop()` |
| SX1276 | — | FIFO corrupts if CS deasserted before final SCK falling edge | Hold CS low for 100 ns after last MOSI byte | Applied in `bsp/spi.c:bsp_spi_end_transaction()` via `__NOP()` |
| AgroNode-HW | HW-001 | Rev 1.0: I2C pull-ups missing on PB8/PB9 | Bodge 4.7 kΩ resistors on Rev 1.0 boards | Fixed in Rev 1.1 |
| AgroNode-HW | HW-002 | LORA_DIO0 (PB0) floats when SX1276 powered off | Enable GPIO_PULLDOWN on PB0 in firmware | Applied in `bsp/gpio.c:bsp_gpio_init()` |
| AgroNode-HW | HW-003 | SEN0640 output exceeds 3.3 V (up to 3.35 V) in direct sunlight | Software: clamp ADC reading to 4095 before conversion | Open — fix in Rev 1.2 with voltage divider |

---

## Known Issues

| ID | Status | Description | Affected | Fix / Workaround |
|----|--------|-------------|---------|-----------------|
| BUG-001 | Fixed | SX1276 TX timeout if LoRa init called before VCC_LORA stable | v0.1.0 | Fixed v0.1.1: added 10 ms delay after VCC_LORA enable |
| BUG-002 | Fixed | SEQ counter not persisted across power cycles — always restarted at 0 | v0.1.0 | Fixed v0.1.2: SEQ now stored in NVM config page |
| BUG-003 | Open | Teros-54 SDI-12 CRC occasionally fails below 5 °C | v0.1.x | Workaround: retry up to 3 times; if all fail, set ERR bit 0 |
| BUG-004 | Open | RTC loses sync after battery swap (no supercap backup) | v0.1.x | TIME field = 0 until next NTP sync from gateway; backend handles this |

---

## Debugging Procedures

---

### I2C Bus Stuck (SDA or SCL held low)

**Symptom:** `[ERR] sht31_driver: NACK on addr 0x44` at every boot after a previous failed transaction.

**Cause:** An MCU reset during an I2C read left the bus in a locked state —
the SHT31 is mid-transaction and holding SDA low waiting for more clocks.

**Fix procedure:**
1. Power-cycle the board (this resets the SHT31 and releases SDA)
2. If power-cycle not possible: call `bsp_i2c_recover()` which toggles SCL 9 times
3. In firmware: `bsp_i2c_recover()` is called automatically at boot if bus not ready

**Root cause check:** If this happens repeatedly without a reset, check for a solder bridge on PB8 or PB9 with an oscilloscope.

---

### Watchdog Reset Loop

**Symptom:** Board resets every 8 seconds. Serial output shows `[BOOT]` repeating. No crash log.

**Cause:** A FreeRTOS task is blocking for > 8 s without returning to `task_watchdog`.

**Debug procedure:**
1. Change to a debug build (`pio run -e debug`) — WDG timeout extends to 30 s
2. Add `LOG_INF` timestamps before and after each long operation
3. Most likely culprits in order:
   - `teros_driver`: SDI-12 read can block 800 ms normally, up to 3 s on retry
   - `lora_driver`: TX-done IRQ not firing (see LoRa TX Timeout below)
   - `task_sensor`: Teros-54 in `TEROS_STATE_ERROR` spinning on retry loop
4. Once identified, ensure `iwdg_feed()` is called inside any operation that exceeds 4 s

**Confirmed cause of BUG-001:** `lora_driver` was waiting 8+ s for TX-done IRQ
because VCC_LORA was not stable when SX1276 was initialised. Fixed in v0.1.1.

---

### LoRa TX Timeout

**Symptom:** `[ERR] lora_driver: TX done IRQ not received after 400 ms`

**Debug steps:**
1. Probe PB0 (LORA_DIO0) with oscilloscope during a TX attempt
   - Should pulse high ~370 ms after TX start
   - If it never goes high: SX1276 did not start TX (check SPI init)
   - If it pulses high but ISR not firing: check EXTI0 config in `bsp_gpio_init()`
2. Check SX1276 register 0x01 (OpMode) via SPI debug read — should be 0x83 during TX
3. Check VCC_LORA is stable at 3.3 V during TX (scope TP3) — voltage drop > 200 mV indicates inadequate bulk capacitance

---

### Teros-54 CRC Failure (BUG-003)

**Symptom:** `[WRN] teros_driver: CRC mismatch, retry 1/3` appearing in serial log,
especially when ambient temperature is below 5 °C.

**Cause:** At low temperatures, the Teros-54's SDI-12 response timing drifts slightly.
The 1200-baud half-duplex UART sampling is marginal at the bit edges.

**Current workaround:** Driver retries up to 3 times with a 50 ms delay between retries.
If all 3 fail, returns `TEROS_ERR_CRC` and sensor_manager sets ERR bit 0.

**Planned fix:** Adjust TIM2 bit-sample point from 50% to 60% of bit period to improve
margin at low temperatures. Requires scope capture of Teros-54 output at 0 °C to confirm.

---

### Frame Decode Mismatch

**Symptom:** Backend decoder produces wrong values or rejects the frame.

**Debug steps:**
1. Capture raw hex from MQTT: `mosquitto_sub -t "agro/+/reading" | xxd`
2. Count bytes — must be exactly 19
3. Check byte 0 (VER) = 0x01
4. Decode manually against field table in `docs/PROTOCOL.md`:
   - Bytes 7–8: SOIL_VWC as uint16 LE, divide by 100 for %
   - Bytes 9–10: SOIL_TEMP as int16 LE, divide by 10 for °C
   - Byte 18: ERR bitmask — check which bits are set
5. Common mistake: treating SOIL_TEMP (int16, signed) as uint16 → negative temperatures read as 65000+

---

## Log Level Reference

| Macro | Level | Compiled in production? | When to use |
|-------|-------|------------------------|------------|
| `LOG_ERR(fmt, ...)` | ERROR | Yes | Hardware fault, failed operation, assertion violation |
| `LOG_WRN(fmt, ...)` | WARNING | Yes | Sensor retry, out-of-range value, degraded operation |
| `LOG_INF(fmt, ...)` | INFO | Yes (minimal use) | Boot milestones, frame TX confirmation |
| `LOG_DBG(fmt, ...)` | DEBUG | No (stripped by NDEBUG) | Verbose trace for development only |
