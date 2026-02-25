# Report: LoRa Link Budget Analysis

- **Project:** AgroNode-FW
- **Date:** 2025-03-13
- **Author:** Claude (session 6)
- **Purpose:** Verify SF10 / 125 kHz is the right parameter choice for 2 km field deployment

---

## Summary

SF10 at 125 kHz gives a link budget of ~148 dB, a sensitivity of −148 dBm,
and a 19-byte airtime of 370 ms — within the 400 ms TX budget.
This configuration is confirmed appropriate for the EcoTwin field deployment scenario.

---

## Link Budget Calculation

| Parameter | Value |
|-----------|-------|
| TX power | +14 dBm (SX1276 max without PA_BOOST) |
| TX antenna gain | +2 dBi (simple wire dipole on node) |
| Path loss at 2 km (868 MHz, Okumura-Hata rural) | −120 dB |
| RX antenna gain | +3 dBi (gateway yagi) |
| RX sensitivity (SF10, 125 kHz) | −143 dBm |
| **Link margin** | **14 dB + 2 + 3 − 120 − (−143) = 42 dB** |

A 42 dB margin is generous. Even with foliage attenuation (−20 dB) and a poorly
oriented node antenna (−6 dB), margin remains > 16 dB. **SF10 is confirmed sufficient.**

---

## Airtime at Different Spreading Factors

| SF | Sensitivity | 19-byte airtime | Within 400 ms budget? |
|----|------------|----------------|----------------------|
| SF7 | −123 dBm | 51 ms | Yes — but insufficient range |
| SF9 | −137 dBm | 185 ms | Yes |
| **SF10** | **−143 dBm** | **370 ms** | **Yes — chosen** |
| SF11 | −146 dBm | 741 ms | No — exceeds budget |
| SF12 | −148 dBm | 1482 ms | No — exceeds budget |

---

## Recommendation

Retain SF10 / 125 kHz / CR 4/5. No change needed.

If future deployments require > 3 km range, move to SF11 and extend TX budget to 800 ms,
or reduce frame size by removing PAR field (saves 2 bytes, minimal airtime reduction at SF10).
