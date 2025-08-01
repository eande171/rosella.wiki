**Rosella** uses a CLI to compile `.rosella` into the defined scripting language (`batch` or `bash`).

## Synopsis

The basic command structure is as follows:

```batch
rosella compile [options] --input <input_file>
```
## Flags
#### `-i, --input <FILE>`
Specifies the input file to compile.  
* **Required.** The path to the Rosella source file you want to compile (e.g., `my_script.rosella`).

#### `-o, --output <FILE>`
Specifies the name for the output file.
*   If this option is omitted, the output filename will be inferred from the input file (e.g., `my_script.rosella` compiles to `my_script.bat` or `my_script.sh`).
*   The file extension (`.bat` or `.sh`) will be added automatically based on the specified shell.

#### `-t, --target <OS>`
Forces the compilation for a specific target operating system, regardless of the system you are currently on. This enables cross-compilation.
*   **Allowed values:** `windows`, `linux`.
*   If this option is omitted, the compiler defaults to the operating system it is currently running on.

#### `-s, --shell`
Forces the compiler to target a specific shell, regardless of the system. Can be used to create a `bash` file that targets `windows`. This *may* be useful for WSL, where you may want to run `bash` commands and maintain the `windows` file system. `batch` **CANNOT** compile to `linux` 
* **Allowed values:** `bash`, `batch`
* If this option is omitted, the compiler defaults to the shell on the operating system it is running on (`windows -> batch`, `linux -> bash`)

#### `-h, --help`
Displays a summary of all available commands and options.

## Commands
#### `compile`
Compiles the given file input into a shell script.

#### `help`
Displays the help message for `rosella_cli`. Use `compile --help` for help with compilation.  

#### `--version`
Displays the currently installed version of the Rosella compiler.
