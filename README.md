# calculator

A desktop calculator in [Blood](https://github.com/anomalyco/blood): four operations, decimals,
sign flip, percent, keyboard and mouse. The interface is a terminal UI (`pkg/tui`) with no
native dependencies.

```
$ blood run            # with toolchain 0.0.22
$ blood test           # 24 tests: arithmetic, keyboard, layout and press flash
$ blood build --release -o calculator
```

Keys: `0-9 . + - * /`, `Enter` or `=` for the result, `Esc` for AC, `Backspace`, `%`, and `q`
to quit. Every key also responds to a mouse click.

## How it is put together

- `calc.blood` — pure state machine with no `needs`: fixed-point integers scaled by 10^6 (no
  floating point in the state), a pending operation, the entry in progress and an error flag.
  The UI performs no arithmetic.
- `main.blood` — the TUI window: right-aligned display, a 4×5 grid of cells with `on_click`,
  and `on_key`, which turns key presses into the same messages the mouse produces.
- `calc_tests.blood` / `main_tests.blood` — 16 arithmetic cases (division by zero, chained
  `2+3×4=20`, decimals, AC/C, backspace, ±, %, the pending expression) and 8 interface cases
  (keyboard, keypad, press flash, quitting, byte decoding).

The code is commented for reading: every function in `calc.blood` documents its contract and
invariants (scale, limits, evaluation order), and `main.blood` explains why the window never
computes, why it uses boxes instead of buttons, and how keyboard input is translated.

The manifest pulls `tui` with `caps: [.Env]`, `allow_ffi` and the `terminal` grant, plus
`ffi: Ffi {}` because the terminal host uses C from the runtime itself (the package ships no C
sources of its own).

## Why a TUI and not a native window

The natural route was `pkg/ui` (`ui.app.run`). Today it cannot be consumed as an external
dependency on Linux: the compiler builds external package C with `-fno-gnu-inline-asm`, and
`pkg/ui/linux/ui_linux.h` declares its optional libraries with GNU asm (`.deplibs`), so linking
fails. Reproduced with `0.0.22` and with `0.0.19`; public follow-up at
https://github.com/anomalyco/blood/issues/229.

## Workshop

A single-file, offline workshop for developers arriving from C# walks through how this
calculator was built — one difference per step, with the C# reflex, the Blood reality, the
exact compiler message it triggers, and what the difference buys a developer and an agent:
[docs/workshop-from-csharp.html](docs/workshop-from-csharp.html) (open it in a browser; no
network needed). Also available in Spanish: [docs/workshop-from-csharp-es.html](docs/workshop-from-csharp-es.html).
