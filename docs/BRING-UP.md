# Bring-Up Guide — AgroNode-FW

## Prerequisites

- [ ] AgroNode-HW Rev 1.1 board assembled and visually inspected (no solder bridges)
- [ ] ST-Link V2 connected via 4-pin SWD header (SWDIO, SWDCLK, GND, 3V3)
- [ ] LiPo connected and charged (measure 3.7–4.2 V across J3 before powering up)
- [ ] PlatformIO installed: `pip install platformio` or via VS Code extension
- [ ] Repository cloned: `git clone https://github.com/yourorg/agronode-fw.git`
- [ ] `CLAUDE.local.md` created with your COM ports (see template)
- [ ] LoRa gateway powered and reachable (see gateway-fw repo)

---

## Step 1 — Power-On Check (no firmware yet)

1. Connect the ST-Link — it provides 3.3 V via the SWD header
2. Measure VCC_3V3 at TP1: should read **3.28–3.32 V**
3. Measure VCC_SENSOR at TP2: should read **0 V** (PC8 is low at reset — rail is off)
4. If VCC_3V3 is wrong: check U1 (MCP1700) orientation and C4 (10 µF bulk cap)
5. If MCU gets hot immediately: check for short between PA or PB pins and GND

---

## Step 2 — First Flash

```bash
# From the project root
pio run --target upload

# Expected output (last few lines):
# ** Programming Started **
# ** Programming Finished **
# ** Verify Started **
# ** Verified OK **
# Info : Listening on port 3333 for gdb connections
```

**If flash fails with "Error: open failed" or "device not found":**
- Check `CLAUDE.local.md` — confirm the ST-Link port matches your machine
- Try explicitly: `pio run --target upload --upload-port COM6`
- Unplug and replug the ST-Link (USB hub enumeration issue on some machines)
- Verify SWD wiring: SWDIO → PA13, SWDCLK → PA14, GND → GND, 3V3 → 3V3

---

## Step 3 — Serial Monitor

```bash
pio device monitor --baud 115200
```

**Expected boot sequence:**
```
[BOOT] AgroNode-FW v0.1.0 (HW_REV_11)
[BOOT] Clock:    4 MHz MSI (sleep mode)
[BOOT] Watchdog: IWDG enabled, timeout 8 s
[BOOT] RTC:      LSE started, time not set (no NTP sync yet)
[BOOT] Power:    VCC_LORA ON
[BOOT] Power:    VCC_SENSOR ON (waiting 80 ms)
[INFO] lora_driver: SX1276 detected, version=0x12
[INFO] sht31_driver: SHT31 ACK on I2C addr 0x44
[INFO] teros_driver: SDI-12 address scan... found device at '0'
[INFO] sensor_manager: all sensors initialised
[INFO] AgroNode ready. First reading in 15 min (or send 'r' to trigger now).
```

**If you see `[ERR] lora_driver: SX1276 not detected (version=0x00)`:**
- Check VCC_LORA is on (measure PC10 = 3.3 V, VCC_LORA rail = 3.3 V)
- Check SPI1 wiring: PA5 SCK, PA6 MISO, PA7 MOSI, PA4 CS
- Probe PA4 CS with oscilloscope during boot — should pulse low briefly during version read

**If you see `[ERR] sht31_driver: NACK on addr 0x44`:**
- Check VCC_SENSOR is on (PC8 = 3.3 V)
- Check I2C pull-ups on PB8/PB9 (Rev 1.1 has them — Rev 1.0 does not)
- Confirm SHT31 is soldered (J4 footprint, check with continuity tester)

**If you see `[ERR] teros_driver: no SDI-12 device found`:**
- Teros-54 cable must be connected before power-on (SDI-12 address scan runs once at boot)
- Check 12 V supply to Teros-54 (it requires 9–16 V — separate supply, not from board)

---

## Step 4 — Trigger a Manual Reading

Send `r` via the serial monitor to trigger an immediate sensor read:

```
> r
[INFO] sensor_manager: starting read cycle...
[INFO] teros_driver: VWC=32.50% SOIL_TEMP=11.0°C
[INFO] sht31_driver: AIR_TEMP=23.4°C HUM=60%
[INFO] par_sensor:   PAR=156 µmol/m²/s
[INFO] battery:      VBAT=4.12 V (95%)
[INFO] frame_encoder: encoded 19 bytes [01 01 00 ...] ERR=0x00
[INFO] lora_driver: TX start (SF10, 125kHz, 868.1 MHz, +14 dBm)
[INFO] lora_driver: TX done in 374 ms
[INFO] sensor_manager: read cycle complete
```

**If any sensor shows `ERR=0x0X`:** see @docs/DEBUGGING.md for the relevant sensor section.

---

## Step 5 — Verify Gateway Reception

On the machine running the gateway:
```bash
mosquitto_sub -h 192.168.1.105 -t "agro/+/reading" -v | xxd
```

Expected within 5 seconds of the node transmitting:
```
agro/1/reading
00000000: 0101 00a4 ce90 67ca 0c6e 00ea 003c 6400  ......g..n...<d.
00000010: a410 00                                  ...
```

Decode with the test script:
```bash
python tools/decode_frame.py --hex 010100a4ce9067ca0c6e00ea003c6400a41000
# Expected output:
# node_id=1 seq=0 time=2025-01-25T10:33:44Z
# soil_vwc=32.50% soil_temp=11.0°C
# air_temp=23.4°C air_hum=60%
# par=156 µmol/m²/s vbat=4.20V err=0x00 (all OK)
```

---

## Step 6 — End-to-End Checklist

- [x] Board powers on, VCC_3V3 = 3.3 V
- [x] Firmware flashes cleanly
- [x] Boot log shows all sensors initialised
- [x] Manual read cycle completes with ERR=0x00
- [x] LoRa TX completes in < 400 ms
- [x] Frame received by gateway
- [x] Frame decoded correctly (matches manual read values)
- [ ] Data visible in InfluxDB / Grafana (requires iot-backend running)
- [ ] Node runs 48 h without watchdog reset
- [ ] Stop mode current measured < 15 µA

---

## Quick Reference Commands

```bash
# Compile only (check for errors)
pio run

# Compile and flash
pio run --target upload

# Flash only (skip compile if already built)
pio run --target upload --no-clean

# Serial monitor
pio device monitor --baud 115200

# Run all unit tests on host (no hardware needed)
pio test -e native

# Run single test file
pio test -e native -f test_frame_encoder

# Full clean + rebuild
pio run --target clean && pio run
```

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Flash fails: "no device found" | Wrong COM port, or ST-Link not detected | Check `CLAUDE.local.md`, replug ST-Link |
| Boots but hangs before "all sensors initialised" | SHT31 NACK (I2C stuck) | Power-cycle board, check PB8/PB9 pull-ups |
| `[ERR] lora_driver: TX timeout after 400 ms` | SX1276 DIO0 pin not firing | Check PB0 pull-down, probe DIO0 on scope |
| Watchdog reset loop (`[BOOT]` every 8 s) | Task blocking > 8 s | See DEBUGGING.md — Watchdog Reset Loop |
| Teros-54 not found | Device not powered or SDI-12 bus not connected | Check 12 V supply and cable continuity |
| `ERR=0x04` (PAR fault) | SEN0640 output > 3.3 V (direct sunlight saturation) | Known issue HW-003 — software clamps to 4095 |
