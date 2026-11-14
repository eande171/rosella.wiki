# Contributing

## Building

Install [Rust](https://www.rust-lang.org/tools/install), then from the repository:

```
cargo build
cargo run --bin rosella -- compile -i script.rosella
```

The workspace has three crates:

| Crate | Purpose |
|---|---|
| `rosella_lib` | The compiler: lexer, parser, checker and the Batch and Bash backends |
| `rosella_cli` | The `rosella` command |
| `rosella_wasm` | The compiler built for the browser playground |

## Testing

```
cargo test --workspace
```

This runs the unit tests and checks every fixture compiles to exactly its expected Batch and Bash.

Each fixture is a folder in `rosella_lib/tests/fixtures`:

| File | Holds |
|---|---|
| `input.rosella` | The script |
| `expected.sh` | The Bash it should compile to |
| `expected.bat` | The Batch it should compile to |
| `expected.out` | What it should print, followed by `exit` and its exit code |
| `arguments` | Optional, one argument per line |

The scripts are given `Bob Smith` as typed input.

After changing the generated code on purpose, regenerate the expected scripts:

```
UPDATE_FIXTURES=1 cargo test --workspace
```

Then run the scripts and compare what they print:

```
bash rosella_lib/tests/run_fixtures.sh bash
bash rosella_lib/tests/run_fixtures.sh batch
```

The `batch` run needs Windows with Git Bash. Adding `--update` writes a new `expected.out` instead of comparing. Both shells must print the same thing, so check the difference with `git diff` before keeping it.

To add a feature, add a fixture for it, and make sure it passes in both shells.

## Checks

CI runs these on Linux and Windows for every push and pull request, so run them before opening one:

```
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

## Code style

Comments are short Title Case labels of one to three words with no punctuation, used to name a section, such as `// Helper Routines`. Most functions have none.

## The playground

`rosella_wasm` builds the compiler as a WebAssembly module with no extra tools:

```
rustup target add wasm32-unknown-unknown
cargo build --release -p rosella_wasm --target wasm32-unknown-unknown
```

Copy `target/wasm32-unknown-unknown/release/rosella_wasm.wasm` to `docs/rosella.wasm`, then serve the `docs` folder, for example with `python -m http.server --directory docs`. The module is not committed. The Pages workflow builds it when the site is published.

## Releases

1. Update the version in `rosella_cli/Cargo.toml` and `rosella_lib/Cargo.toml`.
2. Merge into `main`. This also publishes the website.
3. Tag the release and push the tag:

   ```
   git tag v0.2.0
   git push origin v0.2.0
   ```

4. The release workflow tests, builds the Windows and Linux zips, and creates a draft release with them attached. Write the release notes on GitHub, then publish it.
