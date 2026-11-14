# Examples

Complete scripts you can copy. Each one was compiled with Rosella 0.2.0 and run in Bash and Windows `cmd`, and the output shown is what both printed.

## Backup a folder

Creates a folder with two example notes, then copies every `.txt` file in it into a backup folder. The folder name can be given as the first argument.

```csharp
/* Settings */
let str source = "notes";
if arg_count() > 0 {
    source = arg(1);
}
let str target = concat(source, "_backup");

/* Example Files */
make_dir(source);
write_file(path(source, "todo.txt"), "buy milk");
write_file(path(source, "ideas.txt"), "write a script");

if not_exists(source) {
    print("There is no folder called ", source);
    exit(1);
}

make_dir(target);
let int copied = 0;
for str file in files(source, "*.txt") {
    copy(file, target);
    copied = copied + 1;
}
print("Backed up ", copied, " files from ", source, " to ", target);
```

Prints:

```
Backed up 2 files from notes to notes_backup
```

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal
set "rosella_argc=0"
:rosella_arguments
if "%~1"=="" if [%1]==[] goto :rosella_arguments_done
set /a "rosella_argc+=1"
set "rosella_arg_%rosella_argc%=%~1"
shift
goto :rosella_arguments
:rosella_arguments_done
setlocal enabledelayedexpansion
set "rosella_exit="
set "source=notes"
set "rosella_result0=!rosella_argc!"
if !rosella_result0! GTR 0 (
    set "source=!rosella_arg_1!"
)
set "target=!source!_backup"
if not exist "!source!" mkdir "!source!"
>"!source!\todo.txt" echo(buy milk
>"!source!\ideas.txt" echo(write a script
set "rosella_condition0="
set "rosella_wild=" & for /f "tokens=2 delims=*?" %%w in ("x!source!x") do set "rosella_wild=1"
if not defined rosella_wild if exist "!source!" set "rosella_condition0=1"
if not defined rosella_condition0 (
    echo(There is no folder called !source!
    exit /b 1
)
if not exist "!target!" mkdir "!target!"
set /a "copied=0"
call :rosella_files1
echo(Backed up !copied! files from !source! to !target!
exit /b 0

:rosella_files1
set "rosella_break="
set "rosella_wild=" & for /f "tokens=2 delims=*?" %%w in ("x!source!x") do set "rosella_wild=1"
if not defined rosella_wild for %%f in ("!source!\*.txt") do (
    set "rosella_name=%%~nxf"
    if not "!rosella_name:~0,1!"=="." (
        call :rosella_keep file
        call :rosella_files1_body
        if defined rosella_break (set "rosella_break=" & goto :eof)
    )
)
goto :eof

:rosella_files1_body
    set "rosella_wild=" & for /f "tokens=2 delims=*?" %%w in ("x!file!!target!x") do set "rosella_wild=1"
    if not defined rosella_wild if not exist "!file!\" copy /y "!file!" "!target!" >nul
    set /a "copied=copied + 1"
goto :eof

:rosella_keep
setlocal disabledelayedexpansion
for %%z in (1) do set "rosella_raw=%%f"
set "rosella_raw=%rosella_raw:"=""%"
if "%rosella_raw:!=%"=="%rosella_raw%" goto :rosella_keep_done
set "rosella_raw=%rosella_raw:^=^^%"
set "rosella_raw=%rosella_raw:!=^!%"
:rosella_keep_done
for /f delims^=^ eol^= %%v in ("%rosella_raw%") do endlocal & set "%~1=%%v"
set "%~1=!%~1:""="!"
goto :eof
```

</details>

<details><summary>Compiled Bash</summary>

```bash
#!/bin/bash
rosella_args=("$@")
source="notes"
if rosella_result0=${#rosella_args[@]}; (( rosella_result0 > 0 )); then
    source="${rosella_args[0]}"
fi
target="${source}_backup"
mkdir -p -- "${source}"
printf '%s\n' "buy milk" > "${source}/todo.txt"
printf '%s\n' "write a script" > "${source}/ideas.txt"
if [[ ! -e "${source}" ]]; then
    printf '%s\n' "There is no folder called ${source}"
    exit 1
fi
mkdir -p -- "${target}"
copied=0
for file in "${source}""/"*".txt"; do
    [[ -f "${file}" ]] || continue
    cp -- "${file}" "${target}"
    copied=$(( copied + 1 ))
done
printf '%s\n' "Backed up ${copied} files from ${source} to ${target}"
exit 0
```

</details>

## A menu

Keeps asking for a choice until `q` is typed, using a function for the menu and `continue` for unknown choices.

```csharp
fn show_menu() {
    print("1) Say hello");
    print("2) Count to three");
    print("q) Quit");
}

let str choice = "";
while choice != "q" {
    show_menu();
    choice = read("Choose: ");
    if choice == "1" {
        print("Hello!");
    } else if choice == "2" {
        for int i in range(1, 4) {
            print(i);
        }
    } else if choice != "q" {
        print("Unknown choice: ", choice);
    }
}
print("Bye");
```

Prints after choosing 1, 7, 2 and q:

```
1) Say hello
2) Count to three
q) Quit
Choose: Hello!
1) Say hello
2) Count to three
q) Quit
Choose: Unknown choice: 7
1) Say hello
2) Count to three
q) Quit
Choose: 1
2
3
1) Say hello
2) Count to three
q) Quit
Choose: Bye
```

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal enabledelayedexpansion
set "rosella_exit="
set "choice="
call :rosella_while0
echo(Bye
exit /b 0

:show_menu
    echo(1^) Say hello
    echo(2^) Count to three
    echo(q^) Quit
    goto :eof

:rosella_for1
if !i! LSS 4 goto :rosella_for1_body
goto :eof
:rosella_for1_body
    echo(!i!
:rosella_for1_next
set /a "i=i + 1"
goto :rosella_for1

:rosella_while0
if not "!choice!"=="q" goto :rosella_while0_body
goto :eof
:rosella_while0_body
    call :show_menu
    set "choice="
    set /p "choice=Choose: "
    if "!choice!"=="1" (
        echo(Hello^^!
    ) else (
        if "!choice!"=="2" (
            set /a "i=1"
            call :rosella_for1
        ) else (
            if not "!choice!"=="q" (
                echo(Unknown choice: !choice!
            )
        )
    )
goto :rosella_while0
```

