# CLI Reference

The compiler is one program, `rosella`, with one command.

## Synopsis

```
rosella compile -i <FILE> [-o <FILE>] [-t windows|linux] [-s batch|bash]
```

## Options

| Option | Meaning |
|---|---|
| `-i`, `--input <FILE>` | The Rosella script to compile. Required. |
| `-o`, `--output <FILE>` | Where to write the result. If you leave it out, the compiler uses the input name ending in `.bat` or `.sh`. If you give a name, it is used exactly as written. |
| `-t`, `--target <OS>` | The operating system the script is for: `windows` or `linux`. It decides which `with` blocks are kept and which way paths are written. If you leave it out, the compiler uses the system it is running on. |
| `-s`, `--shell <SHELL>` | The shell to write: `batch` or `bash`. If you leave it out, the compiler writes Batch on Windows and Bash anywhere else. |
| `-h`, `--help` | Show help. `rosella compile --help` describes the options above. |
| `-V`, `--version` | Show the version. |

Batch can only be written for the `windows` target. Asking for `-t linux -s batch` is an error.

## Examples

Compile for the system you are on:

```
rosella compile -i deploy.rosella
```

Write both scripts from one machine:

```
rosella compile -i deploy.rosella -t windows -s batch
rosella compile -i deploy.rosella -t linux -s bash
```

Choose the output name:

```
rosella compile -i deploy.rosella -o scripts/deploy.sh -t linux -s bash
```

## Output and exit codes

While compiling, the compiler prints which file, system and shell it is working on, then where it wrote the result:

```
Compiling hello.rosella for Linux using Bash shell
Compilation successful! Output written to hello.sh
```

If the script has a mistake, it prints the problem with its line and column and exits with code 1 without writing anything. The message says which stage found it: reading the text (tokenization), understanding the structure (parsing) or checking and writing the script (compilation).

```
Error during parsing: line 3, column 5: Expected ';' after this statement
```
