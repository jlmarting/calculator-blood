# calculator

A desktop calculator in [Blood](https://github.com/anomalyco/blood): four operations, decimals,
sign flip, percent, keyboard and mouse. Two front ends over one model: a terminal UI (`pkg/tui`,
no native dependencies) and an optional native window (`pkg/ui`, GPU).

```
$ blood run                    # the terminal UI, with toolchain 0.0.26
$ blood test                   # 31 tests: arithmetic, keyboard, layout, press flash, native view
$ blood build --release -o calculator
$ blood build calculator.native.main -o calculator-native   # the native window (see below)
```

Keys: `0-9 . + - * /`, `Enter` or `=` for the result, `Esc` for AC, `Backspace`, `%`, and `q`
to quit the terminal build. Every key also responds to a mouse click.

## How it is put together

- `calc.blood` — pure state machine with no `needs`: fixed-point integers scaled by 10^6 (no
  floating point in the state), a pending operation, the entry in progress and an error flag.
  Neither view performs arithmetic.
- `main.blood` — the TUI window: right-aligned display, a 4×5 grid of cells with `on_click`,
  and `on_key`, which turns key presses into the same messages the mouse produces.
- `native.blood` — the native window: the same grid and palette with `ui.button_box`, keyboard
  shortcuts (`v.key`) and the press flash driven by `cmds.after(140 ms, .FlashEnd)` instead of a
  wall clock.
- `calc_tests.blood` / `main_tests.blood` / `native_tests.blood` — 16 arithmetic cases (division
  by zero, chained `2+3×4=20`, decimals, AC/C, backspace, ±, %, the pending expression), 8 TUI
  cases (keyboard, keypad, press flash, quitting, byte decoding) and 7 native cases (the same
  sums through `apply`, the flash timer, a click through the view tree and `2+3 Enter` typed as
  shortcuts in `ui.Scene`, with no window).

The code is commented for reading: every function in `calc.blood` documents its contract and
invariants (scale, limits, evaluation order), and both views explain why the window never
computes, why the keypad uses boxes instead of buttons, and how input is translated.

The manifest pulls `tui` with `caps: [.Env]`, `allow_ffi` and the `terminal` grant, plus
`ffi: Ffi {}` because the terminal host uses C from the runtime itself (the package ships no C
sources of its own). The optional `ui` dependency is what adds the native window.

## The native window

`pkg/ui` includes native C, so the dependency declares `allow_ffi` and the
`blood_ui_live_relayout_cb` callback (it lets the window redraw while you drag its edge). The
package needs Blood `0.0.24` or newer: earlier releases could not link `ui` as an external
dependency on Linux, because the compiler builds external package C with `-fno-gnu-inline-asm`
while `pkg/ui` declared its optional libraries with GNU asm (issue
[#229](https://github.com/anomalyco/blood/issues/229), fixed by
[#6534](https://github.com/anomalyco/blood/pull/6534)).

On Linux the native build also needs Clang 19 or newer, a Vulkan driver, `wgpu-native` v29, and
the development packages for Wayland, XCB, xkbcommon, FreeType, HarfBuzz and Fontconfig. Point
`BLOOD_CC` at a small wrapper so Clang sees the `wgpu-native` prefix (Blood clears `CPATH`):

```sh
#!/bin/sh
# ~/.local/bin/ui-cc
exec clang-19 -DUI_LINUX_HAS_WGPU=1 \
    -I"$HOME/.local/include" -L"$HOME/.local/lib" -Wl,-rpath,"$HOME/.local/lib" "$@"
```

```sh
BLOOD_CC="$HOME/.local/bin/ui-cc" blood build calculator.native.main -o calculator-native
./calculator-native
```

Without the renderer the native build still compiles for headless tests, and `ui.run` returns
`2` instead of opening a window. The terminal build needs none of this: it runs wherever a
terminal does, which is why it stays the default entry.
