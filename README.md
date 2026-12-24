# calculadora-blood

Calculadora de escritorio en [Blood](https://github.com/anomalyco/blood): cuatro operaciones,
decimales, cambio de signo, porcentaje, teclado y ratón. La interfaz es TUI (`pkg/tui`), sin
dependencias nativas.

```
$ blood run            # con el toolchain 0.0.22
$ blood test           # 21 tests: lógica + teclado + rejilla
$ blood build -o calculadora
```

Teclas: `0-9 . + - * /`, `Enter` o `=`, `Esc` (AC), `Backspace`, `%`, y `q` para salir.

## Cómo está montado

El código va comentado para leerse: cada función de `calc.blood` documenta su contrato y sus
invariantes (escala, límites, secuencia de evaluación), y `main.blood` explica por qué la
ventana no calcula, por qué se usan cajas y no botones, y cómo se traduce el teclado.

- `calc.blood` — máquina de estados pura, sin `needs`: enteros fijos con escala 10^6 (nada de
  coma flotante), operación pendiente, entrada en curso y error. La UI no hace aritmética.
- `main.blood` — ventana TUI: display a la derecha, rejilla 4×5 de celdas con `on_click`, y
  `on_key` que traduce pulsaciones a los mismos mensajes que el ratón.
- `calc_tests.blood` / `main_tests.blood` — 15 casos de lógica (división por cero, encadenado
  `2+3×4=20`, decimales, AC/C, ⌫, ±, %) y 6 de interfaz (teclado, rejilla, salida).

El manifiesto trae `tui` con `caps: [.Env]`, `allow_ffi` y el `Grant` de `terminal`, más
`ffi: Ffi {}` porque el host de terminal usa C del propio runtime (0 fuentes C del paquete).

## Por qué TUI y no ventana nativa

El camino natural era `pkg/ui` (`ui.app.run`). Hoy no se puede consumir como dependencia externa
en Linux: el compilador compila el C de paquetes externos con `-fno-gnu-inline-asm`, y
`pkg/ui/linux/ui_linux.h` declara sus bibliotecas opcionales con asm GNU (`.deplibs`), así que el
enlace falla. Reproducido con `0.0.22` y con `0.0.19`; seguimiento público en
https://github.com/anomalyco/blood/issues/229.
