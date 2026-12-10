# AGENTS.md

Guidance for coding agents working in this repository.

## Overview

This repository is a ZMK module and user config repository forked from CannonKeys's ZMK keyboard definitions, customized to build firmware for the **Bakeneko60 Go** (`bakeneko60_go`) keyboard with ZMK Studio enabled.

> **Hardware note (from `readme.md`):**
> - **2024 first-run Bakeneko Go** (6.25u bottom row only) uses `bakeneko60_go`.
> - **2025+ Bakeneko Go** (6.25u and 7u bottom row) uses `ck60_w`.
> Confirm which PCB revision is targeted before modifying board definitions or switching `build.yaml`.

## Repository Structure

- `build.yaml` — GitHub Actions build matrix. Currently builds only `bakeneko60_go` with ZMK Studio (`artifact-name: bakeneko60_go_studio`).
- `.github/workflows/build.yml` — Uses `zmkfirmware/zmk/.github/workflows/build-user-config.yml@v0.3`.
- `config/west.yml` — West manifest referencing `awkannan/zmk` (`develop`), `zmk-gpio-behavior` (`main`), and `zmk-smart-rgbled-widget` (`main`), with `self.path: config`.
- `zephyr/module.yml` — Registers `board_root: .` so Zephyr discovers boards in `boards/`.
- `boards/arm/bakeneko60_go/` — Active target board configuration:
  - `bakeneko60_go.keymap` — Keymap layers, ZMK Studio reserved layers, and combos.
  - `bakeneko60_go.dts` — Devicetree for nRF52840 QIAA, 5x15 `col2row` matrix, matrix transforms, 12-LED WS2812 SPI3 underglow, external power, blue LED, and `vbatt`.
  - `bakeneko60_go-layouts.dtsi` — Physical layouts (`sixty_percent_ansi` and `sixty_percent_ansi_split_bs_rshift`) and `position_map`.
  - `bakeneko60_go-pinctrl.dtsi` — SPI3 MOSI pinctrl (`P0.27`).
  - `bakeneko60_go_defconfig` — Board Kconfig defaults (nRF52840, RGB underglow, `CONFIG_ZMK_SLEEP=y`, `CONFIG_ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE=y`, UF2 output).
  - `bakeneko60_go.conf` — Board config fragment (`CONFIG_ZMK_STUDIO_LOCKING=n`).
  - `bakeneko60_go.zmk.yml`, `bakeneko60_go.yaml`, `Kconfig`, `Kconfig.board`, `Kconfig.defconfig`, `board.cmake`, `README.md`.
- `boards/arm/{cerberus,ck60_w,ck65_w,link,minimi40,photon}/` — Other CannonKeys boards retained from upstream; currently excluded from `build.yaml`.

## `bakeneko60_go` Keymap & Layout Details

- **Default physical layout:** `sixty_percent_ansi_split_bs_rshift` (63 positions, indices `0`–`62`, matching `sixty_percent_ansi_split_bs_rshift_transform` in `bakeneko60_go.dts`).
- **Layers in `bakeneko60_go.keymap`:**
  - `default_layer` (`0`): 60% ANSI with split Backspace (`&kp BSPC &kp BSPC`), split Right Shift (`&kp RSHFT &mo 1`), and `&gresc`.
  - `rgb_layer` (`1`): F-row, navigation cluster, RGB underglow controls (`&rgb_ug ...`), and `&bootloader`.
  - `bluetooth_layer` (`2`): `&bt BT_CLR`, `&bt BT_SEL 0..3`, `&studio_unlock`, and `&sys_reset`.
  - `extra_layer_1` .. `extra_layer_8`: Declared with `status = "reserved";` for ZMK Studio dynamic layers.
- **Combos:** `combo_bt` triggers `&mo 2` on `key-positions = <61 62>` (bottom-right `MO(1)` + `RCTRL`).

## Building & Verification

- **CI builds:** Pushing or triggering `.github/workflows/build.yml` runs the ZMK build workflow against `build.yaml`.
- **Active CI target (`build.yaml`):**
  - Board: `bakeneko60_go`
  - Snippet: `studio-rpc-usb-uart`
  - CMake args: `-DCONFIG_ZMK_STUDIO=y -DCONFIG_ZMK_STUDIO_LOCKING=n`
- **Local West build (requires a initialized Zephyr/ZMK West workspace):**
  ```sh
  west build -p -b bakeneko60_go -S studio-rpc-usb-uart -- -DCONFIG_ZMK_STUDIO=y -DCONFIG_ZMK_STUDIO_LOCKING=n
  ```
  (Or `west build -p -b bakeneko60_go` without ZMK Studio, per `boards/arm/bakeneko60_go/README.md`.)

## Conventions & Editing Guidelines

- Keep `bakeneko60_go.keymap` binding counts (63 keys per layer) aligned with `sixty_percent_ansi_split_bs_rshift_transform` and `bakeneko60_go-layouts.dtsi`. If changing combo `key-positions`, verify indices against the 0–62 transform positions.
- Preserve `extra_layer_1`–`extra_layer_8` (`status = "reserved";`) in `bakeneko60_go.keymap` so ZMK Studio can allocate additional layers.
- Keep `bakeneko60_go.conf` and `build.yaml` Studio flags consistent if changing ZMK Studio or locking behavior.
- Do not edit unrelated boards under `boards/arm/` unless explicitly requested.
- If running local builds inside or adjacent to this directory, do not commit generated `build/` or `.west/` directories.
