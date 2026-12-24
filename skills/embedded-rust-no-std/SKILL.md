---
name: embedded-rust-no-std
description: Writes and reviews no_std Rust firmware on embassy, RTIC or bare cortex-m-rt - detects target, HAL and runtime, keeps the crate no_std/no_main, uses typed HAL peripherals with SAFETY notes on any unsafe, defmt logging, size-tuned release profile, flashing with probe-rs and reporting flash/RAM with cargo size. Use when the user asks to "write embedded Rust", "add a driver to my embassy/RTIC project", "port this firmware to Rust" or "flash with probe-rs".
---

# Embedded Rust (no_std)

Use this for microcontroller firmware in Rust without the standard library.

## 1. Detect the setup

Read before writing:

- `.cargo/config.toml`: `[build] target` (e.g. `thumbv6m-none-eabi` Cortex-M0/M0+, `thumbv7em-none-eabihf` M4F/M7F, `thumbv8m.main-none-eabihf` M33F, `riscv32imc-unknown-none-elf`, `riscv32imac-unknown-none-elf`), `runner` (usually `probe-rs run --chip <CHIP>`), `rustflags` (linker scripts `-Tlink.x`, `-Tdefmt.x`).
- `Cargo.toml`: HAL crate (`embassy-stm32`, `embassy-nrf`, `embassy-rp`, `stm32f4xx-hal`, `nrf52840-hal`, `rp2040-hal`, `esp-hal`), runtime (`embassy-executor`, `rtic`, or bare `cortex-m-rt` with `#[entry]`), chip feature flags, `defmt`, `panic-probe`.
- `memory.x` (flash and RAM origin/length) if the HAL does not provide one.
- `rust-toolchain.toml` (channel and `targets`).

State the target triple, chip, HAL and version, and runtime before writing code. If unclear, ask for the board and chip part number.

## 2. Rules

1. **Crate attributes**: `#![no_std]` and `#![no_main]` stay. Never add a dependency that needs `std`: check its `Cargo.toml` for a `std` feature and set `default-features = false`. No heap unless `alloc` is already set up with a global allocator (e.g. `embedded-alloc`); prefer `heapless::Vec`/`String` with fixed capacity.
2. **Typed peripherals and ownership**: take peripherals once (`let p = embassy_stm32::init(Default::default());`, RTIC `cx.device`, or `pac::Peripherals::take().unwrap()` in bare code) and move them into drivers. Use HAL types (`Output`, `Input`, `Spi`, `I2c`, `Uart`) and `embedded-hal` 1.0 / `embedded-hal-async` traits for drivers, so they stay portable.
3. **unsafe**: raw register access only when the HAL lacks the feature. Every `unsafe` block gets `// SAFETY:` naming the register contract (e.g. "RCC.CFGR write while PLL disabled, per RM0090 §7.3.3; no other owner of RCC"). Never `static mut` without a critical section; use `critical_section::Mutex<RefCell<T>>`, embassy `Mutex`/`Signal`/`Channel`, or RTIC `#[shared]` resources.
4. **No busy waiting**:
   - embassy: `#[embassy_executor::task]` async tasks, `Timer::after_millis(..).await`, async peripheral methods, `Channel`/`Signal` between tasks.
   - RTIC: hardware tasks bound to interrupts, software tasks with priorities, `Mono::delay(..).await` (RTIC 2).
   - Never block (delay loops, waiting on a flag, long computation, `defmt` floods) inside an interrupt handler; hand work to a task.
5. **Logging and panics**: `defmt` with `defmt-rtt` for logs (`defmt::info!`), `panic-probe` with the `print-defmt` feature for panics. Set log level with `DEFMT_LOG=info`. In production builds consider `panic-halt` or a reset handler, as the user decides.
6. **Size profile** in `Cargo.toml`:
   ```toml
   [profile.release]
   opt-level = "s"      # or "z" if flash is tight
   lto = "fat"
   codegen-units = 1
   debug = 2            # symbols stay in the ELF only, not on flash; defmt needs them
   incremental = false
   ```
   Keep `[profile.dev] opt-level = 1` or higher if timing-sensitive code fails at 0.
7. **Interrupt priorities and timing**: state which interrupts the code uses and their priority; embassy's executor-per-priority (`InterruptExecutor`) for hard real-time parts.

## 3. Build, flash, measure

```sh
cargo build --release
cargo size --release -- -A        # needs cargo-binutils: cargo install cargo-binutils; rustup component add llvm-tools
probe-rs run --chip <CHIP> target/<triple>/release/<bin>   # or: cargo run --release (uses the runner)
```

List chips with `probe-rs chip list`. If `cargo-binutils` is not installed, use `arm-none-eabi-size target/<triple>/release/<bin>` or `rust-size` from llvm-tools.

Report flash use = `.text` + `.rodata` + `.data` (initial values stored in flash) and RAM use = `.data` + `.bss` (+ stack and any `.uninit`), each against the `memory.x` lengths. Flag over 85% use of either.

Never mass-erase, change option bytes, lock the chip or write OTP/readout protection without an explicit yes from the user.

## 4. Testing without hardware

- Host-testable logic goes in a separate crate or module without HAL dependencies, tested with plain `cargo test` on the host target.
- On-target tests: `defmt-test` or `embedded-test` with `probe-rs` as runner, if the user has a board connected.

## Output

```
Target: <triple>, chip <CHIP>, HAL <crate vX>, runtime <embassy/RTIC/cortex-m-rt>
| File | Change | unsafe blocks (with SAFETY) |
|---|---|---|
Build: cargo build --release — ok/fail
| Region | Used | Size | % |
|---|---|---|---|
| Flash | 48.2 KiB | 512 KiB | 9% |
| RAM | 12.1 KiB | 128 KiB | 9% |
Flashed: probe-rs run — ok / not run (no board)
```
