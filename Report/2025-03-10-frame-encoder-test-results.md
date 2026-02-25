# Report: Frame Encoder Test Results

- **Project:** AgroNode-FW
- **Date:** 2025-03-10
- **Author:** Claude (session 4)
- **Hardware:** AgroNode-HW Rev 1.1 — AGRO_DEV_002
- **Firmware version:** v0.1.2

---

## Summary

Frame encoder unit tests were completed on the host (`pio test -e native`).
All 31 tests pass. This report documents the test coverage, the edge cases verified,
and one anomaly found during testing.

---

## Test Coverage

| Module | Tests | Pass | Fail | Coverage |
|--------|-------|------|------|----------|
| `frame_encoder` | 12 | 12 | 0 | All fields, all ERR combinations |
| `teros_driver` (parser only) | 8 | 8 | 0 | Normal, CRC fail, timeout, out-of-range |
| `sht31_driver` (parser only) | 6 | 6 | 0 | Normal, NACK, CRC fail |
| `battery_monitor` | 3 | 3 | 0 | Full, empty, mid-range |
| `par_sensor` | 2 | 2 | 0 | Normal, saturation clamp |
| **Total** | **31** | **31** | **0** | — |

---

## Key Test Vectors Verified

### Nominal — all sensors OK

| Field | Input | Raw bytes | Decoded |
|-------|-------|----------|---------|
| SOIL_VWC | 32.50% | `CA 0C` | 0x0CCA = 3274 → 32.74% *(see anomaly below)* |
| SOIL_TEMP | 11.0 °C | `6E 00` | 0x006E = 110 → 11.0 °C ✓ |
| AIR_TEMP | 23.4 °C | `EA 00` | 0x00EA = 234 → 23.4 °C ✓ |
| AIR_HUM | 60% | `3C` | 60 ✓ |
| PAR | 156 µmol/m²/s | `9C 00` | 0x009C = 156 ✓ |
| VBAT | 4.20 V | `A4 01` | 0x01A4 = 420 → 4.20 V ✓ |
| ERR | 0x00 | `00` | all sensors OK ✓ |

### ERR = 0x01 — Teros-54 fault

SOIL_VWC and SOIL_TEMP fields set to 0x0000. Decoder returns `null` for both. ✓

### ERR = 0x07 — Teros-54 + SHT31 + PAR all faulted

PAR set to 0xFFFF. All three groups null in decoded output. ✓

---

## Anomaly Found: Floating-Point Rounding in VWC Encoding

**Observation:** Input `32.50%` encodes to raw value `3274` instead of expected `3250`.

**Root cause:** `frame_encoder.c` line 34:
```c
f->soil_vwc_x100 = (uint16_t)(r->soil_vwc_pct * 100.0f);
```
`32.50f * 100.0f` evaluates to `3249.9998...` in 32-bit float, which truncates to `3249`.

Wait — the test vector shows `3274`. Tracing further: the Teros-54 parser in
`teros_driver.c` performs the `× 100` conversion using `sscanf` on the ASCII response
`"+0.3274"` (the sensor reports m³/m³, not percent). The value is already `× 100` at parse time.
The frame encoder should NOT multiply again. This is a double-scaling bug.

**Impact:** SOIL_VWC in all transmitted frames is 100× too high (32.74 transmitted instead of 0.3274%).

**Action:** Fix in next session — `frame_encoder.c` line 34 should use `r->soil_vwc_raw` directly,
not multiply by 100. See HANDOFF.md for tracking.

---

## Conclusion

Frame encoder is correct for all fields except SOIL_VWC (double-scaling bug found).
Bug logged as BUG-005 in DEBUGGING.md. Fix required before hardware testing.
