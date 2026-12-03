# WardriveESP for the M5Stack Cardputer ADV and LilyGO T-Embed CC1101

A community port of RocketGod's [WardriveESP](https://rocketgod.dev/WardriveESP/) 1.7.12 (MIT),
adding screen support for two ESP32-S3 boards the stock firmware doesn't cover:

- **M5Stack Cardputer ADV** — 1.14" 240x135 ST7789V2, landscape.
- **LilyGO T-Embed CC1101** — 1.9" 170x320 ST7789, portrait.

One build covers both: the firmware detects the board at boot (Cardputer ADV by its TCA8418
keyboard on I2C 8/9, T-Embed by its BQ25896 charger on I2C 8/18). The version stays 1.7.12,
so the Wardrive Go app won't offer an update to stock WardriveESP.

Published on the WardriveESP flasher as community firmware:
https://github.com/RocketGod-git/wardriveesp-community (firmware/wardriveesp-cardputer-adv-tembed-s3)

## Build

Needs ESP-IDF 5.5 (release/v5.5) with the ESP32-S3 toolchain.

```sh
idf.py set-target esp32s3
idf.py build
```

That produces `build/wardrive_bridge.bin`. Make the merged image the flasher expects:

```sh
esptool.py --chip esp32s3 merge_bin -o wardrive-bridge-merged.bin --flash_mode dio --flash_size 4MB \
  0x0 build/bootloader/bootloader.bin \
  0x8000 build/partition_table/partition-table.bin \
  0xe000 build/ota_data_initial.bin \
  0x20000 build/wardrive_bridge.bin
```

Flash it at `0x0`. The full change against stock 1.7.12 is in
`wardriveesp-1.7.12-cardputer-tembed.patch` (4 files).

## v2 — T-Embed power off (1.7.12-adv-tembed.2)

The T-Embed has no power button, so v2 adds a software power off on its encoder
button (GPIO 0): hold the encoder **3 s** and the board drops into deep sleep
(the screen goes dark); press the encoder once to wake it. Wake is a fresh boot,
so the phone must re-link to Wardrive Go afterwards — and if Launcher is
installed it boots into Launcher, which auto-starts the last firmware. Tap still
pages the dashboard and a 1.2 s hold still toggles stealth. The wake uses GPIO 0
itself (verified on hardware: the wake boots the app, not download mode), and
before sleeping the panel is put to sleep (SLPIN) so it draws ~5 µA instead of
~0.5 mA. The Cardputer ADV is unaffected: it never starts the button task, so
the new code is dormant in its binary. The full change against stock 1.7.12 is
in `wardriveesp-1.7.12-adv-tembed-v2.patch` (4 files, supersedes the v1 patch).

## What changed (against stock 1.7.12)

- `main/lcd.c` / `main/lcd.h` — `INIT_CARD_ADV` (ST7789, MADCTL 0x68 = MV+MX+RGB, TFT_eSPI
  rotation 1), `PINS_CARD_ADV` (MOSI 35, SCLK 36, CS 37, DC 34, RST 33, BL 38),
  `PINS_TEMBED` (MOSI 9, SCLK 11, CS 41, DC 16, BL 21, no reset), `CARD_ADV` (240x135,
  offsets 40/53) and `TEMBED` (170x320, offset 35) panels, `lcd_probe_cardputer()` /
  `lcd_probe_tembed()` (the T-Embed probe holds the CC1101 CS 12 and microSD CS 13 high, since
  they share the panel's bus), and `render()` now sends the last partial strip (135 rows is
  not a multiple of the 8-row strip). `power_off_gpio()` (v2) generalises the deep-sleep
  power off to the GPIO that triggered it, with a 3 s hold on the next button; the T-Embed's
  encoder (GPIO 0) is its power off and its wake, and the panel is put to sleep (SLPIN)
  before sleeping — see the v2 section above.
- `main/lcd_draw.c` — `mini_dashboard` positions the status dot, right-aligned text and the
  activity bars from the panel width, so the 240-wide Cardputer fills its screen; identical
  output at 128 wide, so the Marauder Mini is unchanged.
- `main/wardrive_bridge.c` — `BOARD_CARDPUTER_ADV` / `BOARD_TEMBED_CC1101` in the board table
  and the S3 pickable list, I2C fingerprints `cardputer_probe()` (TCA8418 0x34 on 8/9) and
  `tembed_probe()` (BQ25896 0x6B / BQ27220 0x55 on 8/18), wiring in `board_init()` /
  `board_detect()` / `lcd_start()`, and both boards in the `newer` list in `board_caps_set()`
  so the app treats them as first-party. The T-Embed's encoder button (GPIO 0) pages the
  dashboard; the Cardputer's keyboard isn't wired up, so it stays on the dashboard page.

Two details worth knowing if you build on this:

- The I2C fingerprint probes live *outside* the `#if CONFIG_IDF_TARGET_ESP32C5` block that
  holds the stock `i2c_pulled_up` helper — that helper isn't compiled for S3, so the probes
  use their own `i2c_lines_pulled_up()`.
- The landscape rotation is done by the controller's MADCTL MV bit, not by transposing data:
  the window is set in the framebuffer's own coordinates and the strip is sent row-major,
  exactly as TFT_eSPI does for this panel (rotation 1, MADCTL 0x68, offsets 40/53).

## License

MIT, as in the upstream LICENSE. WardriveESP is Copyright 2026 RocketGod; this port is a
modification of it, shared under the same license.
