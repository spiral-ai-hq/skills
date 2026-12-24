---
name: stm32cubemx-project
description: Edits an STM32CubeMX .ioc project and regenerates code without losing user code - finds the .ioc, toolchain and CubeMX version, checks all edits in generated files sit inside USER CODE blocks, changes pins, clocks and peripherals one at a time in the .ioc, checks alternate functions and clock limits, regenerates headless, builds and reports flash and RAM use. Use when the user asks to "add a peripheral in CubeMX", "change STM32 pins or clock", "regenerate CubeMX code", "my CubeMX regeneration deleted my code" or edits an .ioc file.
---

# STM32CubeMX project

Use this for STM32 projects whose initialization code is generated from a `.ioc` file by STM32CubeMX (standalone or inside STM32CubeIDE).

## 1. Locate the project and tools

- Find the `.ioc`: `find . -name '*.ioc' -not -path '*/build/*'`.
- Read its header lines: `Mcu.UserName` (part number), `Mcu.Package`, `ProjectManager.TargetToolchain` (e.g. `STM32CubeIDE`, `CMake`, `MDK-ARM V5`, `EWARM`, `Makefile`), `MxCube.Version`, `MxDb.Version`, `ProjectManager.FirmwarePackage` (e.g. `STM32Cube FW_F4 V1.28.0`).
- Check tools: STM32CubeMX installed (`STM32CubeMX` binary, or inside the CubeIDE install), a Java runtime if the CubeMX version needs one, and the build toolchain (`arm-none-eabi-gcc --version`, STM32CubeCLT, or CubeIDE headless build).
- If CubeMX is not available to run headless, stop and say exactly what is missing (CubeMX version matching `MxCube.Version`, firmware package version). Do not hand-edit generated files to imitate a regeneration.

## 2. Protect user code before regenerating

CubeMX keeps only code inside `/* USER CODE BEGIN <name> */ ... /* USER CODE END <name> */` blocks in generated files (`Core/Src/main.c`, `stm32xxxx_it.c`, `stm32xxxx_hal_msp.c`, `Core/Inc/main.h`, peripheral files like `usart.c` when "Generate peripheral initialization as a pair of .c/.h files" is on).

Check every generated file for code outside these blocks:
```sh
git diff --stat HEAD -- Core/        # if uncommitted changes exist
```
Compare with a fresh generation (step 5) if unsure, or inspect manually: any line outside BEGIN/END pairs that is not CubeMX-generated will be lost. List each such piece of code, and move it into the nearest USER CODE block or into a separate user file (`Core/Src/app.c`) before regenerating. Commit (or ask the user to commit) before regenerating so the result can be diffed.

## 3. Change the .ioc one peripheral at a time

The `.ioc` is a key=value text file. Examples:
```
PA9.Mode=Asynchronous
PA9.Signal=USART1_TX
PA10.Mode=Asynchronous
PA10.Signal=USART1_RX
USART1.BaudRate=115200
USART1.IPParameters=VirtualMode,BaudRate
Mcu.IP5=USART1
Mcu.IPNb=6
RCC.SYSCLKFreq_VALUE=168000000
```
Editing by hand is fragile (index keys like `Mcu.IPn`, `Mcu.Pinn`, `Mcu.PinsNb`, `Mcu.IPNb` must stay consistent, and `IPParameters` lists set fields). Prefer making the change in the CubeMX GUI and committing the resulting `.ioc` diff; when editing by hand, change one peripheral, then open/regenerate to let CubeMX validate it. Show the `.ioc` diff for each change.

## 4. Check pins and clocks

- **Pins**: check every assigned signal against the part's datasheet "Alternate function mapping" table (AF number per pin), and that no pin is used twice. Check pins reserved by the board (SWD `PA13`/`PA14`, boot pins, crystal pins, on-board peripherals per the board user manual).
- **Clocks**: check SYSCLK, HCLK, APB1/APB2 (and AHB/APB3 on parts that have them) against the datasheet maximums for the part and its voltage scaling / power mode; check flash wait states (`FLASH_LATENCY`) for the HCLK; USB needs exactly 48 MHz; check PLL input/VCO ranges. CubeMX's clock tab flags out-of-range values in red: report any it shows.

## 5. Regenerate headless, then build

CubeMX command-line mode runs a script:
```
# regen.txt
config load /abs/path/project.ioc
project generate
exit
```
```sh
STM32CubeMX -q regen.txt        # some installs: java -jar STM32CubeMX.jar -q regen.txt
```
Then build with the project's toolchain:
- CMake: `cmake --preset Debug && cmake --build --preset Debug` (CubeMX CMake projects ship `CMakePresets.json`), or `cmake -B build -G Ninja && cmake --build build`.
- CubeIDE headless: `stm32cubeide --launcher.suppressErrors -nosplash -application org.eclipse.cdt.managedbuilder.core.headlessbuild -data /tmp/ws -import . -build <project>/Debug`.
- Makefile: `make -j`.
- Keil/IAR: ask the user to build in their IDE if no CLI is available, and say so.

Diff the generated code: `git diff --stat -- Core/Src Core/Inc Drivers/ *.ld` and confirm only expected files changed (e.g. a new `usart.c`, changes in `main.c` init calls, `stm32xxxx_hal_conf.h` enabling the module). A diff that removes user code is a failure: restore it from git.

## 6. Report memory use

```sh
arm-none-eabi-size build/<project>.elf
```
Flash used = `text` + `data`; RAM used = `data` + `bss` (plus heap/stack reserved in the linker script `_Min_Heap_Size` / `_Min_Stack_Size`). Compare against the `.ld` MEMORY regions (FLASH, RAM, CCMRAM, etc.). Flag over 85%.

Do not flash, change option bytes or readout protection (RDP) without an explicit yes; RDP level 2 is permanent.

## Output

```
MCU: <part>, package <pkg>; CubeMX <ver>; FW package <ver>; toolchain <name>
User code outside USER CODE blocks: <none | file:line — moved to ...>
.ioc diff:
<diff per peripheral>
Pin/clock check: <OK | conflict: ...>
Regenerated files: <list>
Build: <command> — ok/fail
| Region | Used | Size | % |
|---|---|---|---|
| FLASH | | | |
| RAM | | | |
```
