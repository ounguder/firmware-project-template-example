# Lessons Learned: VWC Double-Scaling Bug (BUG-005)

- **Project:** AgroNode-FW
- **Date:** 2025-03-11
- **Discovered in:** Session 4, frame encoder test results report
- **Severity:** High — all transmitted SOIL_VWC values were 100× too large
- **Fixed in:** v0.1.3

---

## What Happened

The Teros-54 sensor returns soil moisture as a volumetric water content (VWC)
in m³/m³ (e.g. `+0.3274` for 32.74%).

During Session 2, when the SDI-12 parser was written, Claude converted the raw
string to an integer by multiplying by 100 to store as a "percent × 100" value
(e.g. 0.3274 → 3274). This was stored in `sensor_reading_t.soil_vwc_raw`.

During Session 3, when the frame encoder was written in a separate context,
the field was treated as a raw percentage (0–100), and multiplied by 100 again
to store as "percent × 100" in the frame (e.g. 3274 × 100 = 327,400 → truncated to uint16).

The two sessions did not share the understanding of what unit `soil_vwc_raw` carried.

---

## Root Cause

**Missing unit annotation on the struct field.**

`sensor_reading_t` was defined as:
```c
typedef struct {
    uint16_t soil_vwc_raw;   /* no unit comment */
    int16_t  soil_temp_c_x10;
    ...
} sensor_reading_t;
```

The `_x10` suffix on `soil_temp_c_x10` clearly signals "value × 10".
`soil_vwc_raw` had no such annotation — the next agent assumed "raw" meant "unscaled percent".

---

## Fix Applied

Renamed the field to make the unit unambiguous:
```c
typedef struct {
    uint16_t soil_vwc_pct_x100;  /* VWC in percent × 100: 3274 = 32.74% */
    int16_t  soil_temp_c_x10;    /* °C × 10: 110 = 11.0 °C */
    ...
} sensor_reading_t;
```

Frame encoder updated to use the field directly without further scaling:
```c
f->soil_vwc_x100 = r->soil_vwc_pct_x100;  /* already ×100 from parser */
```

---

## Lessons Learned

1. **Always annotate units in struct field names and comments.**
   `_x10`, `_pct_x100`, `_mv`, `_ms` suffixes prevent scaling confusion across sessions.

2. **The frame encoder test should have caught this earlier.**
   The test used a hardcoded expected value without deriving it from first principles.
   A better test would assert: `encode(vwc=32.74%) → raw bytes == 0xCA0C`
   by computing `round(32.74 * 100) = 3274 = 0x0CCA` in the test itself.

3. **When two Claude sessions write code that shares a data structure,
   the shared struct must have complete inline documentation.**
   The HANDOFF.md should explicitly state the units of every field in `sensor_reading_t`
   so the next session has no ambiguity.

---

## Rule Added to coding-style.md

> All struct fields carrying physical quantities must include a unit suffix
> in the field name and a comment stating the unit and scale factor.
> Example: `int16_t temp_c_x10; /* °C × 10 — divide by 10.0f to get °C */`
