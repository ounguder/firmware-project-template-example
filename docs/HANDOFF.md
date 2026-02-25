# Handoff — AgroNode-FW

## Status
- Date: 2025-03-14
- Branch: main
- Hardware revision: HW_REV_11 (AgroNode-HW Rev 1.1)
- Last verified on hardware: 2025-03-13 (company desktop, AGRO_DEV_002)

---

## What Works

- [x] Firmware compiles cleanly — zero warnings with `-Wall -Wextra`
- [x] All unit tests pass on host (`pio test -e native` — 31 tests, 0 failures)
- [x] Board boots and initialises all peripherals
- [x] Teros-54 reads correctly at room temperature (BUG-003 present below 5 °C)
- [x] SHT31 reads air temp and humidity correctly
- [x] SEN0640 PAR reads correctly (software clamp for HW-003 saturation issue)
- [x] Battery voltage measured correctly
- [x] Frame encoding matches all test vectors in `tests/test_vectors.json`
- [x] LoRa TX completes within 400 ms budget
- [x] Frame received by gateway and published to MQTT broker
- [ ] Data visible in InfluxDB / Grafana (iot-backend not running on this machine)
- [ ] 48 h soak test (not yet run)
- [ ] Stop mode current measurement (bench measurement pending)

---

## In Progress

| Item | Status | Notes |
|------|--------|-------|
| Stop mode + RTC wake-up | 80% | Wake-up from RTC alarm works; VCC_SENSOR power-down sequence in progress |
| NTP time sync via gateway | Not started | Gateway sends NTP response on request — node side not implemented |
| 48 h soak test | Not started | Waiting for Stop mode to be complete before running |

---

## Known Issues

| ID | Severity | Description | Workaround |
|----|----------|-------------|------------|
| BUG-003 | Medium | Teros-54 CRC fails below 5 °C | Retries ×3, sets ERR bit 0 if all fail |
| BUG-004 | Low | RTC loses sync after battery swap | TIME = 0 until NTP sync; backend handles NULL |
| HW-003 | Low | SEN0640 saturates at 3.35 V in direct sunlight | ADC clamped to 4095 in `par_sensor.c:84` |

---

## Next Steps (priority order)

1. **Complete Stop mode** — finish VCC_SENSOR power-down in `power_manager.c`, measure wake latency
2. **Measure Stop mode current** — target < 15 µA; use bench ammeter on J3 with LiPo
3. **Implement NTP sync** — gateway sends `agro/[id]/ntp` response after first uplink; node parses and sets RTC
4. **Run 48 h soak test** — leave node running with sensors connected, monitor for WDG resets or ERR spikes
5. **Investigate BUG-003 at low temperature** — capture Teros-54 SDI-12 waveform at 0 °C in climate chamber

---

## Key Files Changed This Session

- `src/power_manager.c` — added VCC_LORA shutdown sequence before Stop mode entry
- `src/teros_driver.c` — added 3-retry logic for BUG-003 CRC failures
- `tests/test_frame_encoder.c` — added 4 new test vectors covering all ERR bitmask combinations
- `docs/DEBUGGING.md` — added BUG-003 and HW-003 sections

---

## Context for the Next Agent

The Stop mode implementation is mostly done but there is one unresolved issue:
when VCC_SENSOR is powered down, the Teros-54 SDI-12 line (PB6) is left floating.
On Rev 1.0 boards this caused false UART interrupts during sleep. The fix is to
enable a pull-down on PB6 before entering Stop mode and disable it after wake-up.
This is not yet implemented — see `src/power_manager.c:power_enter_stop()` around line 87.

The NTP sync feature is not started. The gateway already sends the NTP payload
(see `gateway-fw/src/ntp_responder.c`) — the node just needs to listen for
`agro/[node_id]/ntp` after its first uplink and call `rtc_set_unix()`.
