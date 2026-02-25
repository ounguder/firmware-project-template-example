# Firmware Project Template — Example

A fully filled reference implementation of the
[firmware-project-template](https://github.com/ounguder/firmware-project-template),
based on an imaginary IoT field monitoring project called **AgroNode-FW**.

Use this repo to understand what every template file looks like when properly filled
before applying the blank template to your own project.

## The Imaginary Project: AgroNode-FW

AgroNode-FW is the embedded firmware for a battery-powered soil monitoring node
deployed in agricultural fields as part of a larger IoT system (EcoTwin).

| Property | Value |
|----------|-------|
| MCU | STM32L476RG |
| Board | AgroNode-HW Rev 1.1 (custom PCB) |
| Sensors | Teros-54 (soil VWC + temp), SHT31 (air temp + humidity), SEN0640 (PAR) |
| Communication | LoRa (SX1276, 868 MHz, SF10) |
| Build system | PlatformIO + arm-none-eabi-gcc |
| RTOS | FreeRTOS |
| Frame | 19-byte binary, little-endian |

The project is fictional but technically realistic — hardware errata, bugs,
field test findings, and design decisions are all based on real embedded development scenarios.

## What's Included

```
├── CLAUDE.md                   ← filled agent briefing for AgroNode-FW
├── CLAUDE.local.md             ← example local machine config
├── VAULT-BLUEPRINT.md          ← example vault hierarchy (EcoTwin → Prototype Phase → ...)
├── WORKFLOW.md                 ← workflow guide
├── TEMPLATE-GUIDE.md           ← file-by-file reference with examples
├── .claude/rules/
│   ├── coding-style.md         ← C11 conventions specific to this project
│   ├── hardware.md             ← AgroNode pin ownership, power domains, timing
│   └── safety.md               ← project-specific NEVER/ALWAYS rules with build flags
├── docs/
│   ├── FSD.md                  ← full system design with 19-byte frame spec
│   ├── HARDWARE.md             ← complete AgroNode-HW Rev 1.1 pin map and power tree
│   ├── PROTOCOL.md             ← LoRa frame spec with C encoding and Python decoding
│   ├── BRING-UP.md             ← step-by-step bring-up with expected serial output
│   ├── DEBUGGING.md            ← real errata, 4 known bugs, debug procedures per symptom
│   └── HANDOFF.md              ← realistic mid-project session handoff
├── Report/
│   ├── 2025-03-10-frame-encoder-test-results.md   ← test results with a bug found mid-report
│   └── 2025-03-13-lora-link-budget-analysis.md    ← SF/BW selection analysis
└── lessonsLearned/
    ├── 2025-03-11-vwc-double-scaling-postmortem.md ← root cause: unit annotation missing on struct field
    └── 2025-03-14-sdi12-low-temperature-issue.md  ← SDI-12 timing drift at low temperature
```

## How to Read This

- Start with `CLAUDE.md` to see what a filled agent briefing looks like
- Read `docs/FSD.md` to see a complete system design with a real binary frame spec
- Read `docs/DEBUGGING.md` to see how bugs and errata are documented as they are found
- Read `docs/HANDOFF.md` to see what a realistic end-of-session status looks like
- Read `lessonsLearned/` to see the format and depth expected in post-mortems

## Related Repositories

| Repo | Purpose |
|------|---------|
| [firmware-project-template](https://github.com/ounguder/firmware-project-template) | Blank template — copy this for a new project |
| [firmware-project-template-ci](https://github.com/ounguder/firmware-project-template-ci) | Living master template — continuously improved over time |
