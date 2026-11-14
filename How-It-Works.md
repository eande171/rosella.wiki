# How It Works

The compiler is written in Rust. `rosella_lib` holds the compiler itself, `rosella_cli` is the `rosella` command, and `rosella_wasm` builds the same library for the browser playground.

## Stages

1. **Lexer** (`syntax/lexer.rs`) turns the text into tokens, each with its line and column. Mistakes such as an unknown character, an unclosed string or a `//` comment are reported here.
2. **Parser** (`syntax/parser.rs`) builds a tree of statements and expressions from the tokens, following the operator order in the [Language Reference](Language-Reference#operator-order).
3. **Checker** (`check/`) walks the tree before anything is written. It checks types, that every variable is declared once before use, that functions return a value where they should, that names are safe in both shells, and the Batch-only rules such as no recursion and no `"` in variables.
4. **Generator** (`codegen/mod.rs`) walks the checked tree again and asks a backend for each piece of output. It keeps only the `with` blocks for the chosen target and joins paths with the right separator.
5. **Backends** (`codegen/bash.rs` and `codegen/batch.rs`) write the actual shell code. Both follow the same `Backend` trait, so every language feature has a Bash and a Batch version side by side.

If any stage finds a mistake, compiling stops and nothing is written.

## Keeping both shells in step

Batch and Bash disagree on a lot, so the generated code does extra work to behave the same way.

### Bash

- Functions are moved to the top of the script, so they can be called before they are defined.
- Parameters are `local` and renamed with a `rosella_f_` prefix, so they cannot clash with script variables.
- Values are always quoted, and `printf` is used instead of `echo`, so text such as `-n` or `*` prints as written.
- The script ends with `exit 0`, so the exit code does not depend on the last command.

### Batch

- Delayed expansion is turned on, so variables are read when a line runs rather than when it is parsed.
- Loops and functions become subroutines called with `call`, which avoids the problems Batch has with variables changing inside a bracketed block.
- `&&`, `||` and `!` are worked out with flag variables, because `if` in Batch has no "and" or "or".
- Text functions such as `length()`, `replace()`, `contains()` and `number()` use small helper routines added to the end of the script only when they are used.
- Special characters such as `%`, `!`, `^`, `&` and `|` are escaped so they print and pass to programs as written.
- `setlocal` keeps the script's variables from leaking into the window that ran it, and the script ends with `exit /b 0`.

## Testing

Every feature has a fixture in `rosella_lib/tests/fixtures`: a Rosella script, the Batch and Bash it should compile to, and the output it should print. CI checks the compiled output on every push, then runs the scripts in Bash on Linux and in both Bash and `cmd` on Windows, and checks that they print the same thing. See [Contributing](Contributing) for how to run them yourself.

## Differences that remain

A few things cannot be made identical, such as how each shell handles numbers past 32 bits or letters outside A to Z. These are listed on [Batch and Bash Differences](Differences).
