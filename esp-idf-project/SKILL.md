---
name: esp-idf-project
description: Sets up, configures and fixes ESP-IDF firmware projects the way Espressif's documentation does - reads sdkconfig, CMake, component manifest and partition table first, changes Kconfig only via sdkconfig.defaults, checks every GPIO against the chip's strapping, flash/PSRAM, input-only and ADC2/Wi-Fi limits, sizes the partition table for OTA, and reports build size per partition and component. Use when the user asks about an "ESP32 project", "ESP-IDF build error", "idf.py", "partition table", "sdkconfig" or "which GPIO can I use on ESP32".
---

# ESP-IDF project

Use this for firmware built with Espressif's ESP-IDF (`idf.py`), on ESP32, ESP32-S2/S3, ESP32-C2/C3/C5/C6, ESP32-H2 or ESP32-P4. Arduino-ESP32 and PlatformIO projects differ; ask if the project is not a plain ESP-IDF project.

## 1. Read before changing anything

Read and summarize:
- `sdkconfig` (current resolved config), `sdkconfig.defaults` and any `sdkconfig.defaults.<target>`.
- Top-level `CMakeLists.txt` (`project()`), `main/CMakeLists.txt` (`idf_component_register`), `components/`.
- `main/idf_component.yml` (Component Manager dependencies) and `dependencies.lock`.
- `partitions.csv` (or the built-in table chosen by `CONFIG_PARTITION_TABLE_*`).

Print the target and IDF version: `CONFIG_IDF_TARGET` in `sdkconfig` (or `idf.py set-target` history), and `idf.py --version`. Use the ESP-IDF Programming Guide **for that version and chip** (docs.espressif.com/projects/esp-idf/en/<version>/<target>/); APIs differ between v4.4, v5.x and later (e.g. the legacy ADC and I2C drivers were replaced by `esp_adc/adc_oneshot.h` and `driver/i2c_master.h` in v5.x).

## 2. Kconfig changes

- Never hand-edit `sdkconfig`. Put options in `sdkconfig.defaults` (or `sdkconfig.defaults.<target>`), then regenerate: delete `sdkconfig` (after the user agrees) or run `idf.py reconfigure`. Interactive alternative: `idf.py menuconfig` (tell the user which menu path).
- `idf.py save-defconfig` writes a minimal `sdkconfig.defaults` from the current config.
- List every option changed with old and new value, e.g. `CONFIG_ESPTOOLPY_FLASHSIZE_4MB y → CONFIG_ESPTOOLPY_FLASHSIZE_8MB y`.

## 3. GPIO check (before writing driver code)

For each pin the code uses, check the target's datasheet / Programming Guide "GPIO & RTC GPIO" page. Common ESP32 (original) rules:

| Constraint | Pins (ESP32) |
|---|---|
| Strapping (boot mode / voltage; avoid or keep default level at reset) | GPIO0, 2, 5, 12 (MTDI, flash voltage), 15 |
| Connected to SPI flash/PSRAM on most modules (do not use) | GPIO6–11; GPIO16–17 on modules with PSRAM (WROVER) |
| Input only, no pull-ups | GPIO34–39 |
| ADC2 (unusable while Wi-Fi is on) | GPIO0, 2, 4, 12–15, 25–27 |
| UART0 console | GPIO1 (TX), GPIO3 (RX) |

Other chips have different tables (e.g. ESP32-S3 strapping GPIO0, 3, 45, 46 and octal-PSRAM modules use GPIO35–37; ESP32-C3 strapping GPIO2, 8, 9 and USB-JTAG on GPIO18/19). Check the exact module datasheet (WROOM/WROVER/MINI variants reserve different pins). Stop and report any conflict before writing code.

## 4. Partition table

- Sizes and offsets in hex; total must fit `CONFIG_ESPTOOLPY_FLASHSIZE`.
- With OTA: `otadata` (0x2000, type `data`, subtype `ota`) plus two app slots `ota_0` and `ota_1` of equal size, each larger than the app with headroom; a `factory` slot is optional.
- `nvs` at least 0x4000 (commonly 0x6000); `phy_init` if used; add `nvs_keys` when NVS encryption is on.
- App partitions must be 64 KB (0x10000) aligned.
- Set `CONFIG_PARTITION_TABLE_CUSTOM=y` and `CONFIG_PARTITION_TABLE_CUSTOM_FILENAME="partitions.csv"`; also check `CONFIG_PARTITION_TABLE_OFFSET` (default 0x8000; larger bootloaders, e.g. with secure boot, may need it moved).
- Report a free-space line: flash size minus end of last partition.
- Changing partitions on devices in the field cannot be done by a normal OTA; say so if the product has shipped.

## 5. Build and size

```sh
idf.py set-target esp32s3      # only if the target changes; this resets sdkconfig
idf.py build
idf.py size                    # summary: flash code/data, DIRAM, IRAM
idf.py size-components         # per-component (archive) sizes
idf.py size-files              # per-object, if needed
```
Report the app binary size against its partition (the build prints "app partition ... free" too), and the top 5 components by total size.

Flash and monitor only when the user asks: `idf.py -p <PORT> flash monitor` (exit monitor with Ctrl+]).

## 6. Dangerous commands: explicit yes required

Never run without an explicit yes from the user: `idf.py erase-flash`, `esptool.py erase_flash`, any `espefuse.py` command (`burn_efuse`, `burn_key`, `burn_bit`, write-protect), enabling Secure Boot or Flash Encryption (`CONFIG_SECURE_BOOT`, `CONFIG_SECURE_FLASH_ENC_ENABLED`), or `idf.py encrypted-flash`. eFuse writes and release-mode flash encryption are permanent.

## Output

```
Target: <chip>, ESP-IDF <version>, module: <if known>
| File | Change |
|---|---|
Kconfig deltas: <CONFIG_X old → new>
Pin check: <pin — function — OK / CONFLICT (reason)>
Partitions: <name type subtype offset size>; free: 0x<n>
Build: idf.py build — ok/fail; app <size> of partition <size> (<%> used)
Top components: <name — size> x5
```
