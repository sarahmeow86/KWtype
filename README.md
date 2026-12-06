# KWtype

A command-line tool that types text on KDE Plasma Wayland, like `wtype` or `xdotool type`.

KWtype uses a privileged Wayland protocol that only KWin implements ([Fake Input](https://wayland.app/protocols/kde-fake-input)). The generic virtual-keyboard protocol used by `wtype` is not available on KWin, so KWtype is the way to send synthetic key presses there. It is used, for example, by speech-to-text tools such as [Handy](https://github.com/cjpais/Handy), password managers and automation scripts.

## About this fork

This is a maintained fork of [Sporif/KWtype](https://github.com/Sporif/KWtype), which has had no activity since April 2026. It collects the fixes that were left open upstream:

- Characters missing from the keymap (for example `È` on an Italian layout, `ê` or `ë`) are typed with Caps Lock or with dead keys, checked against your keymap and compose table, before falling back to CTRL+SHIFT+U. In terminals, that fallback used to delete the current line and type hex digits.
- Shift no longer stays stuck after typing, and fast mixed-case text no longer comes out with inverted case (Sporif/KWtype#8, by Andrew Biz).
- `-s`/`--stdin` reads the text from standard input (Sporif/KWtype#6, by Jason A. Donenfeld).
- The desktop entry no longer sets `NoDisplay=true`, which KWin 6.6 requires to grant the Fake Input interface (Sporif/KWtype#5, by Lex Richer).
- A newline in the text presses Enter.

Issues and pull requests are welcome here. If upstream becomes active again, the changes will be offered there too.

## Requirements

- KDE Plasma on Wayland (KWin)
- C++20 compiler (GCC or Clang)
- Meson and Ninja
- Qt 6 (Core, DBus)
- KWayland
- libxkbcommon

## Build and install

```sh
meson setup --buildtype=release build
meson install -C build
```

This installs:

- the `kwtype` binary;
- the `kwtype.desktop` entry, which KWin uses to grant KWtype access to the Fake Input protocol;
- the `kwtype(1)` man page.

KWin only grants the protocol to programs whose desktop entry declares it. If you run KWtype from the build directory without installing it, it can fail with `Failed to authenticate fake input protoccol within timeout`. See [Troubleshooting](#troubleshooting).

## Usage

```
kwtype [options] [text...]
kwtype [options] --stdin
```

KWtype types the text into the window that has keyboard focus, then exits. If you give several arguments, they are typed one after the other with nothing in between. Quote the text, or join the words yourself, if you want the spaces.

| Option | Description |
|---|---|
| `-s`, `--stdin` | Read UTF-8 text from standard input until EOF instead of the command line. It cannot be combined with text arguments. |
| `-d`, `--key-delay <ms>` | Wait this many milliseconds between one character and the next. Default: `0`. |
| `-H`, `--key-hold <ms>` | Hold each key down for this many milliseconds before releasing it. Default: `2`. |
| `--no-flush` | Do not flush the Wayland connection after each key event. Faster, but events can be batched or lost on exit; mainly for debugging. |
| `-v`, `--version` | Print the version and exit. |
| `-h`, `--help` | Print the list of options and exit. `--help-all` also lists the generic Qt options. |

Use `--` before the text if it starts with a dash, so it is not read as an option: `kwtype -- "-5 degrees"`.

### Examples

Type a sentence:

```sh
kwtype "Hello, world!"
```

Give yourself time to focus another window first:

```sh
sleep 3; kwtype "This goes into the window I clicked"
```

Type slowly, for applications that drop fast input:

```sh
kwtype --key-delay 20 "One character every 20 ms"
```

Read the text from standard input. The text is read until EOF before typing begins, so it never appears in the process list. This is useful for passwords:

```sh
printf 'Hello, world!\n' | kwtype --stdin
kwtype -s < text.txt
pass show email/work | head -n1 | kwtype --stdin
```

Whitespace is kept as it is, and every newline presses Enter. If you do not want a trailing Enter, strip the newline first, for example with `head -c -1` or `printf '%s'`.

### Use with Handy (speech-to-text)

In Handy, choose **direct** as paste method and **kwtype** as typing tool. Handy then calls `kwtype` with the transcription as an argument.

## How characters are typed

For every character, KWtype looks for the best way to produce it with your current keyboard configuration, in this order:

1. **A key on one of your layouts.** It presses the key with Shift and/or AltGr as needed. If the key is on another configured layout, KWtype switches to it through KWin and back again at the end.
2. **Caps Lock + key.** This is for capital letters that have no key of their own but whose lowercase does, for example `È` from the `è` key on an Italian layout.
3. **Dead key + base key.** For example, `ê` is typed as `^` and then `e`, the same way you would type it by hand. KWtype pauses for about 50 ms before and after each of these sequences: without the pause, some applications (seen in a terminal) occasionally placed the composed character before the letters typed just ahead of it.
4. **CTRL+SHIFT+U followed by the hex code.** This is the last resort. It only works in applications that support this shortcut, mostly GTK applications with IBus. Elsewhere you may see the hex digits instead of the character, and terminals treat CTRL+U as "delete the line".

Steps 2 and 3 are not guesses. Before using either one, KWtype replays the key presses on a copy of your keymap and checks your compose table, and it uses the method only if the result is exactly the wanted character. Caps Lock does not behave the same on every layout: on AZERTY variants it can give digits instead of capitals. Dead keys only work if your compose table loads.

To get the most characters typed directly, add your language's layout next to US in **System Settings → Keyboard → Layouts**. KWtype switches between the configured layouts automatically.

## Exit status

| Code | Meaning |
|---|---|
| `0` | All text was typed. |
| `1` | KWtype could not start typing: KWin's keyboard DBus service is missing, KWin refused the Fake Input protocol, `--stdin` was combined with text arguments, or standard input could not be read. |
| `2` | The text was typed, but at least one character could not be converted to a key. KWtype skipped it and printed a message on standard error. |

## Troubleshooting

**`Failed to authenticate fake input protoccol within timeout`**
KWin did not grant the Fake Input protocol. Check that `kwtype.desktop` is installed (normally in `/usr/share/applications` or `/usr/local/share/applications`) and that its `Exec` line points to the `kwtype` you are running. Since KWin 6.6, the entry must not contain `NoDisplay=true`.

**`Error: org.kde.keyboard DBus service is not available.`**
KWtype is not running inside a Plasma Wayland session, or KWin's keyboard service is not running.

**Hex digits such as `c8` appear instead of a letter, or part of the line disappears.**
The character went to step 4 of [How characters are typed](#how-characters-are-typed). Add a layout that has it, or enable a dead key for its accent. If you use dead keys, check that your compose table loads (see the next item).

**Accented letters such as `ê` or `ë` come out as CTRL+SHIFT+U codes even though your layout has dead keys.**
Your compose table probably fails to load. A common cause is a `~/.XCompose` that includes a file that no longer exists. libxkbcommon then refuses the whole table, and dead keys stop working in every application, not only in KWtype. Fix or remove the broken `include`, and keep `include "%L"` at the top of the file so the system table for your locale is loaded too.

**Letters come out with the wrong case, or Shift stays pressed afterwards.**
This was fixed in this fork. If it still happens, raise `--key-hold` (for example `-H 10`) or add a small `--key-delay`, and please open an issue.

**Characters are missing or in the wrong order in one particular application.**
Some applications cannot keep up with fast synthetic input. Try `--key-delay 10` or more.

## License

MIT, see [LICENSE](LICENSE).
