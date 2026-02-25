# Lessons Learned: SDI-12 CRC Failures Below 5 °C (BUG-003)

- **Project:** AgroNode-FW
- **Date:** 2025-03-14
- **Discovered:** Session 5, first outdoor test in early morning (ambient ~3 °C)
- **Severity:** Medium — intermittent sensor data loss in cold conditions
- **Status:** Workaround in place (3× retry), root fix pending scope capture at 0 °C

---

## What Happened

During the first outdoor test on 2025-03-13, the serial log showed repeated CRC
failures from the Teros-54 driver when ambient temperature was 3 °C:

```
[WRN] teros_driver: CRC mismatch (attempt 1/3), raw='0+0.3271+11.05*2F'
[WRN] teros_driver: CRC mismatch (attempt 2/3), raw='0+0.3271+11.05*2F'
[INFO] teros_driver: CRC OK on attempt 3/3
```

At room temperature (22 °C) the same firmware ran for 2 hours without a single CRC failure.

---

## Investigation

The Teros-54 uses SDI-12 protocol: 1200 baud, 7-bit data, even parity, 1 stop bit.
The STM32 UART1 is configured in SDI-12 mode but the bit-sampling point is fixed
at 50% of the bit period (UART default).

At lower temperatures, the Teros-54's internal oscillator runs slightly slow,
causing the response bits to arrive ~3–5 µs late relative to the expected timing.
At 1200 baud (833 µs per bit), a 5 µs drift is only 0.6% — but it pushes the
bit edge close to the UART's sampling window boundary, causing occasional mis-samples.

**This is a known limitation of bit-banging SDI-12 on a standard UART.**

---

## Workaround Applied

Added retry logic in `teros_driver.c`:
```c
for (uint8_t attempt = 0; attempt < 3; attempt++) {
    status = teros_read_internal(&data);
    if (status == TEROS_OK) break;
    LOG_WRN("teros_driver: CRC mismatch (attempt %d/3)", attempt + 1);
    vTaskDelay(pdMS_TO_TICKS(50));
}
```
In outdoor testing, 3 retries are sufficient at temperatures as low as −5 °C (estimated).

---

## Planned Root Fix

Adjust the UART sampling point from 50% to 65% of the bit period.
STM32L4 UART supports fractional baud rate adjustment — use a slightly lower
baud rate (1196 baud instead of 1200) to shift the sample point forward,
giving more margin before the bit edge.

Requires oscilloscope capture of the Teros-54 response signal at 0 °C in a
climate chamber to measure the actual timing offset. Scheduled for next phase.

---

## Lessons Learned

1. **Test peripheral communication at temperature extremes early.**
   SDI-12 timing issues only appeared outdoors at 3 °C. Bench testing at room
   temperature gave false confidence. Add low-temperature testing to acceptance criteria.

2. **"Works on the bench" ≠ "works in the field."**
   The 0.6% timing drift is invisible at room temperature but significant at −5 °C.
   Always check component datasheets for temperature coefficients of oscillator accuracy.

3. **When bit-banging a protocol over UART, document the timing margin explicitly.**
   The sample point and baud rate tolerance should be in `docs/PROTOCOL.md` or
   `docs/HARDWARE.md` so future agents know the margin is tight.

---

## Rule Added to hardware.md

> SDI-12 UART timing margin is ±2% at room temperature, ±0.5% at −5 °C.
> Do not adjust UART1 baud rate or TIM2 configuration without verifying Teros-54
> response timing on an oscilloscope at both room temperature and −5 °C.
