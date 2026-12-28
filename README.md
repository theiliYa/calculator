# Calculator

A basic calculator built with plain HTML, CSS and JavaScript.

![Preview of the Calculator app](./preview.png)

**Live demo:** [theiliya.github.io/calculator](https://theiliya.github.io/calculator/)

## Features

- Addition, subtraction, multiplication and division
- Decimal numbers and percent
- Toggle the sign of the current number with `±`
- Negative results and negative operands
- Chained calculations (for example `2 + 3 × 4` works left to right, like a pocket calculator)
- Clear (`AC`), delete last digit (`⌫`) and `%`
- Shows `Error` on division by zero
- Click the result to copy it (also works with `Enter` or `Space` when the display is focused)
- Full keyboard support: digits, `.`, `+ - * /`, `Enter` or `=`, `Backspace`, `Esc` or `C`, `%`
- Rounds floating point noise (for example `0.1 + 0.2` shows `0.3`)

## Run it

Open `index.html` in any modern browser. There is nothing to install.

## What I practiced

- Keeping state in variables (`current`, `previous`, `operator`)
- Separating calculator logic from DOM updates
- Event delegation for buttons and `keydown` events for the keyboard
- Handling edge cases like division by zero and repeated operators

## License

MIT
