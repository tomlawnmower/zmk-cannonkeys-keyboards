# Intermittent Key Repeats Investigation

## Symptom

- In both **wired (USB)** and **wireless (BLE)** modes, a key intermittently behaves as if held down after being physically released (e.g., typing `"what"` outputs `"whatttttttttt"`).
- Repeats occur across different letters (not tied to a single physical switch/socket).
- Occurs **only** with firmware built from this repository (`zmk-cannonkeys-keyboards`).
- **Never** occurs with firmware built from [`tomlawnmower/zmk-config`](https://github.com/tomlawnmower/zmk-config).

---

## What Was Ruled Out

Diffing `awkannan/zmk@develop` against `zmkfirmware/zmk@v0.2` and comparing every `bakeneko60_go` board file between the two repos shows the underlying firmware engine is nearly identical:

- **Same Zephyr version** (`v3.5.0+zmk-fixes`) and the same `kscan`, debounce, HID, USB, and BLE core (`awkannan/zmk@develop` is only 11 commits ahead of `v0.2`, mostly split-keyboard refactors and unused sleep/LED hooks).
- **Same hardware definitions** (`kscan0` pins/matrix, `pinctrl`, `Kconfig*`, `spi3`, `vbatt`, and `ext-power` are identical).
- **Extra modules inactive**: `zmk-smart-rgbled-widget` and `zmk-gpio-behavior` in `config/west.yml` are not enabled for `bakeneko60_go`.

---

## Remaining Runtime Differences (Ranked by Likelihood)

### 1. `CONFIG_ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE=y` (Strong suspect)

Enabled in `boards/arm/bakeneko60_go/bakeneko60_go_defconfig`; **off** in `tomlawnmower/zmk-config`.

In ZMK's `rgb_underglow.c`:
- Every 30 seconds of idle and every resume calls `zmk_rgb_underglow_off()` / `zmk_rgb_underglow_on()` (even if RGB is already off).
- Each call toggles `EXT_POWER` (`P1.09`) **and** calls `zmk_rgb_underglow_save_state()`, scheduling a synchronous NVS flash write (`settings_save_one`) **60 seconds later** on the **Zephyr system workqueue**—the same workqueue that processes `kscan` matrix scans and key events, right while actively typing.
- Because the saved struct includes `animation_step` (incrementing every 50 ms on the default swirl effect), the payload changes every time, forcing repeated NVS flash writes and periodic NVS page erases (~85 ms CPU stall on nRF52840).

### 2. ZMK Studio (`CONFIG_ZMK_STUDIO=y` + `studio-rpc-usb-uart`) (Strong suspect)

Enabled in `build.yaml`; **off** in `tomlawnmower/zmk-config`.

Enabling Studio changes several active runtime subsystems in both wired and wireless modes:
- Adds the Studio RPC thread (4 KB stack) and NVS-backed dynamic keymap storage (`CONFIG_ZMK_KEYMAP_SETTINGS_STORAGE=y`).
- Enables interrupt-driven USB CDC ACM (`CONFIG_USB_CDC_ACM=y`, `CONFIG_UART_INTERRUPT_DRIVEN=y`) via `studio-rpc-usb-uart`.
- Enables BLE GATT RPC transport (`CONFIG_BT_CONN_TX_MAX=64`, `CONFIG_BT_USER_DATA_LEN_UPDATE=y`).

### 3. `combo_bt` in the Keymap (Lower likelihood)

Present in `boards/arm/bakeneko60_go/bakeneko60_go.keymap`; removed in `tomlawnmower/zmk-config`. It only watches positions `61` and `62`, so it should not intercept normal letter keys, though `awkannan/zmk@develop` is missing two later upstream combo cleanup fixes (`#2928`, `#3514`).

---

## Suggested Isolation / A/B Test Plan

1. **Disable `CONFIG_ZMK_RGB_UNDERGLOW_AUTO_OFF_IDLE=y`** in `boards/arm/bakeneko60_go/bakeneko60_go_defconfig` (while keeping ZMK Studio enabled) to test whether idle RGB auto-off / NVS flash writes are the trigger.
2. **Add a second non-Studio build** (`bakeneko60_go` without `studio-rpc-usb-uart` / `CONFIG_ZMK_STUDIO=y`) in `build.yaml` to A/B test whether ZMK Studio is the trigger.
3. **Optionally switch `config/west.yml`** from `awkannan/zmk@develop` (March 2025) to official `zmkfirmware/zmk` `v0.3.0` (August 2025), since `bakeneko60_go` does not use any custom `awkannan/zmk` fork features.

### Diagnostic Question

- When a glitch occurs (`whatttttttttt`), does it **stop on its own** after a brief burst (suggesting a momentary stall/hiccup), or **keep repeating indefinitely** until another key is pressed (suggesting a dropped key-release event)?
