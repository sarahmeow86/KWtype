# KWtype

A cli tool that provides virtual keyboard input on KDE Plasma Wayland.

KWtype uses a privileged wayland protocol implemented only by KWin ([Fake Input](https://wayland.app/protocols/kde-fake-input)).

## About this fork

This is a maintained fork of [Sporif/KWtype](https://github.com/Sporif/KWtype), which has had no activity since April 2026. It collects the fixes that were left open upstream:

- Characters missing from the keymap (for example `È` on an Italian layout, `ê` or `ë`) are typed with Caps Lock or with dead keys, checked against your keymap and compose table, before falling back to CTRL+SHIFT+U. In terminals that fallback used to delete the current line and type hex digits.
- Shift no longer stays stuck after typing, and fast mixed-case text no longer comes out with inverted case (Sporif/KWtype#8, by Andrew Biz).
- `-s`/`--stdin` reads the text from standard input (Sporif/KWtype#6, by Jason A. Donenfeld).
- The desktop entry no longer sets `NoDisplay=true`, which KWin 6.6 requires to grant the Fake Input interface (Sporif/KWtype#5, by Lex Richer).

Issues and pull requests are welcome here. If upstream becomes active again, the changes will be offered there too.

## Dependencies

- C++ compiler (GCC/Clang)
- Qt6
- KWayland
- xkbcommon

## Build and Install

```
meson setup --buildtype=release build
meson install -C build
```

## Usage

Run the following command:

```
kwtype <text>
```

Use `-s` or `--stdin` to read UTF-8 text from standard input instead:

```sh
printf 'Hello, world!\n' | kwtype --stdin
kwtype -s < text.txt
```

Input is read until EOF before typing begins. Whitespace and trailing newlines are
preserved. The stdin option cannot be combined with positional text, but can be
used with other options such as `--key-delay` and `--key-hold`.
