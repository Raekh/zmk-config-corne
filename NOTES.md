# Notes

## ZMK Studio trial

Studio is enabled on the central/left Corne build. To unlock configuration changes,
first enter the Mouse layer: hold the Base layer's `&lt 3 SPACE` key and press the
leftmost thumb key in Media (the Mouse toggle); then press the top-left key in Mouse
(`&studio_unlock`). Connect Studio over the USB serial interface provided by the
`studio-rpc-usb-uart` snippet. The right/peripheral build remains unchanged.

## Build: ZMK pinned to v0.3

ZMK `main` moved to Zephyr 4.1, which broke the build with `Invalid BOARD` for
`nice_nano_v2`. ZMK is now pinned to `v0.3` in `config/west.yml` and
`.github/workflows/build.yml`.

Upgrading to Zephyr 4.1 later would need two things:
- Rename the board in `build.yaml` from `nice_nano_v2` to `nice_nano//zmk`
  (all entries, including `settings_reset`).
  See https://zmk.dev/blog/2025/12/09/zephyr-4-1
- Port `nice-view-mod` to LVGL 9. It uses LVGL 8 APIs that were removed
  (`lv_canvas_draw_rect`, `LV_IMG_CF_TRUE_COLOR`, `lv_draw_img_dsc_init`).

## Unicode accents

The `Unicode (L)` layer uses the `zmk-unicode` module from `config/west.yml`
and sends Unicode code points directly with `&uc`. Each accent key emits its
lowercase code point normally and its uppercase counterpart when Shift is held.
The configured default input mode is Linux. The Studio-visible
`UNICODE_MODE_LINUX` and `UNICODE_MODE_WINCOMPOSE` wrappers switch between
Linux Unicode input and Windows WinCompose input while the keyboard is in use.

The host must use the standard US keyboard layout: the module types the input
sequence as US-layout keycodes, so another layout can produce the wrong code
points.

- **Linux:** the default mode enters `Ctrl+Shift+U`, the hexadecimal code
  point, then Space. IBus enables Unicode input broadly across desktop apps;
  without IBus, this mode generally works only in GTK apps.
- **Windows:** install and run [WinCompose](https://github.com/samhocevar/wincompose).
  Its default Right Alt compose key is used by the WinCompose mode.

These bindings send direct code points; they are not general dead-key
composition and do not provide arbitrary accent-plus-letter composition.
