# C Coding Style — AgroNode-FW

## Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Functions | `module_verb_noun()` | `teros_read_vwc()`, `lora_send_frame()` |
| Local variables | `snake_case` | `soil_temp_raw`, `retry_count` |
| Global variables | `g_` prefix | `g_system_tick_ms`, `g_node_config` |
| Static module-level vars | `s_` prefix | `s_tx_seq_counter`, `s_last_read_ts` |
| Pointers | `p_` prefix | `p_rx_buf`, `p_config` |
| Structs / typedef | `module_thing_t` | `sensor_reading_t`, `lora_frame_t` |
| Enums | `MODULE_STATE_VALUE` | `TEROS_STATE_IDLE`, `LORA_ERR_TIMEOUT` |
| Macros / constants | `UPPER_CASE` | `TEROS_CMD_LEN`, `LORA_TX_TIMEOUT_MS` |
| Files | `module_name.c` / `.h` | `teros_driver.c`, `frame_encoder.h` |
| Boolean returns | `is_` / `has_` prefix | `is_frame_valid()`, `has_sensor_fault()` |

## File Structure (every .c file, in this order)

```c
/**
 * @file   teros_driver.c
 * @brief  SDI-12 driver for Teros-54 soil sensor
 * @date   2025-03-01
 */

/* 1. System includes */
#include <stdint.h>
#include <stdbool.h>
#include <string.h>

/* 2. Third-party includes */
#include "FreeRTOS.h"
#include "task.h"

/* 3. Local includes */
#include "teros_driver.h"
#include "bsp/uart.h"
#include "log.h"

/* 4. Private macros and constants */
#define TEROS_CMD_MEASURE    "0M!"
#define TEROS_RESPONSE_LEN   20U
#define TEROS_TIMEOUT_MS     500U

/* 5. Private type definitions */
typedef enum {
    TEROS_STATE_IDLE,
    TEROS_STATE_MEASURING,
    TEROS_STATE_DONE,
    TEROS_STATE_ERROR,
} teros_state_t;

/* 6. Static function forward declarations */
static teros_status_t teros_send_command(const char *cmd);
static teros_status_t teros_parse_response(const uint8_t *buf, sensor_reading_t *out);

/* 7. Static (module-level) variables */
static teros_state_t s_state = TEROS_STATE_IDLE;
static uint8_t       s_rx_buf[TEROS_RESPONSE_LEN];

/* 8. Public function implementations */
...

/* 9. Static function implementations */
...
```

## Header Files
- Always use include guards — never `#pragma once` (not in C11 standard)
- Never put function implementation in headers (except `static inline` < 3 lines)
- Prefer forward declarations over pulling in full headers
- Every header must compile standalone — it includes what it needs

```c
#ifndef TEROS_DRIVER_H
#define TEROS_DRIVER_H

#include <stdint.h>
#include "sensor_types.h"   /* for sensor_reading_t */

typedef enum { TEROS_OK = 0, TEROS_ERR_TIMEOUT, TEROS_ERR_CRC } teros_status_t;

teros_status_t teros_init(void);
teros_status_t teros_read(sensor_reading_t *out);

#endif /* TEROS_DRIVER_H */
```

## Error Handling

- All fallible functions return a `module_status_t` enum, never `int` or `bool`
- `MODULE_OK` is always 0 — allows `if (status != TEROS_OK)` pattern
- Log at point of detection, not at call site

```c
/* Good */
teros_status_t teros_read(sensor_reading_t *out) {
    if (bsp_uart_send(TEROS_UART, cmd, len) != BSP_OK) {
        LOG_ERR("teros_read: UART send failed");
        return TEROS_ERR_IO;
    }
    ...
}

/* Bad — silent failure */
teros_status_t teros_read(sensor_reading_t *out) {
    bsp_uart_send(TEROS_UART, cmd, len);  /* return code ignored */
    ...
}
```

## Interrupt Service Routines (ISRs)

- ISRs set a flag or post to a FreeRTOS queue — nothing else
- No `LOG_*`, no `HAL_Delay`, no `malloc` inside ISRs
- Shared variables between ISR and tasks must be `volatile`
- Use `portENTER_CRITICAL()` / `portEXIT_CRITICAL()` when a task reads a multi-byte volatile

```c
/* Good ISR */
void USART1_IRQHandler(void) {
    BaseType_t higher_prio_woken = pdFALSE;
    uint8_t byte = USART1->RDR;
    xQueueSendFromISR(g_uart1_rx_queue, &byte, &higher_prio_woken);
    portYIELD_FROM_ISR(higher_prio_woken);
}
```

## Comments

- Comment the *why*, never the *what* (the code says what, you say why)
- Use `/* */` for block and section comments, `//` for end-of-line
- Every public function gets a brief header: purpose, params, return value
- Mark deferred work explicitly: `// TODO(username): description`
- Mark known workarounds: `// HACK: SX1276 requires 100 µs CS hold after last byte (errata §4.1.3)`
