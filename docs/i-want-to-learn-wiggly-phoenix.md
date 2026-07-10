# Trainer mega-pass: full audit · nerd content · visual fidelity · hover-glossary

## Context

The user asked for four things on `/home/user/nucleo-f439zi-trainer/index.html` (~381 KB,
17 missions + home/board/wiring/tracer, all previously doc-verified):

- **B. Add missing / "cool nerdy" STM32 & RTOS content** — user selected ALL four packs:
  Mission 18 (build-an-RTOS), debug&trace, silicon-identity+linker-dark-arts, bootloader-jump+dual-bank.
- **C. More interactive & visual, better overall fidelity** — user selected ALL four upgrades:
  home learning-path map, MPU strip + cycle bars, reset tree + RTC power island, global micro-polish.
- **D. A toggleable "Explain terms" mode** — every technical term hoverable (quick what/why),
  clickable (detailed beginner→expert explanation). ~200 terms, tiered depth. Plus a Glossary view.

Execution order: **A (fix errors first) → B (new content) → C (visuals) → D (glossary last, so it
annotates final text)** — verification after each phase.


## B. New content packs (all doc-verified before shipping)

### B1. Mission 18 — "Threads without an OS → build a scheduler" (new mission, after m17)
The RTOS mission, from silicon up. Sections:
- **Two stacks, two worlds**: MSP vs PSP, CONTROL register, why ISRs stay on MSP (PM0214 §2.1.2).
- **A task is a stack + a pointer**: crafting the initial fake exception frame (xPSR=0x01000000,
  PC=task entry, LR=0xFFFFFFFD…), the TCB as just `{sp}` to start.
