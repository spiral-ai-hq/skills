---
name: nrf-connect-sdk
description: Builds and ships firmware on Nordic's nRF Connect SDK (Zephyr based) - reads west.yml, prj.conf, overlays, sysbuild.conf and pm_static.yml, uses sysbuild for MCUboot and network-core images, checks partitions against flash and the MCUboot slot layout, reviews BLE connection, MTU and bonding settings, and produces signed DFU images without exposing keys. Use when the user asks about "nRF Connect SDK", "NCS", "west build", "sysbuild", "MCUboot DFU", "nRF52/nRF53/nRF54 firmware" or "pm_static.yml".
---

# nRF Connect SDK

Use this for firmware on Nordic SoCs (nRF52, nRF53, nRF54, nRF91 series) built with the nRF Connect SDK (NCS), which is based on Zephyr.

## 1. Read the project

Read and print:
- NCS version: the `sdk-nrf` revision in the workspace `west.yml` (or `west list nrf`), and `west --version`. Use the NCS documentation for that version (docs.nordicsemi.com); Kconfig names and the partition system change between versions (e.g. NCS 2.7 made sysbuild the default build system and moved board names to Zephyr's hardware model v2, e.g. `nrf52840dk/nrf52840`, `nrf5340dk/nrf5340/cpuapp`).
- Board target from the build command, `CMakePresets.json`, or `.vscode` settings.
- `prj.conf`, board-specific `boards/<board>.conf` and `boards/<board>.overlay` (devicetree overlays), `app.overlay`.
- `sysbuild.conf` and `sysbuild/` (per-image config, e.g. `sysbuild/mcuboot/prj.conf`, `sysbuild/mcuboot.conf`).
- `pm_static.yml` (Partition Manager static layout) if present; or devicetree partitions if the project does not use Partition Manager.

## 2. Sysbuild and which config feeds which image

Build multi-image with sysbuild:
```sh
west build -b nrf5340dk/nrf5340/cpuapp --sysbuild -p always .
```
(`-p always` = pristine build; use after changing sysbuild or partition config.)

Explain the mapping to the user:

| File | Feeds |
|---|---|
| `prj.conf`, `boards/*.conf`, `*.overlay` | the application image |
| `sysbuild.conf` (`SB_CONFIG_*`) | sysbuild itself: which images exist (e.g. `SB_CONFIG_BOOTLOADER_MCUBOOT=y`, network-core image selection on nRF5340) |
| `sysbuild/mcuboot.conf` or `sysbuild/mcuboot/prj.conf` | MCUboot |
| `sysbuild/<image>.conf` / `sysbuild/<image>/` | other images (e.g. the network core's `ipc_radio` / `hci_ipc` on nRF5340) |
| `pm_static.yml` | Partition Manager layout for all images |

Generated per-image Kconfig is in `build/<image>/zephyr/.config`: check there that an option really took effect.

## 3. Partitions

- After a build, read `build/partitions.yml` (Partition Manager output) or run `west build -t partition_manager_report`.
- Check: all partitions fit the flash size (internal, plus external flash if `mcuboot_secondary` is on QSPI/SPI); `mcuboot_primary` and `mcuboot_secondary` are the same size; the app fits its slot with headroom; MCUboot pad and trailer are accounted for; settings/NVS storage partition present if `CONFIG_SETTINGS` / bonding is used.
- For products that will receive updates, pin the layout in `pm_static.yml` (copy from `build/partitions.yml`) so it cannot shift between builds.
- Never move or resize a partition on a shipped product without a migration note: a device in the field keeps its bootloader and layout; a layout change can brick updates or erase bonds and settings.

## 4. BLE settings review

Ask the use case (sensor sending small packets every few seconds, high-throughput transfer, audio, low-latency HID), then check:

- Connection parameters: preferred interval (`CONFIG_BT_PERIPHERAL_PREF_MIN_INT` / `MAX_INT`, units of 1.25 ms), latency, supervision timeout; or `bt_conn_le_param_update()` at runtime.
- Throughput: `CONFIG_BT_L2CAP_TX_MTU`, `CONFIG_BT_BUF_ACL_RX_SIZE`, `CONFIG_BT_BUF_ACL_TX_SIZE`, data length extension (`CONFIG_BT_CTLR_DATA_LENGTH_MAX`), 2M PHY (`CONFIG_BT_USER_PHY_UPDATE`), and an MTU exchange (`bt_gatt_exchange_mtu`).
- Bonding and security: `CONFIG_BT_SMP=y`, `CONFIG_BT_SETTINGS=y` with `CONFIG_SETTINGS=y` and a storage backend (NVS/ZMS) to keep bonds across resets, `CONFIG_BT_MAX_PAIRED`, `CONFIG_BT_MAX_CONN`; pairing method matches the device's I/O (Just Works vs passkey); security level required on sensitive characteristics.
- Power: advertising interval, `CONFIG_PM`, disabling unused peripherals and logging (`CONFIG_LOG=n`, `CONFIG_SERIAL=n`) in release builds.

List each Kconfig option changed with old and new value.

## 5. Build report

```sh
west build -b <board> --sysbuild
west build -t rom_report        # per-symbol flash use for the app image
west build -t ram_report
```
Report each image's flash and RAM use (printed at the end of each image's link step: "Memory region Used Size Region Size %age Used") and the partition table from `build/partitions.yml`.

## 6. DFU

- MCUboot signs images during the build when `SB_CONFIG_BOOTLOADER_MCUBOOT=y`. The signing key is set by `SB_CONFIG_BOOT_SIGNATURE_KEY_FILE` (and type `SB_CONFIG_BOOT_SIGNATURE_TYPE_*`). If unset, a **default development key** from the MCUboot repo is used: say so plainly — those images are not secure and production needs the team's own key.
- Update artifacts: `build/dfu_application.zip` (for nRF Connect Device Manager / mcumgr) and signed binaries such as `build/<app>/zephyr/zephyr.signed.bin`.
- Never print, copy into the repo or commit private keys (`*.pem`); reference the key by path or CI secret.
- Test DFU on a dev kit: mcumgr over BLE (nRF Connect Device Manager app) or serial (`mcumgr --conntype serial --connstring dev=/dev/ttyACM0,baud=115200 image upload dfu_application.zip` with the `mcumgr` CLI, or `smpmgr`).
- Flash only when the user asks: `west flash` (uses nrfutil / nrfjprog depending on version). Never `--recover` or erase on a device without an explicit yes; it wipes bonds and settings.

## Output

```
NCS <version>, board <target>, images: <app, mcuboot, ipc_radio...>
| Image | Flash used / size | RAM used / size | Config sources |
|---|---|---|---|
Partitions (build/partitions.yml):
| Name | Address | Size | Region |
|---|---|---|---|
Kconfig changes: <OPTION old → new (image)>
BLE review: <use case — settings — findings>
DFU: signing key <custom path | DEFAULT DEV KEY — not for production>; artifact <path>
Dev-kit DFU test steps:
1. Flash v1 with `west flash`; 2. bump version; 3. build; 4. upload dfu_application.zip via Device Manager; 5. confirm swap and image confirmation; 6. reboot and check version.
```
