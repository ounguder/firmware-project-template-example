# Communication Protocol — AgroNode-FW v0.1

## Overview

| Frame Type | Direction | Channel | Size | Description |
|-----------|-----------|---------|------|-------------|
| Sensor Reading | Node → Gateway | LoRa 868 MHz | 19 bytes | All sensor data, one frame per cycle |

All frames are **little-endian**.
All multi-byte integers are unsigned unless the field description says `signed`.
Frame version is 0x01 — discard any frame with a different version.

---

## Sensor Reading Frame — 19 bytes

### Byte Layout

```
Offset:  00   01   02   03   04   05   06   07   08   09   0A   0B   0C   0D   0E   0F   10   11   12
Field:  VER  NID  SEQ  |------TIME (uint32 LE)------|  |VWC u16|  |STMP i16|  |ATMP i16|  HUM  |PAR u16|  |VBAT u16|  ERR
```

### Field Definitions

| Offset | Field | Type | Bytes | Scale | Valid Range | Description |
|--------|-------|------|-------|-------|------------|-------------|
| 0x00 | VER | uint8 | 1 | — | 0x01 | Protocol version. Discard frame if ≠ 0x01 |
| 0x01 | NODE_ID | uint8 | 1 | — | 1–254 | Node identifier, set in NVM config. 0 and 255 reserved |
| 0x02 | SEQ | uint8 | 1 | — | 0–255 | Rolling counter, wraps 255 → 0 |
| 0x03 | TIME | uint32 | 4 | — | Unix ts | Seconds since 1970-01-01 UTC. 0 = RTC not set |
| 0x07 | SOIL_VWC | uint16 | 2 | /100 | 0–10000 | Soil VWC in % × 100. 3250 = 32.50% |
| 0x09 | SOIL_TEMP | int16 | 2 | /10 | -400–850 | Soil temperature in °C × 10. -50 = −5.0 °C |
| 0x0B | AIR_TEMP | int16 | 2 | /10 | -400–850 | Air temperature in °C × 10. 234 = 23.4 °C |
| 0x0D | AIR_HUM | uint8 | 1 | — | 0–100 | Relative humidity % |
| 0x0E | PAR | uint16 | 2 | — | 0–2000 | PAR in µmol/m²/s. 0xFFFF = sensor fault |
| 0x10 | VBAT | uint16 | 2 | /100 | 0–5000 | Battery mV/100. 420 = 4.20 V. 0xFFFF = ADC fault |
| 0x12 | ERR | uint8 | 1 | bitmask | — | Sensor error flags (see below) |

### ERR Bitmask

| Bit | Sensor Group | Fields Affected | Meaning when set |
|-----|-------------|----------------|-----------------|
| 0 | Teros-54 | SOIL_VWC, SOIL_TEMP | Sensor read failed — fields set to 0x0000 |
| 1 | SHT31 | AIR_TEMP, AIR_HUM | Sensor read failed — fields set to 0x0000 / 0x00 |
| 2 | SEN0640 | PAR | Sensor read failed — PAR set to 0xFFFF |
| 3 | VBAT ADC | VBAT | ADC read failed — VBAT set to 0xFFFF |
| 4–7 | — | — | Reserved, always 0 |

**Backend rule:** before plotting any field, check the corresponding ERR bit.
A set bit means the field value is a sentinel (0x0000 or 0xFFFF) and must be treated as NULL.

### Validation Rules
- Length must be exactly 19 bytes — discard frames of any other length
- VER must be 0x01 — log and discard if different
- NODE_ID must be 1–254 — log and discard if 0 or 255
- SOIL_VWC: warn if > 10000 (> 100.00%) — possible sensor calibration issue
- SOIL_TEMP / AIR_TEMP: warn if outside −40.0 to 85.0 °C after scaling
- AIR_HUM: warn if > 100

---

## Encoding Example (C — firmware side)

