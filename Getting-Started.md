# Getting Started

## Install

Download the zip for your system from the [latest release](https://github.com/eande171/rosella/releases/latest):

- `rosella-windows.zip` for Windows
- `rosella-linux.zip` for Linux

Each holds one program, `rosella`. Unzip it into a folder on your `PATH`, then check it works:

```
rosella --version
```

To build from source instead, install [Rust](https://www.rust-lang.org/tools/install) and run `cargo build --release` in the repository. The program ends up in `target/release/`.

## Your first script

Save this as `hello.rosella`:

```csharp
print("Hello World!");
```

Prints:

```
Hello World!
```

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal enabledelayedexpansion
set "rosella_exit="
echo(Hello World^^!
exit /b 0
```

</details>

<details><summary>Compiled Bash</summary>

```bash
#!/bin/bash
printf '%s\n' "Hello World!"
exit 0
```

</details>

Compile it:

```
rosella compile -i hello.rosella
```

On Windows this writes `hello.bat`, and on Linux it writes `hello.sh`. Run it the usual way:

```
hello.bat
bash hello.sh
```

## Compiling for the other system

The compiler can write either script from either system. Choose the target and shell yourself:

```
rosella compile -i hello.rosella -t windows -s batch
rosella compile -i hello.rosella -t linux -s bash
```

## A bigger script

This asks for a name, adds up some numbers with a function, writes a file and checks it exists:

```csharp
fn int add(int a, int b) {
    return a + b;
}

let str name = read("Name: ");
let int total = 0;
for int i in range(1, 4) {
    total = add(total, i);
}

make_dir("logs");
write_file(path("logs", "hello.txt"), concat("Hi ", name, "!"));
if exists("logs", "hello.txt") && total == 6 {
    print("Saved a note for ", name, ". Total: ", total);
}
```

Prints after typing Eden:

```
Name: Saved a note for Eden. Total: 6
```

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal enabledelayedexpansion
set "rosella_exit="
set "name="
set /p "name=Name: "
set /a "total=0"
set /a "i=1"
call :rosella_for0
if not exist "logs" mkdir "logs"
>"logs\hello.txt" echo(Hi !name!^^!
set "rosella_condition1="
set "rosella_condition2="
if exist "logs\hello.txt" set "rosella_condition2=1"
if defined rosella_condition2 (
    if !total! EQU 6 set "rosella_condition1=1"
)
if defined rosella_condition1 (
    echo(Saved a note for !name!. Total: !total!
)
exit /b 0

:add
    set "rosella_add.a=!rosella_arg1!"
    set "rosella_add.b=!rosella_arg2!"
    set /a "rosella_return=rosella_add.a + rosella_add.b"
    goto :eof

:rosella_for0
if !i! LSS 4 goto :rosella_for0_body
goto :eof
:rosella_for0_body
    set "rosella_arg1=!total!"
    set "rosella_arg2=!i!"
    call :add
    set /a "total=rosella_return"
:rosella_for0_next
set /a "i=i + 1"
goto :rosella_for0
```

</details>

<details><summary>Compiled Bash</summary>

```bash
#!/bin/bash
add() {
    local rosella_add_a="${1}"
    local rosella_add_b="${2}"
    rosella_return=$(( rosella_add_a + rosella_add_b ))
}
printf '%s' "Name: "
IFS= read -r name
total=0
for (( i = 1; i < 4; i += 1 )); do
    add "${total}" "${i}"
    total=$(( rosella_return ))
done
mkdir -p -- "logs"
printf '%s\n' "Hi ${name}!" > "logs/hello.txt"
if [[ -e "logs/hello.txt" ]] && (( total == 6 )); then
    printf '%s\n' "Saved a note for ${name}. Total: ${total}"
fi
exit 0
```

</details>

## When something is wrong

The compiler checks the whole script first. If anything is wrong it prints the problem with its line and column, writes nothing, and exits with code 1:

```csharp
let int count = "ten";
print(count);
```

```
Error during compilation: line 1, column 1: 'count' is int and cannot take a str value
```

## Next steps

- The [Language Reference](Language-Reference) covers everything the language can do.
- The [playground](https://eande171.github.io/rosella/demo/) compiles scripts in your browser as you type.
