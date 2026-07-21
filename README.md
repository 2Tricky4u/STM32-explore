<div align="center">

<img src="assets/banner.svg" alt="NUCLEO-F439ZI // TRAINER — own the machine, register by register" width="100%">

<br><br>

**A single-file interactive trainer for the STM32 NUCLEO-F439ZI:**
**18 bare-metal missions, a register-accurate virtual bench, and a 12-stage guided build of a tamper-evident flight recorder.**

<br>

### [**▶ &nbsp;OPEN THE TRAINER**](https://2tricky4u.github.io/STM32-explore/)

*no install · no build · no account — one HTML file*

<br>

![file](https://img.shields.io/badge/app-one_HTML_file-FFB347?style=flat-square&labelColor=1a1610)
![deps](https://img.shields.io/badge/dependencies-0-FFB347?style=flat-square&labelColor=1a1610)
![target](https://img.shields.io/badge/target-STM32F439ZIT6-B45E00?style=flat-square&labelColor=1a1610)
![core](https://img.shields.io/badge/core-Cortex--M4F-B45E00?style=flat-square&labelColor=1a1610)
![xp](https://img.shields.io/badge/XP_ceiling-2035-d8c9a8?style=flat-square&labelColor=1a1610)

<br>

<img src="assets/home-dark.png" alt="Trainer home — mission map, XP, daily drill, flight recorder card" width="92%">

</div>

---

```text
> T+00:00  POWER ON     18 missions · 12-stage project · 37 views · one 1.2 MB file
> T+00:01  SELF-TEST    108 quiz questions · 11 challenges · 18 machine-verified goals
> T+00:02  SOURCES      76 citation chips — UM1974 · RM0090 · DS9484 · PM0214 · DDI0439
> T+00:03  GLOSSARY     336 hover-terms feeding a spaced-repetition daily drill
> T+00:04  PERSISTENCE  progress lives in your browser (localStorage) — no server
```

Written for someone who already knows C, memory, and compilers — and now wants
the silicon. Every fact in the trainer carries a citation chip that names the
manual and section it was checked against; hover any term for a glossary card;
miss a quiz question and it comes back on a spaced-repetition schedule until it
sticks.

## Quick start

**In a browser** — open the [live site](https://2tricky4u.github.io/STM32-explore/), or run it locally:

```sh
git clone https://github.com/2Tricky4u/STM32-explore.git
xdg-open STM32-explore/index.html     # file:// is fine — no server needed
```

**On real hardware** — every mission has an "on real hardware" track. You need:

| | |
|---|---|
| Board | NUCLEO-F439ZI (Micro-B cable on CN1) |
| Toolchain | `gcc-arm-none-eabi` |
| Flashing | `openocd` or `stlink-tools` |
| Terminal | `minicom` (ST-LINK VCP, 115200 8N1) |

## The route — three lines, one machine

| 🟡 foundations | 🟢 peripherals | 🟣 systems |
|---|---|---|
| 01 · Meet the machine | 06 · UART | 11 · Atomicity & protection |
| 02 · Boot & bare metal | 07 · SPI & I2C | 12 · Measure it — the cycle counter |
| 03 · GPIO | 08 · Interrupts & NVIC | 13 · Reliability & forensics |
| 04 · Clocks & the RCC | 09 · DMA | 14 · Power, EMI & the physical chip |
| 05 · SysTick & timers | 10 · ADC & capstone | 15 · The chip you have not used yet |
| | | 16 · Boot paths & the bootloader |
| | | 17 · Time & the backup domain |
| | | 18 · Build a scheduler |

Each mission pairs theory with simulators, a register explorer transcribed
field-by-field from RM0090 and PM0214, quizzes, and real-board work over
GCC + Make + OpenOCD — plus a wiring lab on the actual pin plan.

## The virtual bench

<div align="center">
<img src="assets/bench-dark.png" alt="Virtual bench — CMSIS-shaped code, live board view, register traffic heat" width="92%">
</div>
<br>

A live F439 you can't brick: write CMSIS-shaped code against the real register
map, run it, and watch the board, the die, the registers and the clock tree
react. Behavioral simulation — register contracts per RM0090, not cycles.
Every rule it enforces cites the manual, **including the ways it lets you
fail**: unclocked peripherals read dark, a wrong flash-key sequence locks the
control register until reset, programming flash ANDs bits instead of storing
them.

- **22 presets**, from *Blink LD2* to the full flight-recorder stages
- **7 fault scenarios** — watchdog reboot loop, flash-latency HardFault,
  hardware tamper wipe, reset forensics, dead sensor, power cut mid-write,
  the naive updater
- **18 goals** that verify actual machine state (some reset or power-cycle the
  machine themselves to prove persistence) and pay out XP
- Modeled peripherals across 26 register blocks: RCC, GPIO, SysTick, TIM,
  USART, SPI + a virtual accelerometer, DMA, ADC, IWDG, RTC/backup domain,
  CRC, flash program/erase, DWT cycle counter, MPU

## The project — FLIGHT RECORDER

<div align="center">
<img src="assets/fr-stage-dark.png" alt="FR-07 — the flash journal: unlock ritual, program-as-AND, append-only records" width="92%">
</div>
<br>

A 12-stage guided build of a secure embedded flight recorder: SPI sensor →
DMA acquisition → cooperative scheduler → append-only flash journal → hash
chain → UART extraction CLI → watchdog black box → A/B secure update → MPU
red team. Every stage runs on the bench, is checked by a goal verifier, and
ships register-level C for the real board.

| Stage | | |
|---|---|---|
| `FR-01` | **Preflight** | The brief, the budget, the scaffold |
| `FR-02` | **The sensor** | An SPI accelerometer driver that expects failure |
| `FR-03` | **Time** | Timestamps you can defend to an investigator |
| `FR-04` | **The ring buffer** | Two owners, one array, zero locks |
| `FR-05` | **DMA acquisition** | The CPU stops touching the data path |
| `FR-06` | **The scheduler** | Cooperative round-robin, budgeted and traced |
| `FR-07` | **The flash journal** | Append-only records that outlive the power |
| `FR-08` | **The hash chain** | One flipped bit condemns the whole tail |
| `FR-09` | **The CLI** | Extraction: dump, verify, wipe — over one UART |
| `FR-10` | **The black box** | Watchdog, breadcrumbs, and a boot-time autopsy |
| `FR-11` | **Secure update** | A/B slots, verified commits, a counter that only climbs |
| `FR-12` | **Red team** | MPU walls, then attack everything you built |

The journal the stages build, straight from FR-07:

```text
> JOURNAL FORMAT — sector 22 @ 0x081C 0000
> record = 16 B: [seq, t_ms, z<<16|x, crc] · crc = CRC(seq, t, data)
> append-only: next free slot = first word reading 0xFFFF FFFF (erased)
> seal written LAST — a half-written record must FAIL its check, loudly
> wear: alternate sectors 22/23 on wrap · 10 kcycle endurance
```

Stages FR-01 and FR-12 offer a **downloadable firmware bundle** — 11 files of
register-level C (no HAL): Makefile, linker script with a `.noinit` crash
region, startup, sensor/journal/chain/CLI/crash modules — built with
`arm-none-eabi-gcc`, flashed with OpenOCD.

## Everything is cited

The `docs/` directory holds the exact documents the trainer was written
against; every fact chip in the app names its section.

| Doc | What it is |
|---|---|
| RM0090 | STM32F4 reference manual — the register truth |
| PM0214 | Cortex-M4 programming manual — core, NVIC, MPU, faults |
| DS9484 | STM32F437/F439 datasheet — limits, timings, endurance |
| UM1974 | Nucleo-144 board manual — pins, solder bridges, ST-LINK |
| DDI 0439 | Arm Cortex-M4 TRM — cycle counts, exception latency |
| AN2606 / AN3155 | System bootloader & USART protocol |
| ES0206 | Device errata — where the silicon disagrees with the manual |

PDFs are © STMicroelectronics / Arm, included for reference; the app never
loads them.

## How it's tested

Development is gated by a headless harness that boots the app in a fake DOM
and asserts on it: every view renders, the XP ceiling recomputes exactly,
~200 checks on bench semantics (SPI/DMA/flash/MPU contracts incl. the failure
paths), and every flight-recorder preset runs through the real bench engine
with its goal verifier required to pass. The firmware bundle is unzipped and
compiled with `arm-none-eabi-gcc` on every change, and interactive widgets are
smoke-tested in a real headless browser.

## Repo layout

```text
index.html   the entire app — ~12,300 lines, no build step, no dependencies
docs/        the manuals every citation chip refers to
assets/      README banner & screenshots
```