- **The context switch**: PendSV walk-through (reuse/cross-link m16's ctxWidget), the actual
  ~20-instruction assembly with commentary; why PendSV is lowest priority (no mid-ISR switches).
- **A complete 2-task round-robin kernel** in ~120 lines (codeblocks: task stacks, scheduler start
  via SVC or MSR PSP + first-frame pop, SysTick → PendSV pend).
- **What FreeRTOS adds**: blocked lists/vTaskDelay, queues (copy semantics), mutex vs binary
  semaphore, **priority inversion + priority inheritance** (Mars Pathfinder anecdote), stack
  high-water mark, idle hook, **tickless idle** (cross-link m14: WFI + reprogram SysTick).
- **Widget `schedWidget()`**: interactive scheduler timeline — 2-3 task lanes + idle, tick marks,
  PendSV arrows at switch points; buttons: "block Task A on delay(3)", "make Task B higher priority",
  play/step; shows ready-queue state per tick. SVG + optional rAF, REDUCED-aware.
- Also: modest `ctxWidget` upgrade in m16 (currently just two LED dots + text stepper) — draw the
  two PSP stack frames as labeled cell stacks (R0-R3,R12,LR,PC,xPSR) that fill/drain as you step;
  m16's coda then cross-links forward to m18.
- REGDB adds: none needed (SysTick/SCB already there — verify ICSR.PENDSVSET bit 28 present; add if missing).
- Quiz (4 q) + challenge (implement round-robin on the board, print task switches over VCP).
- **Facts pre-verified this session** (stdout greps of the PDFs): PM0214 Table 18 EXC_RETURN
  (0xFFFFFFF1/F9/FD handler/thread-MSP/thread-PSP non-FP + 0xFFFFFFE1/E9/ED FP variants),
  CONTROL.SPSEL bit 1 (reads 0 in Handler mode) / FPCA bit 2, stack-frame Figure 12; DDI0439
  12-cycle entry / 6-cycle tail-chain already cited in m8.

### B2. Debug & trace pack (extends Mission 12)
New h2 after the cycle lab: **"printf without a UART: ITM/SWO"** — 4 register writes
(DEMCR.TRCENA already shown; ITM_LAR 0xC5ACCE55 unlock, ITM_TCR, ITM_TER, stimulus port 0 write),
SWO pin = PB3 routed to ST-LINK via SB110 (UM1974 — verified this week), `ITM_SendChar` equivalent,
OpenOCD `tpiu config` one-liner. Then **DWT watchpoints** (DWT_COMP/MASK/FUNCTION — watch a variable
write with zero code changes) and **semihosting** (BKPT 0xAB, why firmware hangs without a debugger
attached, newlib `--specs=rdimon.specs` vs `nosys`). Plus `printf` retarget via `_write()` syscall.
Cite DDI0439 **Chapter 10** (ITM — Table 10-1 verified this session: ITM_STIM0-31 @0xE0000000-7C,
ITM_TER @0xE0000E00, ITM_TPR @0xE0000E40, ITM_TCR @0xE0000E80; the doc itself says "printf style"
debugging), PM0214, UM1974 SB110 table. Small REGDB add: ITM (TER/TCR/STIM0) + DWT_COMP0 set.
Resolved caveat: Table 10-1 has **no ITM_LAR** — the lock-access register (0xE0000FB0, key
0xC5ACCE55) is CoreSight/ARMv7-M-ARM territory; present it as exactly that and note OpenOCD's
`tpiu config` handles the unlock for you.

### B3. Silicon identity + linker dark arts
- In **m13 (forensics)**: "Know your exact die" — all pre-verified this session:
  96-bit UID @ 0x1FFF 7A10 (RM0090 §39.1 — word0 = X/Y **wafer coordinates**, words1-2 = ASCII
  **lot number** + wafer number: your chip knows where on the wafer it was born); flash-size
  register @ 0x1FFF 7A22 (§39.2, 16-bit F_SIZE in KB); DBGMCU_IDCODE @ 0xE004 2000 (§38.6.1:
  DEV_ID=0x419 for F42x/43x; REV_ID 0x1000=A, 0x1003=Y, 0x1007=1, 0x2001=3, and es0206 Rev 23
  Table 2 **extends** RM0090 with 0x2003 = revs 4/5/B). Killer hook: **es0206 §2.2.12 — revision-A
  silicon has NO Over-drive mode**, so mission 4's 180 MHz liturgy physically cannot run on a
  rev-A chip; "read REV_ID before you debug a clock problem". Uses: serial numbers, MAC
  generation, per-unit calibration keys. Codeblock + REV_ID table (no widget needed — can't read
  the user's chip from a web page; say so).
- In **m2 (linker)**: "Linker dark arts" h3: `.noinit` NOLOAD section surviving reset (pairs with m13
  reset forensics — crash breadcrumbs), RAM functions (`.ramfunc`, long_call, why: flash writes stall
  the bus — cross-link m16 IAP), stack painting 0xA5 + high-water measurement, placing a CRC of .text
  at end of flash (objcopy + `--gap-fill` + srec_cat mention; checked at boot vs CRC peripheral, m13 tie-in).

### B4.0 Mission-16 gap-fix (audit finding, pre-verified): which pins the ROM bootloader hears
m16 says "drive it with a USB-UART dongle" but never names the pins — and the natural guess
(PD8/PD9, the VCP pins) is WRONG: the ROM bootloader does not listen there. AN2606 Table 76
(verified): **USART1 PA9/PA10**, **USART3 on PB10/PB11 OR PC10/PC11** (both variants scanned),
CAN2 PB5/PB13, USB OTG FS DFU PA11/PA12; serial config **8-even-1** (even parity — the classic
gotcha vs 8N1); bootloader claims **8 KB SRAM from 0x2000 0000** while running. Board hookup to
add: PC10/PC11 = Zio CN8 D45/D46; PB10/PB11 = CN10 D36/D35 — both reachable without morpho.

### B4. Bootloader-jump + dual-bank (extends Mission 16)
New h2: **"Jumping to an application (and the five classic mistakes)"** — the canonical sequence
(deinit peripherals, disable IRQs, RCC to reset state, SCB->VTOR = APP_BASE, MSP = *(uint32_t*)APP_BASE,
branch to reset vector | 1 for Thumb), the 5 gotchas (forgot VTOR, SysTick still firing, pending IRQs,
stack in use, missing Thumb bit). Then **dual-bank on the F42x/43x** — pre-verified: BFB2 user
option bit selects bank-2 boot, and the nuance is a gift: with BFB2 set **the device actually
boots into system memory and the ROM bootloader performs the jump to bank 2** (RM0090 §2.4 boot
config + AN2606); read-while-write across banks is §3.6.5 (RWW) — run from bank 1 while erasing
bank 2, the mechanism behind seamless A/B updates. Small static SVG for the A/B flow ok.

XP: +Mission 18 (nav renumber automatic), new awards & quizzes → bump `paintXP()` max (currently 1080)
to the new computed total; add one rank tier name for the top.

## C. Visual & fidelity upgrades

- **C1. Home learning-path map** (`renderHome` ~L4866): subway-style SVG curriculum — three
  line-arcs (foundations m1-m5 · peripherals m6-m9+mspi · systems m11-m18; note NO m10) with one
  node per mission, node filled when `S.missionDone[id]`, current position marker, hover =
  mission title chip, click = go(mission). Keep the existing kv quick-facts card and the route
  table's "you leave with" blurbs (move them to node hover/detail); add progress stats row
  (XP, rank, missions done, challenges done). Fix the "/10 missions" hardcode here. Reduced-motion
  aware (static drawing anyway).
- **C2a. MPU strip (m11)**: in `mpuWidget`, render configured regions on a horizontal 4 GB
  log-position strip (skyline aesthetic, same fmt helpers), region number badges, overlap shown by
  stacking order (higher region wins) — makes the priority rule visible.
- **C2b. Cycle-lab bars (m12)**: add numeric `pred` (cycles) to each CYC_EXP entry (doc-derived
  where possible; else honest "≈" with the reasoning already in prose). After the user records a
  measurement: two-bar (predicted vs measured) mini chart + Δ% readout.
- **C3a. Reset decision tree (m13)**: `resetWidget` upgrade — SVG flow: power event → BOR/POR →
  pin/software/watchdog paths → which RCC_CSR flag set; clicking a leaf highlights the path and
  the flag bit in the existing register grid. (Check current resetWidget shape from inventory first.)
- **C3b. RTC power island (m17)**: static-but-hoverable SVG — the chip outline with the backup
  domain drawn as an island (RTC, LSE osc, 20 BKP regs, 4 KB BKPSRAM, tamper pin) behind an
  isolation wall; VDD region grays out on a "kill VDD" toggle while VBAT island stays lit; labels
  cite RM0090 §5.1.2/§26.
- **C4. Global micro-polish**: ~120 ms fade on view change (skip if REDUCED), focus-visible ring on
  all new interactive elements (.term, skyband, lprow, afc, zbar already ok — sweep the new ones),
  consistent `.widget-title` phrasing (Title — subtitle ref chips), spacing normalization pass
  (margins between h2/widget/codeblock), sidebar footer area for the new glossary toggle (see D).

## D. "Explain terms" glossary system (~200 terms, tiered)

Architecture validated against the actual file by a Plan agent; key corrections adopted:
`mouseenter`/`focus` don't bubble → delegate `pointerover/pointerout` + `focusin/focusout` on
**document** (modal lives on body); `e.pointerType==='touch'` → skip tooltip, open modal.
Annotator uses a **recursive childNodes walk** (NOT TreeWalker — harness has none; REJECT/SKIP
semantics bug-prone). No "processed" markers (a marked panel whose innerHTML is rewritten would
never re-annotate — idempotency comes from skipping `.term` + zero re-matches instead.

- **Data**: `GLOSSARY` map of ~200 entries `{t:title, cat, short (hover), body (detail HTML),
  also:[related keys], ref}`. Tier-1 (~100 core terms): full "in one sentence → from zero →
  the details → on this chip/board" body. Tier-2: sentence + solid paragraph.
- **Canonical term list** (execution scope; aliases in parens; trim/merge during writing but keep
  hover coverage for every technical word actually used in the app):
  - *memory & buses*: register, bit-field, reset value, memory-mapped I/O, volatile, read-modify-write,
    atomic access, alignment, endianness, address space, memory map, flash, SRAM, CCM RAM, backup SRAM,
    option bytes, wait state, ART accelerator, prefetch, bus matrix, AHB, APB, bus bridge, bus master,
    arbitration, bit-banding (alias region).
  - *Cortex-M core*: Cortex-M4, Thumb, pipeline, load/store architecture, PC, LR, SP, MSP, PSP,
    CONTROL, xPSR (APSR/IPSR/EPSR), privileged/unprivileged, Handler/Thread mode, exception,
    exception frame, stacking, lazy stacking, FPU, MPU, region, XN, SVC, PendSV, SysTick, NMI,
    HardFault, MemManage, BusFault, UsageFault, vector table, VTOR, reset vector, LDREX/STREX,
    exclusive monitor, memory barrier (DSB/ISB/DMB), WFI, WFE, PRIMASK, BASEPRI, FAULTMASK,
    tail-chaining, late arrival, priority grouping, preempt vs sub-priority, EXC_RETURN.
  - *clocks*: HSI, HSE, LSI, LSE, PLL, VCO, prescaler, SYSCLK, HCLK, PCLK, the APB ×2 timer rule,
    MCO, clock tree, clock gating, CSS, crystal vs driven clock, ppm, jitter, over-drive,
    voltage scaling, flash latency.
  - *GPIO*: GPIO, port, MODER, OTYPER, OSPEEDR, PUPDR, IDR, ODR, BSRR, AFR, alternate function,
    analog mode, push-pull, open-drain, pull-up/pull-down, floating input, Schmitt trigger,
    slew rate, FT (5 V-tolerant) pin, debounce.
  - *interrupts*: interrupt, ISR, IRQ number, NVIC, pending/active, EXTI, edge vs level trigger,
    latency, nesting, critical section, race condition.
  - *timers*: counter, PSC, ARR, CCR, update event, UIF, shadow/preload register, PWM, duty cycle,
    edge/center-aligned, input capture, output compare, one-pulse, encoder mode, dead-time,
    break input, TRGO (master/slave).
  - *serial*: UART/USART, baud rate, BRR, oversampling, start/stop bit, parity, framing error,
    overrun, flow control (RTS/CTS), VCP, CDC-ACM, TXE/TC/RXNE, 8N1/8E1, autobaud;
    SPI, MISO/MOSI/SCK/NSS, CPOL/CPHA (modes 0-3), full duplex, chip select;
    I2C, SDA/SCL, wired-AND, START/STOP condition, ACK/NACK, clock stretching, arbitration loss,
    repeated start; I2S.
  - *DMA*: DMA, stream, channel, request mapping, transfer-complete/half-transfer, FIFO, burst,
    circular mode, double buffering, ring buffer.
  - *analog*: ADC, sample-and-hold, sampling time, resolution, quantization, LSB, Vref/VDDA,
    injected vs regular, scan/continuous mode, EOC, temperature sensor, DAC, output buffer,
    wavetable, Nyquist/aliasing.
  - *power*: Run/Sleep/Stop/Standby, SLEEPDEEP, wakeup source, WKUP pin, regulator (main/low-power),
    brown-out reset, POR/PDR, VBAT, backup domain, DBP bit, coin cell, IDD, tickless idle.
  - *reset & safety*: NRST, reset cause flags (RCC_CSR), watchdog, IWDG, WWDG, window, timeout,
    refresh ("kicking"), CRC, polynomial, RDP levels, write protection, tamper, lockup,
    stack overflow, stack painting, .noinit, errata.
  - *boot & toolchain*: BOOT0/BOOT1, boot alias, system memory, ROM bootloader, DFU, IAP,
    dual-bank, BFB2, RWW, linker, linker script, section, .text/.data/.bss/.rodata, heap, stack,
    startup code, crt0, newlib (nano.specs), semihosting, syscall (_write), objcopy,
    .bin/.hex/.elf, map file, symbol, LMA/VMA, arm-none-eabi, -mfloat-abi (hard float),
    optimization vs volatile, CMSIS, HAL, Makefile.
  - *debug*: SWD, JTAG, SWDIO/SWCLK, debug probe, ST-LINK, OpenOCD, GDB, breakpoint (hw/sw),
    watchpoint, DWT, CYCCNT, ITM, SWO, TPIU, trace, flash loader, single-step, backtrace, UID,
    DBGMCU_IDCODE (die revision).
  - *RTOS*: RTOS, task, TCB, scheduler, round-robin, preemptive vs cooperative, time slice, tick,
    context switch, ready/blocked states, queue, semaphore (binary/counting), mutex,
    priority inheritance, priority inversion, deadlock, starvation, idle task, hook,
    stack high-water mark, reentrancy, ISR-safe API, FreeRTOS.
  - *board & electrical*: solder bridge, jumper, morpho, Zio, shield, enumeration, decoupling,
    load capacitance, EMI, radiated emissions, spread spectrum, transceiver, PHY, RMII, MDIO,
    level shifting, absolute maximum rating, ESD.
- **Schema**: `GLOSSARY = { dma: {t:'DMA', cat:'bus', m:['DMA1','DMA2'] /*aliases*/, short:'…',
  body:'<p>beginner…</p><p>details…</p><p><b>On this chip:</b> … ${ref(...)}</p>', also:[keys],
  ref:'RM0090 §10'}, … }`. **Case rule is derived, not configured**: alias containing [A-Z] ⇒
  case-sensitive (DMA, BSRR); all-lowercase ⇒ case-insensitive ("vector table"). Aliases must
  start/end on word chars (so `\b` works); `RCC->CSR`-style aliases legal.
- **Matcher** (`glossSegment(text)` — pure, node-unit-testable): ONE case-insensitive regex,
  all aliases regex-escaped + uniform `s?` plural, sorted longest-first (ordered alternation ⇒
  "DMA stream" beats "DMA"); per match, lowercase-lookup then **post-hoc case verification** for
  case-sensitive aliases — on mismatch, resume at `m.index+1` (stops "can" matching CAN). No
  nested quantifiers ⇒ no backtracking risk; ~250 alternatives over 30-80 KB = a few ms/render.
- **Annotator** `glossAnnotate(root, skipKey)`: recursive childNodes walk collecting nodeType-3
  nodes, then replaces each with text+`<span class="term" data-g tabindex="0" role="button"
  aria-haspopup="dialog">` fragments. Skip when `parent.closest(GSKIP)` where
  `GSKIP = 'pre,svg,a,button,label,input,select,textarea,summary,[role=button],[onclick],
  .term,.ref,.bit,.memseg,.afc,.rmbit,.tr-term'` (covers the app's clickable non-buttons; found
  hazard: gpioWidget writes `e.target.textContent` on its clock button — skip-list makes it moot).
  **Annotate inline `<code>`** (that's where BSRR/RCC->CSR anchors live); skip `<pre>` wholesale
  (protects copyCode innerText + avoids `volatile` false hits in source listings).
- **Toggle**: static markup between `#nav` and `#xpbox`; `S.gloss` (default 0) in the S literal;
  `glossToggle(on)` → save + `glossWatch(on)` + `go(CUR)` (clean re-render; no un-annotator);
  track `CUR` in `go()`. `go()` also gets: `if(S.gloss) glossAnnotate(c)` after `v.render(c)`.
- **Observer** `glossWatch(on)`: MutationObserver (childList+subtree) on #content, collecting
  added-node parents into a dirty Set; 120 ms debounced flush does **disconnect → annotate
  still-`isConnected` roots → observe** (own mutations never queue — no reentrancy flag needed);
  hide tooltip at flush start. Lazy-created behind `typeof MutationObserver` guard.
- **Tooltip**: singleton `#glosstip` (`role=tooltip`, `pointer-events:none`), fixed-position from
  getBoundingClientRect with top-edge flip; `aria-describedby` set on show; hidden on window
  scroll (capture, passive). Delegated `pointerover/out` + `focusin/out` on document with
  `?.`-guarded registration (harness-safe; app never document-delegates today).
- **Modal**: lazily created `#glossback > #glossbox` (`role=dialog aria-modal aria-labelledby`,
  tabindex=-1, focused on open); back-stack for related-term navigation; body rendered from
  entry.body then `glossAnnotate(body, selfKey)` ALWAYS (related terms clickable in-modal even
  with toggle off) + explicit "Related:" row from `also`; Esc (document keydown while open),
  backdrop click, focus-restore-if-connected on close. Never writes the hash.
- **Glossary view**: `renderGlossary` + `VIEWS.push({id:'gloss', nav:'Glossary'})` — search input
  modeled on the board pin-finder; rows grouped by cat; row text itself rendered as `.term` spans
  (same delegation opens the modal).
- **Deep link**: `#g=<key>` or `#<viewid>@g=<key>`; single integration point = the boot line
  (`go(location.hash…)` L4932): parse `(?:^|@)g=([\w-]+)$`, route the view part, `glossOpen(key)`
  after. go()'s hash rewrite then consumes the deep link — matches the app's one-shot hash
  semantics (no hashchange listener exists). Headless screenshots use `#m8@g=dma`. Unknown key =
  silent no-op. (NOT `?g=` — query strings on file:// add replaceState questions for no benefit.)
- **CSS** (~30 lines before `</style>`): `.term{text-decoration:underline dotted var(--accent);
  text-underline-offset:3px}` (no layout shift, both themes, no transitions ⇒ REDUCED moot),
  tip/modal/backdrop/toggle/view rows; `.term:focus-visible` matches the existing focus rule.
- **Order of implementation**: CSS+toggle+S.gloss → data stub (~15 entries) + glossSegment +
  glossAnnotate + node unit tests → tooltip/modal/delegation/watch → go() hook + view + boot
  line → harness green with toggle off + browser smoke (quiz options and gpio clock button still
  work with toggle ON) → bulk-author remaining ~185 entries (each ref verified vs PDFs) →
  screenshot pass over `#<view>@g=<key>` URLs.

## Verification (after each phase; full battery at the end)

- `node --check` on the extracted script; fake-DOM smoke render of ALL views (existing
  stubs.js/check.js harness — now 22+ views incl. m18 + Glossary).
- **Glossary unit tests in node**: glossSegment cases (acronym case-sensitivity, longest-first,
  plural, idempotence when re-run on wrapped output, term-inside-word non-match, ~200-key regex
  builds without error); every `also:` link resolves to an existing key; every GLOSSARY body's
  `ref()` sections exist in the doc extracts (spot-grep).
- **Data checks**: CYC_EXP pred numbers consistent with prose; MPU strip log positions; REGDB
  invariants (hi≥lo, hi≤31) incl. new ITM/DWT/ICSR entries; award() total == paintXP max.
- **Doc re-verification**: every NEW claim grep-verified in the fresh extracts (PM0214 exception
  frame & EXC_RETURN, RM0090 §39 UID/flash-size, §38.6.1 IDCODE, §3.9.2 dual-bank/BFB2,
  DDI0439 ITM/DWT registers, AN2606/AN3155 untouched-but-spot-checked).
- **Screenshots** (headless Firefox + PIL crops, light AND dark, plus 900 px narrow): home path
  map, m11 MPU strip, m12 bars + ITM section, m13 reset tree, m16 jump section, m17 power island,
  m18 scheduler widget, a mission page with glossary ON (deep-link hash) showing annotations,
  the term modal, and the Glossary view. Confirm no horizontal scroll; REDUCED path renders.
- Nav shows 01-18 contiguous; m14↔m18 tickless cross-links resolve; XP max updated.
- Update the project memory file at the end.
