# Scientific Calculator Pro

A responsive, browser-based scientific calculator made with HTML, CSS, and vanilla JavaScript. No dependencies or build tools are required.

## Features

### Mathematics
- Addition, subtraction, multiplication, division, modulo, percentages
- Parentheses, implicit multiplication, powers, square roots, reciprocal
- Factorial, absolute value, floor, ceiling, rounding
- Trigonometric functions: sin, cos, tan and inverse trig
- Hyperbolic functions: sinh, cosh, tanh
- Natural and common logarithms, powers of 10 and e
- Constants π, e, previous answer (Ans), random values
- Combinations (nCr) and permutations (nPr)

### Calculator tools
- Degree/radian angle mode
- Memory: MC, MR, MS, M+, M−
- Calculation history (tap an entry to reuse it)
- Undo and redo expression editing
- Automatic, fixed-decimal, and scientific number formats
- Configurable decimal precision
- Copy result, keyboard support, dark/light theme

## Run
Open `index.html` in a modern browser. No installation is needed.

## Keyboard
Numbers and decimal point enter digits; `+ - * / ^` enter operators; `Enter` calculates; `Backspace` deletes; `Esc` clears; `p` inserts π.

## GitHub Pages
Upload `index.html` and `README.md` to a repository. In **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

## Notes
- Trigonometric functions use the selected DEG/RAD mode.
- `nCr(n,r)` and `nPr(n,r)` use comma-separated arguments, e.g. `nCr(5,2)`.
- Factorials are supported for integers from 0 through 170.
- The expression parser does not use JavaScript `eval()`.

## License
MIT
