# RK R65 ISO — QMK keymap

QMK + VIA firmware for the Royal Kludge R65 (ISO), with a keymap tuned for gaming and
home-row navigation.

Based on [NieblaDev/R65-ISO-VIA](https://github.com/NieblaDev/R65-ISO-VIA), which builds on the work of
[sdk66](https://github.com/sdk66), [irfanjmdn](https://github.com/irfanjmdn) and
[iamdanielv](https://github.com/iamdanielv).

## Keymaps

| Keymap | Description |
|---|---|
| `iso` | Gaming / QoL layout (described below) |
| `iso_original` | Untouched keymap from NieblaDev, kept for reference and rollback |

## `iso` layout

### Base layer

```
`    1 2 3 4 5 6 7 8 9 0 - =  Bksp   Mute
Tab  Q W E R T Y U I O P [ ]  Enter  Del
Caps A S D F G H J K L ; ' #         PgUp
Shft < Z X C V B N M , . /  Shft Up  PgDn
Ctrl Win Alt     Space      AltGr Fn  ← ↓ →
```

- **Top-left key** sends `KC_GRV` (`|` on a Latin American OS layout). `Fn` + it sends `Esc`.
- **Caps Lock**: tap = `Esc`, hold = `NAV` layer. Caps Lock itself is on `Fn` + `Caps`.
- **Knob**: volume.

### NAV layer (hold Caps)

| Keys | Output |
|---|---|
| `1` … `=` | `F1` … `F12` |
| `H` `J` `K` `L` | `←` `↓` `↑` `→` |
| `Y` `U` `I` `O` | `Home` `PgDn` `PgUp` `End` |
| `Bksp` | `Del` |

`HOLD_ON_OTHER_KEY_PRESS` is enabled, so `Caps` + another key activates the layer immediately
(no tapping-term delay). This keeps `Caps` + `1`–`5` reliable for in-game camera keys.

### Fn layer (hold Fn)

| Keys | Output |
|---|---|
| Top-left | `Esc` |
| `1` … `=` | `F1` … `F12` |
| `Caps` | Caps Lock |
| `Bksp` | RGB on/off |
| `Del` | Insert |
| `[` / `]` | Home / Scroll Lock |
| `'` | Print Screen |
| `#` | RGB mode |
| `PgUp` / `PgDn` | Pause / End |
| `B` | NKRO toggle |
| `,` | RGB hue + |
| `Up` / `Down` | RGB brightness + / − |
| `Left` / `Right` | RGB speed − / + |
| `Win` | Windows key lock |
| `Space` | **Clear EEPROM** |
| Knob | RGB hue |
| `Right Shift` + top-left | Bootloader |

## Build

Clone this repository into your QMK tree as `keyboards/rk`:

```sh
git clone git@github.com:ricardoprato/rk-r65-qmk.git qmk_firmware/keyboards/rk
qmk compile -kb rk/r65 -km iso
```

## Flash

The R65 uses a WB32FQ95 MCU with the `wb32-dfu` bootloader.

```sh
qmk flash -kb rk/r65 -km iso
```

`qmk flash` waits until the bootloader appears, so you can start it first and then put the
keyboard into bootloader mode with **Fn + Right Shift + top-left key** — no need to type
anything while the keyboard is offline. Other ways to enter the bootloader:

- Hold the top-left key while plugging in the USB cable (also clears persistent settings).
- Hold the reset switch on the bottom of the PCB while plugging in the USB cable.

If the keyboard still behaves like a previous layout after flashing, VIA may be serving a keymap
stored in EEPROM: press **Fn + Space** to clear it.

## License

GPL-2.0-or-later, same as the upstream sources. See [LICENSE](LICENSE).
