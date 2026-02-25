# Safety-Critical Rules — AgroNode-FW

## NEVER

- Disable or bypass the IWDG watchdog in production builds
- Call `HAL_Delay()` anywhere — it blocks the scheduler; use `vTaskDelay()` instead
- Call `malloc()` or `free()` anywhere in the firmware — all buffers are statically allocated
- Leave UART2 (debug console) enabled in production builds — it keeps the MCU from entering Stop mode
- Write to flash (NVM config page) while a FreeRTOS task is in the middle of a SPI or I2C transaction
- Cast away `volatile` on variables shared with ISRs
- Ignore the return value of any `bsp_*` or `*_driver` function
- Power on VCC_SENSOR before VCC_LORA — Teros-54 SDI-12 line floats and can corrupt LoRa SPI
- Commit `CLAUDE.local.md`, `.env`, or `secrets.h`

## ALWAYS

- Feed the IWDG at the top of `task_watchdog` — never inside sensor read loops or retry loops
- Wait 80 ms after enabling VCC_SENSOR before starting any Teros-54 command
- Validate the length of any buffer received over UART before parsing
- Handle every `case` in every `switch` — add `default: LOG_ERR("unhandled: %d", val); break;`
- Increment `HW_REV` in `include/version.h` when building for a new PCB revision
- Run `pio test -e native` before every commit to `src/`
- Clear `s_rx_buf` with `memset` before every new sensor command — stale data causes ghost readings

## Watchdog Policy

- Peripheral: IWDG (independent watchdog — cannot be disabled in software once started)
- Timeout: 8 seconds
- Feed location: `task_watchdog` only, every 1 second
- If any sensor operation may block longer than 4 s, it must call `iwdg_feed()` internally
  (currently only Teros-54 reads in error recovery path — see `src/teros_driver.c:teros_recover()`)
- Do NOT feed inside `lora_send_frame()` — if LoRa TX hangs, we want the WDG to reset

## Memory Safety

- Never index an array with an unvalidated external value — always bounds-check first
- `s_rx_buf` is 32 bytes — validate length before `memcpy` into it
- `p_config` is guaranteed non-null after `config_init()` — document this at call sites that skip NULL check
- Stack usage: `task_sensor` peak measured at 340 bytes (stack = 512 B) — do not add large local arrays

## Build Flags (enforced in `include/build_config.h`)

```c
#ifndef NDEBUG
  /* Debug build — verbose logging, UART2 enabled, WDG timeout 30 s */
  #define LOG_LEVEL        LOG_LEVEL_DEBUG
  #define DEBUG_UART_ENABLE 1
  #define WDG_TIMEOUT_MS   30000
#else
  /* Production build — minimal logging, UART2 disabled, WDG timeout 8 s */
  #define LOG_LEVEL        LOG_LEVEL_WARNING
  #define DEBUG_UART_ENABLE 0
  #define WDG_TIMEOUT_MS   8000
#endif

#if (WDG_TIMEOUT_MS > 8000) && defined(NDEBUG)
  #error "Production build must use WDG timeout <= 8000 ms"
#endif
```