</details>

<details><summary>Compiled Bash</summary>

```bash
#!/bin/bash
show_menu() {
    printf '%s\n' "1) Say hello"
    printf '%s\n' "2) Count to three"
    printf '%s\n' "q) Quit"
}
choice=""
while [[ "${choice}" != "q" ]]; do
    show_menu
    printf '%s' "Choose: "
    IFS= read -r choice
    if [[ "${choice}" == "1" ]]; then
        printf '%s\n' "Hello!"
    elif [[ "${choice}" == "2" ]]; then
        for (( i = 1; i < 4; i += 1 )); do
            printf '%s\n' "${i}"
        done
    elif [[ "${choice}" != "q" ]]; then
        printf '%s\n' "Unknown choice: ${choice}"
    fi
done
printf '%s\n' "Bye"
exit 0
```

</details>

## Check for tools

Looks for programs a project needs with `run_output()`, counts the missing ones, and exits with code 1 if any are missing so another script can check it.

```csharp
fn int check(str program) {
    let str version = run_output(program, "--version");
    if length(version) > 0 {
        print("Found ", program);
        return 0;
    }
    print("Missing ", program);
    return 1;
}

let int missing = check("git") + check("rosella_tool_that_does_not_exist");
if missing > 0 {
    print(missing, " program missing");
    exit(1);
}
print("Everything is installed");
```

Prints:

```
Found git
Missing rosella_tool_that_does_not_exist
1 program missing
```