```c
/* include/frame_encoder.h */
typedef struct __attribute__((packed)) {
    uint8_t  ver;
    uint8_t  node_id;
    uint8_t  seq;
    uint32_t time_s;
    uint16_t soil_vwc_x100;
    int16_t  soil_temp_x10;
    int16_t  air_temp_x10;
    uint8_t  air_hum_pct;
    uint16_t par_umol;
    uint16_t vbat_mv_div100;
    uint8_t  err;
} agro_frame_t;

/* src/frame_encoder.c */
void frame_encode(agro_frame_t *f, const sensor_reading_t *r, const node_config_t *cfg) {
    f->ver              = 0x01;
    f->node_id          = cfg->node_id;
    f->seq              = s_seq_counter++;
    f->time_s           = rtc_get_unix();
    f->soil_vwc_x100    = (uint16_t)(r->soil_vwc_pct * 100.0f);
    f->soil_temp_x10    = (int16_t)(r->soil_temp_c   * 10.0f);
    f->air_temp_x10     = (int16_t)(r->air_temp_c    * 10.0f);
    f->air_hum_pct      = (uint8_t) r->air_hum_pct;
    f->par_umol         = (r->err & ERR_PAR)  ? 0xFFFF : r->par_umol;
    f->vbat_mv_div100   = (r->err & ERR_VBAT) ? 0xFFFF : (uint16_t)(r->vbat_mv / 100);
    f->err              = r->err;
}
```

---

## Decoding Example (Python — backend side)

```python
import struct
from dataclasses import dataclass

FRAME_FMT = '<BBBIHhHBHHB'   # little-endian, 19 bytes
FRAME_LEN = struct.calcsize(FRAME_FMT)  # must be 19

ERR_TEROS = 0x01
ERR_SHT31 = 0x02
ERR_PAR   = 0x04
ERR_VBAT  = 0x08

def decode_frame(data: bytes) -> dict:
    if len(data) != FRAME_LEN:
        raise ValueError(f"Expected {FRAME_LEN} bytes, got {len(data)}")

    ver, node_id, seq, time_s, vwc_raw, stmp_raw, atmp_raw, \
        hum, par, vbat_raw, err = struct.unpack(FRAME_FMT, data)

    if ver != 0x01:
        raise ValueError(f"Unknown frame version: {ver}")

    return {
        "node_id":   node_id,
        "seq":       seq,
        "time_s":    time_s,
        "soil_vwc":  None if (err & ERR_TEROS) else round(vwc_raw  / 100.0, 2),
        "soil_temp": None if (err & ERR_TEROS) else round(stmp_raw / 10.0,  1),
        "air_temp":  None if (err & ERR_SHT31) else round(atmp_raw / 10.0,  1),
        "air_hum":   None if (err & ERR_SHT31) else hum,
        "par":       None if (err & ERR_PAR)   else par,
        "vbat_v":    None if (err & ERR_VBAT)  else round(vbat_raw / 100.0, 2),
        "err":       err,
    }
```

---

## Test Vectors

```json
[
  {
    "description": "nominal reading, all sensors OK",
    "hex": "01 01 00 A4 CE 90 67 CA 0C 6E 00 EA 00 3C 64 00 A4 10 00",
    "expected": {
      "node_id": 1, "seq": 0, "time_s": 1737786020,
      "soil_vwc": 32.50, "soil_temp": 11.0,
      "air_temp": 23.4, "air_hum": 60,
      "par": 100, "vbat_v": 4.20, "err": 0
    }
  },
  {
    "description": "Teros-54 fault — soil fields invalid",
    "hex": "01 02 01 A4 CE 90 67 00 00 00 00 F2 00 3B 50 00 A2 10 01",
    "expected": {
      "node_id": 2, "seq": 1,
      "soil_vwc": null, "soil_temp": null,
      "air_temp": 24.2, "air_hum": 59,
      "par": 80, "vbat_v": 4.18, "err": 1
    }
  }
]
```

---

## LoRa Link Parameters

| Parameter | Value | Notes |
|-----------|-------|-------|
| Frequency | 868.1 MHz | EU868 band, channel 0 |
| Spreading factor | SF10 | Range vs. airtime trade-off for 2 km field deployment |
| Bandwidth | 125 kHz | Standard EU868 |
| Coding rate | 4/5 | — |
| TX power | +14 dBm | Below EU868 EIRP limit |
| Preamble | 8 symbols | SX1276 default |
| CRC | Enabled | LoRa PHY CRC, 2 bytes appended by SX1276 |
| Airtime (19B) | ~370 ms | Within 400 ms TX budget |

---

## Data Budget

| Mode | Interval | Frame size | Nodes | Daily | Monthly |
|------|----------|-----------|-------|-------|---------|
| Field | 15 min | 19 bytes | 5 | 912 B | ~28 KB |
| Test | 1 min | 19 bytes | 5 | 13.7 KB | ~411 KB |