The script exits with code 1.

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal
set "rosella_capture=%TEMP%\rosella_%RANDOM%%RANDOM%.tmp"
setlocal enabledelayedexpansion
set "rosella_exit="
set "rosella_arg1=git"
call :check
set "rosella_result1=!rosella_return!"
set "rosella_arg1=rosella_tool_that_does_not_exist"
call :check
set "rosella_result2=!rosella_return!"
set /a "missing=rosella_result1 + rosella_result2"
if !missing! GTR 0 (
    echo(!missing! program missing
    exit /b 1
)
echo(Everything is installed
exit /b 0

:check
    set "rosella_check.program=!rosella_arg1!"
    set "rosella_command=!rosella_check.program!"
    set "rosella_argument1=--version"
    setlocal disabledelayedexpansion
    call "%%rosella_command%%" "%%rosella_argument1%%" >"%rosella_capture%"
    endlocal
    set "version="
    for /f usebackq^ delims^=^ eol^= %%f in ("!rosella_capture!") do if not defined version call :rosella_keep version
    del "!rosella_capture!"
    call :rosella_length rosella_result0 version
    if !rosella_result0! GTR 0 (
        echo(Found !rosella_check.program!
        set /a "rosella_return=0"
        goto :eof
    )
    echo(Missing !rosella_check.program!
    set /a "rosella_return=1"
    goto :eof

:rosella_length
set "rosella_scan=!%~2!#"
set "rosella_size=0"
for %%n in (4096 2048 1024 512 256 128 64 32 16 8 4 2 1) do (
    if "!rosella_scan:~%%n,1!" NEQ "" (
        set /a "rosella_size+=%%n"
        set "rosella_scan=!rosella_scan:~%%n!"
    )
)
set "%~1=!rosella_size!"
goto :eof

:rosella_keep
setlocal disabledelayedexpansion
for %%z in (1) do set "rosella_raw=%%f"
set "rosella_raw=%rosella_raw:"=""%"
if "%rosella_raw:!=%"=="%rosella_raw%" goto :rosella_keep_done
set "rosella_raw=%rosella_raw:^=^^%"
set "rosella_raw=%rosella_raw:!=^!%"
:rosella_keep_done
for /f delims^=^ eol^= %%v in ("%rosella_raw%") do endlocal & set "%~1=%%v"
set "%~1=!%~1:""="!"
goto :eof
```

</details>

<details><summary>Compiled Bash</summary>

```bash
#!/bin/bash
check() {
    local rosella_check_program="${1}"
    rosella_line=""
    version=""
    while IFS= read -r rosella_line; do rosella_line="${rosella_line%$'\r'}"; if [[ -n "${rosella_line}" ]]; then version="${rosella_line}"; break; fi; done < <(command "${rosella_check_program}" "--version")
    if local rosella_result0=${#version}; (( rosella_result0 > 0 )); then
        printf '%s\n' "Found ${rosella_check_program}"
        rosella_return=0
        return
    fi
    printf '%s\n' "Missing ${rosella_check_program}"
    rosella_return=1
}
check "git"
rosella_result1="${rosella_return}"
check "rosella_tool_that_does_not_exist"
rosella_result2="${rosella_return}"
missing=$(( rosella_result1 + rosella_result2 ))
if (( missing > 0 )); then
    printf '%s\n' "${missing} program missing"
    exit 1
fi
printf '%s\n' "Everything is installed"
exit 0
```

</details>

## Counting and saving

Asks for a name, keeps a running total with a function, saves a summary file, checks it with `&&`, and ends with a raw line for each shell.

```csharp
fn int add(int a, int b) {
    return a + b;
}

let str name = read("What is your name? ");
print("Hello ", name, "!");

let int total = 0;
for int i in range(1, 6) {
    total = add(total, i);
    print("Running total: ", total);
}

make_dir("backup");
write_file(path("backup", "summary.txt"), concat(name, " counted to ", total));

if exists("backup", "summary.txt") && total > 10 {
    print("Saved the summary");
} else {
    print("Something went wrong");
}

with windows { |> echo Raw shell commands still work; }
with linux { |> echo Raw shell commands still work; }
```

Prints after typing Eden:

```
What is your name? Hello Eden!
Running total: 1
Running total: 3
Running total: 6
Running total: 10
Running total: 15
Saved the summary
Raw shell commands still work
```

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal enabledelayedexpansion
set "rosella_exit="
set "name="
set /p "name=What is your name? "
echo(Hello !name!^^!
set /a "total=0"
set /a "i=1"
call :rosella_for0
if not exist "backup" mkdir "backup"
>"backup\summary.txt" echo(!name! counted to !total!
set "rosella_condition1="
set "rosella_condition2="
if exist "backup\summary.txt" set "rosella_condition2=1"
if defined rosella_condition2 (
    if !total! GTR 10 set "rosella_condition1=1"
)
if defined rosella_condition1 (
    echo(Saved the summary
) else (
    echo(Something went wrong
)
echo Raw shell commands still work
exit /b 0

:add
    set "rosella_add.a=!rosella_arg1!"
    set "rosella_add.b=!rosella_arg2!"
    set /a "rosella_return=rosella_add.a + rosella_add.b"
    goto :eof

:rosella_for0
if !i! LSS 6 goto :rosella_for0_body
goto :eof
:rosella_for0_body
    set "rosella_arg1=!total!"
    set "rosella_arg2=!i!"
    call :add
    set /a "total=rosella_return"
    echo(Running total: !total!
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
printf '%s' "What is your name? "
IFS= read -r name
printf '%s\n' "Hello ${name}!"
total=0
for (( i = 1; i < 6; i += 1 )); do
    add "${total}" "${i}"
    total=$(( rosella_return ))
    printf '%s\n' "Running total: ${total}"
done
mkdir -p -- "backup"
printf '%s\n' "${name} counted to ${total}" > "backup/summary.txt"
if [[ -e "backup/summary.txt" ]] && (( total > 10 )); then
    printf '%s\n' "Saved the summary"
else
    printf '%s\n' "Something went wrong"
fi
echo Raw shell commands still work
exit 0
```

</details>
