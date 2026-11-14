# Language Reference

This page covers everything Rosella 0.2.0 can do. Each example shows what it prints, and the Batch and Bash it compiles to are in the collapsed sections below it.

- [Basics](#basics)
- [Numbers](#numbers)
- [Conditions](#conditions)
- [Loops](#loops)
- [Functions](#functions)
- [Text](#text)
- [Files and folders](#files-and-folders)
- [Input and environment](#input-and-environment)
- [Running programs](#running-programs)
- [Platforms and raw lines](#platforms-and-raw-lines)
- [Built-in functions](#built-in-functions)
- [Names you cannot use](#names-you-cannot-use)

## Basics

Every statement ends with a semicolon. Blocks such as `if`, loops and functions use braces and do not need a semicolon after the closing brace. Comments are written `/* like this */` and can span several lines.

There are two types. `int` holds a whole number and `str` holds text. A variable is declared once with `let` and its type, and changed with `=`.

```csharp
/* Variables */
let str name = "Ada";
let int age = 36;
age = age + 1;

print("Hello ", name, ", next year you are ", age);
print("Escapes: \"quotes\", a\ttab and a backslash \\");
print();
print("Two\nlines");
```

Prints:

```
Hello Ada, next year you are 37
Escapes: "quotes", a	tab and a backslash \

Two
lines
```

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal enabledelayedexpansion
set "rosella_exit="
set "name=Ada"
set /a "age=36"
set /a "age=age + 1"
echo(Hello !name!, next year you are !age!
echo(Escapes: ^"quotes^", a	tab and a backslash \
echo(
echo(Two
echo(lines
exit /b 0
```

</details>

<details><summary>Compiled Bash</summary>

```bash
#!/bin/bash
name="Ada"
age=36
age=$(( age + 1 ))
printf '%s\n' "Hello ${name}, next year you are ${age}"
printf '%s\n' "Escapes: \"quotes\", a	tab and a backslash \\"
printf '%s\n' ""
printf '%s\n' "Two"$'\n'"lines"
exit 0
```

</details>

- `print()` takes any number of values, joins them and ends the line. With nothing inside it prints an empty line.
- Text understands four escapes: `\"`, `\\`, `\n` for a new line and `\t` for a tab.
- An `int` can be used where text is expected, but text cannot be stored in an `int`. Use `number()` for that.
- Every `let` declares its variable for the whole script, including ones inside functions, so each name is declared only once.
- Batch cannot hold `"` or a line break inside a variable, path or argument, so Rosella reports this as an error when compiling for Batch. `print()` and the text written by `write_file()` accept both.

## Numbers

Numbers are whole numbers that fit in 32 bits, from -2147483648 to 2147483647. Arithmetic uses `+`, `-`, `*`, `/` and `%`. Division rounds towards zero.

```csharp
let int a = 17;
let int b = 5;
print(a + b, " ", a - b, " ", a * b, " ", a / b, " ", a % b);
print(2 + 3 * 4, " ", (2 + 3) * 4, " ", 0 - a, " ", -3 * 2);

let str typed = " 42 ";
if is_number(typed) {
    print("As a number: ", number(typed) + 1);
}
print(number("abc"), " ", number("007"));
```

Prints:

```
22 12 85 3 2
14 20 -17 -6
As a number: 43
0 7
```

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal enabledelayedexpansion
set "rosella_exit="
set /a "a=17"
set /a "b=5"
set /a "rosella_result0=a + b"
set /a "rosella_result1=a - b"
set /a "rosella_result2=a * b"
set /a "rosella_result3=a / b"
set /a "rosella_result4=a %% b"
echo(!rosella_result0! !rosella_result1! !rosella_result2! !rosella_result3! !rosella_result4!
set /a "rosella_result5=2 + (3 * 4)"
set /a "rosella_result6=(2 + 3) * 4"
set /a "rosella_result7=0 - a"
set /a "rosella_result8=(-3) * 2"
echo(!rosella_result5! !rosella_result6! !rosella_result7! !rosella_result8!
set "typed= 42 "
set "rosella_text=!typed!"
call :rosella_number
if defined rosella_valid (
    set "rosella_text=!typed!"
    call :rosella_number rosella_result9
    set /a "rosella_result10=rosella_result9 + 1"
    echo(As a number: !rosella_result10!
)
set "rosella_text=abc"
call :rosella_number rosella_result11
set "rosella_text=007"
call :rosella_number rosella_result12
echo(!rosella_result11! !rosella_result12!
exit /b 0

:rosella_number
set "rosella_valid="
set "rosella_value=0"
set "rosella_sign="
set "rosella_digits=!rosella_text!"
:rosella_number_trim
if not defined rosella_digits goto :rosella_number_done
for %%s in (" " "	") do (
    if "!rosella_digits:~0,1!"==%%s (set "rosella_digits=!rosella_digits:~1!" & goto :rosella_number_trim)
    if "!rosella_digits:~-1!"==%%s (set "rosella_digits=!rosella_digits:~0,-1!" & goto :rosella_number_trim)
)
if "!rosella_digits:~0,1!"=="-" (
    set "rosella_sign=-"
    set "rosella_digits=!rosella_digits:~1!"
)
if not defined rosella_digits goto :rosella_number_done
for /f delims^=0123456789^ eol^= %%a in ("!rosella_digits!") do goto :rosella_number_done
:rosella_number_zeros
if "!rosella_digits:~0,1!"=="0" if not "!rosella_digits!"=="0" (
    set "rosella_digits=!rosella_digits:~1!"
    goto :rosella_number_zeros
)
if not "!rosella_digits:~10,1!"=="" goto :rosella_number_done
if not "!rosella_digits:~9,1!"=="" if "!rosella_digits!" GTR "2147483647" goto :rosella_number_done
set "rosella_valid=1"
set /a "rosella_value=!rosella_sign!!rosella_digits!"
:rosella_number_done
if not "%~1"=="" set "%~1=!rosella_value!"
goto :eof
```

</details>

<details><summary>Compiled Bash</summary>

```bash
#!/bin/bash
rosella_number() {
    rosella_value=0
    local rosella_trimmed="${1#"${1%%[![:blank:]]*}"}"
    rosella_trimmed="${rosella_trimmed%"${rosella_trimmed##*[![:blank:]]}"}"
    local rosella_digits="${rosella_trimmed#-}"
    [[ "${rosella_digits}" =~ ^[0-9]+$ ]] || return 1
    rosella_digits="${rosella_digits#"${rosella_digits%%[!0]*}"}"
    rosella_digits="${rosella_digits:-0}"
    if (( ${#rosella_digits} > 10 )) || { (( ${#rosella_digits} == 10 )) && [[ "${rosella_digits}" > "2147483647" ]]; }; then return 1; fi
    if [[ "${rosella_trimmed}" == -* ]]; then rosella_value=$(( -rosella_digits )); else rosella_value=$(( rosella_digits )); fi
}
a=17
b=5
rosella_result0=$(( a + b ))
rosella_result1=$(( a - b ))
rosella_result2=$(( a * b ))
rosella_result3=$(( a / b ))
rosella_result4=$(( a % b ))
printf '%s\n' "${rosella_result0} ${rosella_result1} ${rosella_result2} ${rosella_result3} ${rosella_result4}"
rosella_result5=$(( 2 + (3 * 4) ))
rosella_result6=$(( (2 + 3) * 4 ))
rosella_result7=$(( 0 - a ))
rosella_result8=$(( (-3) * 2 ))
printf '%s\n' "${rosella_result5} ${rosella_result6} ${rosella_result7} ${rosella_result8}"
typed=" 42 "
if rosella_number "${typed}"; then
    rosella_number "${typed}"
    rosella_result9=${rosella_value}
    rosella_result10=$(( rosella_result9 + 1 ))
    printf '%s\n' "As a number: ${rosella_result10}"
fi
rosella_number "abc"
rosella_result11=${rosella_value}
rosella_number "007"
rosella_result12=${rosella_value}
printf '%s\n' "${rosella_result11} ${rosella_result12}"
exit 0
```

</details>

- A minus sign works directly in front of a number, like `-3`. To negate a variable, write `0 - a`.
- `number(text)` turns text into a number. It accepts an optional minus sign and digits, ignores spaces around them, and reads leading zeros as normal decimal. Anything else gives 0.
- `is_number(text)` checks the same rule, so a script can tell a typed 0 from bad input.

### Operator order

From the first to be worked out to the last:

| Operators | Meaning |
|---|---|
| `( )` `!` | Brackets, and not. `!` applies to the one item after it, so write `!(a == b)`. |
| `*` `/` `%` | Multiply, divide, remainder |
| `+` `-` | Add, subtract |
| `<` `>` `<=` `>=` | Compare |
| `==` `!=` | Equal, not equal |
| `&&` | And |
| `\|\|` | Or |

## Conditions

`if`, `else if` and `else` work as in C, without brackets around the condition. Comparisons, `&&`, `||` and `!` can only be used in `if` and `while` conditions.

```csharp
let int score = 72;
let str grade = "";

if score >= 90 {
    grade = "A";
} else if score >= 70 {
    grade = "B";
} else {
    grade = "C";
}
print("Grade: ", grade);

if grade == "B" && !(score == 75) || score > 100 {
    print("A B, but not exactly 75");
}

if contains("Hello World", "World") && not_exists("missing.txt") {
    print("Text and file checks work in conditions too");
}
```

Prints:

```
Grade: B
A B, but not exactly 75
Text and file checks work in conditions too
```

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal enabledelayedexpansion
set "rosella_exit="
set /a "score=72"
set "grade="
if !score! GEQ 90 (
    set "grade=A"
) else (
    if !score! GEQ 70 (
        set "grade=B"
    ) else (
        set "grade=C"
    )
)
echo(Grade: !grade!
set "rosella_condition0="
set "rosella_condition1="
if "!grade!"=="B" set "rosella_condition1=1"
if defined rosella_condition1 (
    if not !score! EQU 75 set "rosella_condition0=1"
)
if not defined rosella_condition0 (
    if !score! GTR 100 set "rosella_condition0=1"
)
if defined rosella_condition0 (
    echo(A B, but not exactly 75
)
set "rosella_condition2="
set "rosella_condition3="
set "rosella_text=Hello World"
set "rosella_from=World"
call :rosella_contains
if defined rosella_found set "rosella_condition3=1"
if defined rosella_condition3 (
    if not exist "missing.txt" set "rosella_condition2=1"
)
if defined rosella_condition2 (
    echo(Text and file checks work in conditions too
)
exit /b 0

:rosella_contains
set "rosella_found="
set "rosella_original=!rosella_text!"
set "rosella_to="
call :rosella_replace rosella_result
if not defined rosella_from set "rosella_found=1"
if not "!rosella_result!"=="!rosella_original!" set "rosella_found=1"
goto :eof

:rosella_replace
set "rosella_result="
if not defined rosella_from set "rosella_result=!rosella_text!"
if not defined rosella_from goto :rosella_replace_done
call :rosella_length rosella_from_size rosella_from
:rosella_replace_loop
if not defined rosella_text goto :rosella_replace_done
for %%n in (!rosella_from_size!) do set "rosella_head=!rosella_text:~0,%%n!"
if "!rosella_head!"=="!rosella_from!" (
    set "rosella_result=!rosella_result!!rosella_to!"
    for %%n in (!rosella_from_size!) do set "rosella_text=!rosella_text:~%%n!"
) else (
    set "rosella_result=!rosella_result!!rosella_text:~0,1!"
    set "rosella_text=!rosella_text:~1!"
)
goto :rosella_replace_loop
:rosella_replace_done
set "%~1=!rosella_result!"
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
```

</details>

<details><summary>Compiled Bash</summary>

```bash
#!/bin/bash
score=72
grade=""
if (( score >= 90 )); then
    grade="A"
elif (( score >= 70 )); then
    grade="B"
else
    grade="C"
fi
printf '%s\n' "Grade: ${grade}"
if [[ "${grade}" == "B" ]] && ! (( score == 75 )) || (( score > 100 )); then
    printf '%s\n' "A B, but not exactly 75"
fi
if [[ "Hello World" == *"World"* ]] && [[ ! -e "missing.txt" ]]; then
    printf '%s\n' "Text and file checks work in conditions too"
fi
exit 0
```

</details>

- Both sides of a comparison must have the same type.
- Text can be compared with `==`, `!=`, `<` and `>`.
- The right side of `&&` and `||` only runs when it is needed.
- The checks `exists`, `not_exists`, `is_file`, `is_dir`, `contains` and `is_number` can only be used in conditions.

## Loops

`while` repeats while its condition is true. `for` counts through a range of numbers or walks through files. `break` leaves the loop and `continue` skips to the next round.

```csharp
let int tries = 0;
while tries < 3 {
    tries = tries + 1;
    print("Try ", tries);
}

for int i in range(0, 10, 3) {
    print("i = ", i);
}

for int i in range(5, 0, -1) {
    if i == 4 {
        continue;
    }
    if i == 2 {
        break;
    }
    print("Counting down: ", i);
}

make_dir("logs");
write_file(path("logs", "one.log"), "x");
write_file(path("logs", "two.log"), "x");
let int logs = 0;
for str file in files("logs", "*.log") {
    logs = logs + 1;
}
print("Log files: ", logs);
```

Prints:

```
Try 1
Try 2
Try 3
i = 0
i = 3
i = 6
i = 9
Counting down: 5
Counting down: 3
Log files: 2
```

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal enabledelayedexpansion
set "rosella_exit="
set /a "tries=0"
call :rosella_while0
set /a "i=0"
call :rosella_for1
set /a "i=5"
call :rosella_for2
if not exist "logs" mkdir "logs"
>"logs\one.log" echo(x
>"logs\two.log" echo(x
set /a "logs=0"
call :rosella_files3
echo(Log files: !logs!
exit /b 0

:rosella_while0
if !tries! LSS 3 goto :rosella_while0_body
goto :eof
:rosella_while0_body
    set /a "tries=tries + 1"
    echo(Try !tries!
goto :rosella_while0

:rosella_for1
if !i! LSS 10 goto :rosella_for1_body
goto :eof
:rosella_for1_body
    echo(i = !i!
:rosella_for1_next
set /a "i=i + 3"
goto :rosella_for1

:rosella_for2
if !i! GTR 0 goto :rosella_for2_body
goto :eof
:rosella_for2_body
    if !i! EQU 4 (
        goto :rosella_for2_next
    )
    if !i! EQU 2 (
        goto :eof
    )
    echo(Counting down: !i!
:rosella_for2_next
set /a "i=i - 1"
goto :rosella_for2

:rosella_files3
set "rosella_break="
for %%f in ("logs\*.log") do (
    set "rosella_name=%%~nxf"
    if not "!rosella_name:~0,1!"=="." (
        call :rosella_keep file
        call :rosella_files3_body
        if defined rosella_break (set "rosella_break=" & goto :eof)
    )
)
goto :eof

:rosella_files3_body
    set /a "logs=logs + 1"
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
tries=0
while (( tries < 3 )); do
    tries=$(( tries + 1 ))
    printf '%s\n' "Try ${tries}"
done
for (( i = 0; i < 10; i += 3 )); do
    printf '%s\n' "i = ${i}"
done
for (( i = 5; i > 0; i -= 1 )); do
    if (( i == 4 )); then
        continue
    fi
    if (( i == 2 )); then
        break
    fi
    printf '%s\n' "Counting down: ${i}"
done
mkdir -p -- "logs"
printf '%s\n' "x" > "logs/one.log"
printf '%s\n' "x" > "logs/two.log"
logs=0
for file in "logs/"*".log"; do
    [[ -f "${file}" ]] || continue
    logs=$(( logs + 1 ))
done
printf '%s\n' "Log files: ${logs}"
exit 0
```

</details>

- `range(start, end)` counts from `start` up to but not including `end`. An optional third value is the step, which must be a written number other than 0, such as `2` or `-1`.
- The end of a range is worked out once, before the loop starts.
- `files(...)` joins its values into a path, like `path()`, and gives each matching file in turn. The last part is a pattern where `*` and `?` are wildcards. Folders are skipped, and so are names starting with a dot unless the pattern starts with one.
- Wildcards only work when written directly into `files()`. A `*` or `?` in any other path is an error, and one held in a variable matches nothing.

## Functions

Functions are declared with `fn`. Every parameter has a type. A function that gives back a value has its return type before its name.

```csharp
fn greet(str name, int times) {
    for int i in range(0, times) {
        print("Hi ", name);
    }
}

fn int largest(int a, int b) {
    if a > b {
        return a;
    }
    return b;
}

fn str describe(int n) {
    if n < 0 {
        return "negative";
    } else {
        return "not negative";
    }
}

greet("Sam", 2);
print(largest(4, 9), " is ", describe(largest(4, 9)));
```

Prints:

```
Hi Sam
Hi Sam
9 is not negative
```

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal enabledelayedexpansion
set "rosella_exit="
set "rosella_arg1=Sam"
set "rosella_arg2=2"
call :greet
set "rosella_arg1=4"
set "rosella_arg2=9"
call :largest
set "rosella_result1=!rosella_return!"
set "rosella_arg1=4"
set "rosella_arg2=9"
call :largest
set "rosella_result2=!rosella_return!"
set "rosella_arg1=!rosella_result2!"
call :describe
set "rosella_result3=!rosella_return!"
echo(!rosella_result1! is !rosella_result3!
exit /b 0

:rosella_for0
if !i! LSS !rosella_result0! goto :rosella_for0_body
goto :eof
:rosella_for0_body
    echo(Hi !rosella_greet.name!
:rosella_for0_next
set /a "i=i + 1"
goto :rosella_for0

:greet
    set "rosella_greet.name=!rosella_arg1!"
    set "rosella_greet.times=!rosella_arg2!"
    set /a "rosella_result0=rosella_greet.times"
    set /a "i=0"
    call :rosella_for0
    goto :eof

:largest
    set "rosella_largest.a=!rosella_arg1!"
    set "rosella_largest.b=!rosella_arg2!"
    if !rosella_largest.a! GTR !rosella_largest.b! (
        set /a "rosella_return=rosella_largest.a"
        goto :eof
    )
    set /a "rosella_return=rosella_largest.b"
    goto :eof

:describe
    set "rosella_describe.n=!rosella_arg1!"
    if !rosella_describe.n! LSS 0 (
        set "rosella_return=negative"
        goto :eof
    ) else (
        set "rosella_return=not negative"
        goto :eof
    )
    goto :eof
```

</details>

<details><summary>Compiled Bash</summary>

```bash
#!/bin/bash
greet() {
    local rosella_greet_name="${1}"
    local rosella_greet_times="${2}"
    local rosella_result0
    rosella_result0=$(( rosella_greet_times ))
    for (( i = 0; i < rosella_result0; i += 1 )); do
        printf '%s\n' "Hi ${rosella_greet_name}"
    done
}
largest() {
    local rosella_largest_a="${1}"
    local rosella_largest_b="${2}"
    if (( rosella_largest_a > rosella_largest_b )); then
        rosella_return=$(( rosella_largest_a ))
        return
    fi
    rosella_return=$(( rosella_largest_b ))
}
describe() {
    local rosella_describe_n="${1}"
    if (( rosella_describe_n < 0 )); then
        rosella_return="negative"
        return
    else
        rosella_return="not negative"
        return
    fi
}
greet "Sam" "2"
largest "4" "9"
rosella_result1="${rosella_return}"
largest "4" "9"
rosella_result2="${rosella_return}"
describe "${rosella_result2}"
rosella_result3="${rosella_return}"
printf '%s\n' "${rosella_result1} is ${rosella_result3}"
exit 0
```

</details>

- A function with a return type must end with `return`, or return in both branches of a final `if` and `else`.
- Functions can be called before they are defined.
- Parameters belong to their function. Variables declared with `let` are shared by the whole script.
- A function cannot call itself, directly or through other functions, when compiling for Batch, because Batch variables have no call stack.

## Text

Text is joined with `concat()`, or by giving `print()` several values.

```csharp
let str text = "Hello World";

print(length(text));
print(slice(text, 0, 5), "|", slice(text, 6, 100), "|", slice(text, -5, 3));
print(replace(text, "o", "0"));
print(upper(text), " ", lower(text));

let str joined = concat(text, " has ", length(text), " characters");
print(joined);

if contains(text, "World") && !contains(text, "world") {
    print("contains() is case sensitive");
}
```

Prints:

```
11
Hello|World|Wor
Hell0 W0rld
HELLO WORLD hello world
Hello World has 11 characters
contains() is case sensitive
```

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal enabledelayedexpansion
set "rosella_exit="
set "text=Hello World"
call :rosella_length rosella_result0 text
echo(!rosella_result0!
set "rosella_result1="
if defined text set "rosella_result1=!text:~0,5!"
set "rosella_result2="
if defined text set "rosella_result2=!text:~6,100!"
set "rosella_result3="
if defined text set "rosella_result3=!text:~-5,3!"
echo(!rosella_result1!^|!rosella_result2!^|!rosella_result3!
set "rosella_text=!text!"
set "rosella_from=o"
set "rosella_to=0"
call :rosella_replace rosella_result4
echo(!rosella_result4!
set "rosella_result5=!text!"
if defined rosella_result5 for %%c in (A B C D E F G H I J K L M N O P Q R S T U V W X Y Z) do set "rosella_result5=!rosella_result5:%%c=%%c!"
set "rosella_result6=!text!"
if defined rosella_result6 for %%c in (a b c d e f g h i j k l m n o p q r s t u v w x y z) do set "rosella_result6=!rosella_result6:%%c=%%c!"
echo(!rosella_result5! !rosella_result6!
call :rosella_length rosella_result7 text
set "joined=!text! has !rosella_result7! characters"
echo(!joined!
set "rosella_condition0="
set "rosella_condition1="
set "rosella_text=!text!"
set "rosella_from=World"
call :rosella_contains
if defined rosella_found set "rosella_condition1=1"
if defined rosella_condition1 (
    set "rosella_text=!text!"
    set "rosella_from=world"
    call :rosella_contains
    if not defined rosella_found set "rosella_condition0=1"
)
if defined rosella_condition0 (
    echo(contains^(^) is case sensitive
)
exit /b 0

:rosella_contains
set "rosella_found="
set "rosella_original=!rosella_text!"
set "rosella_to="
call :rosella_replace rosella_result
if not defined rosella_from set "rosella_found=1"
if not "!rosella_result!"=="!rosella_original!" set "rosella_found=1"
goto :eof

:rosella_replace
set "rosella_result="
if not defined rosella_from set "rosella_result=!rosella_text!"
if not defined rosella_from goto :rosella_replace_done
call :rosella_length rosella_from_size rosella_from
:rosella_replace_loop
if not defined rosella_text goto :rosella_replace_done
for %%n in (!rosella_from_size!) do set "rosella_head=!rosella_text:~0,%%n!"
if "!rosella_head!"=="!rosella_from!" (
    set "rosella_result=!rosella_result!!rosella_to!"
    for %%n in (!rosella_from_size!) do set "rosella_text=!rosella_text:~%%n!"
) else (
    set "rosella_result=!rosella_result!!rosella_text:~0,1!"
    set "rosella_text=!rosella_text:~1!"
)
goto :rosella_replace_loop
:rosella_replace_done
set "%~1=!rosella_result!"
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
```

</details>

<details><summary>Compiled Bash</summary>

```bash
#!/bin/bash
text="Hello World"
rosella_result0=${#text}
printf '%s\n' "${rosella_result0}"
rosella_result1="${text:0:5}"
rosella_result2="${text:6:100}"
rosella_result3="${text:(-5):3}"
printf '%s\n' "${rosella_result1}|${rosella_result2}|${rosella_result3}"
rosella_result4="${text//"o"/"0"}"
printf '%s\n' "${rosella_result4}"
rosella_result5="${text^^[a-z]}"
rosella_result6="${text,,[A-Z]}"
printf '%s\n' "${rosella_result5} ${rosella_result6}"
rosella_result7=${#text}
joined="${text} has ${rosella_result7} characters"
printf '%s\n' "${joined}"
if [[ "${text}" == *"World"* ]] && ! [[ "${text}" == *"world"* ]]; then
    printf '%s\n' "contains() is case sensitive"
fi
exit 0
```

</details>

- `slice(text, start, count)` takes `count` characters from `start`, which counts from 0. A negative start counts back from the end.
- `replace()` and `contains()` match upper and lower case exactly.
- `upper()` and `lower()` change the letters A to Z and leave others alone.

## Files and folders

Functions that take a path accept several values and join them with the right separator for the target, so `path("logs", "today.txt")` becomes `logs\today.txt` on Windows and `logs/today.txt` on Linux. `/` and `\` inside the values are converted too.

```csharp
let str project = "demo";
make_dir(project, "build", "out");

write_file(path(project, "notes.txt"), "first line");
append_file(path(project, "notes.txt"), "second line");
copy(path(project, "notes.txt"), path(project, "build", "copy.txt"));
move(path(project, "build", "copy.txt"), path(project, "moved.txt"));

if is_dir(project, "build") && is_file(project, "moved.txt") && exists(project, "notes.txt") {
    print("Folders and files are in place");
}

let str start = get_cwd();
cd(project);
if is_file("notes.txt") {
    print("cd moved into the folder");
}
cd(start);

remove(path(project, "moved.txt"));
remove_dir(project, "build");
remove_dir(project);
if not_exists(project) {
    print("Cleaned up");
}
```

Prints:

```
Folders and files are in place
cd moved into the folder
Cleaned up
```

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal enabledelayedexpansion
set "rosella_exit="
set "project=demo"
if not exist "!project!\build\out" mkdir "!project!\build\out"
>"!project!\notes.txt" echo(first line
>>"!project!\notes.txt" echo(second line
set "rosella_wild=" & for /f "tokens=2 delims=*?" %%w in ("x!project!!project!x") do set "rosella_wild=1"
if not defined rosella_wild if not exist "!project!\notes.txt\" copy /y "!project!\notes.txt" "!project!\build\copy.txt" >nul
set "rosella_wild=" & for /f "tokens=2 delims=*?" %%w in ("x!project!!project!x") do set "rosella_wild=1"
if not defined rosella_wild move /y "!project!\build\copy.txt" "!project!\moved.txt" >nul
set "rosella_condition0="
set "rosella_condition1="
set "rosella_condition2="
set "rosella_condition3="
set "rosella_wild=" & for /f "tokens=2 delims=*?" %%w in ("x!project!x") do set "rosella_wild=1"
if not defined rosella_wild if exist "!project!\build\" set "rosella_condition3=1"
if defined rosella_condition3 set "rosella_condition2=1"
if defined rosella_condition2 (
    set "rosella_condition4="
    set "rosella_wild=" & for /f "tokens=2 delims=*?" %%w in ("x!project!x") do set "rosella_wild=1"
    if not defined rosella_wild if exist "!project!\moved.txt" if not exist "!project!\moved.txt\" set "rosella_condition4=1"
    if defined rosella_condition4 set "rosella_condition1=1"
)
if defined rosella_condition1 (
    set "rosella_condition5="
    set "rosella_wild=" & for /f "tokens=2 delims=*?" %%w in ("x!project!x") do set "rosella_wild=1"
    if not defined rosella_wild if exist "!project!\notes.txt" set "rosella_condition5=1"
    if defined rosella_condition5 set "rosella_condition0=1"
)
if defined rosella_condition0 (
    echo(Folders and files are in place
)
set "start=!CD!"
set "rosella_wild=" & for /f "tokens=2 delims=*?" %%w in ("x!project!x") do set "rosella_wild=1"
if not defined rosella_wild cd /d "!project!"
set "rosella_condition6="
if exist "notes.txt" if not exist "notes.txt\" set "rosella_condition6=1"
if defined rosella_condition6 (
    echo(cd moved into the folder
)
set "rosella_wild=" & for /f "tokens=2 delims=*?" %%w in ("x!start!x") do set "rosella_wild=1"
if not defined rosella_wild cd /d "!start!"
if not defined project (>&2 echo(Stopped: 'project' is empty in a path to remove& set "rosella_exit=1"& exit /b 1)
set "rosella_wild=" & for /f "tokens=2 delims=*?" %%w in ("x!project!x") do set "rosella_wild=1"
if not defined rosella_wild if exist "!project!\moved.txt" if not exist "!project!\moved.txt\" del /f /q "!project!\moved.txt"
if not defined project (>&2 echo(Stopped: 'project' is empty in a path to remove& set "rosella_exit=1"& exit /b 1)
set "rosella_wild=" & for /f "tokens=2 delims=*?" %%w in ("x!project!x") do set "rosella_wild=1"
if not defined rosella_wild if exist "!project!\build\" rmdir /s /q "!project!\build"
if not defined project (>&2 echo(Stopped: 'project' is empty in a path to remove& set "rosella_exit=1"& exit /b 1)
set "rosella_wild=" & for /f "tokens=2 delims=*?" %%w in ("x!project!x") do set "rosella_wild=1"
if not defined rosella_wild if exist "!project!\" rmdir /s /q "!project!"
set "rosella_condition7="
set "rosella_wild=" & for /f "tokens=2 delims=*?" %%w in ("x!project!x") do set "rosella_wild=1"
if not defined rosella_wild if exist "!project!" set "rosella_condition7=1"
if not defined rosella_condition7 (
    echo(Cleaned up
)
exit /b 0
```

</details>

<details><summary>Compiled Bash</summary>

```bash
#!/bin/bash
project="demo"
mkdir -p -- "${project}/build/out"
printf '%s\n' "first line" > "${project}/notes.txt"
printf '%s\n' "second line" >> "${project}/notes.txt"
cp -- "${project}/notes.txt" "${project}/build/copy.txt"
mv -- "${project}/build/copy.txt" "${project}/moved.txt"
if [[ -d "${project}/build" ]] && [[ -f "${project}/moved.txt" ]] && [[ -e "${project}/notes.txt" ]]; then
    printf '%s\n' "Folders and files are in place"
fi
start="${PWD}"
cd "${project}"
if [[ -f "notes.txt" ]]; then
    printf '%s\n' "cd moved into the folder"
fi
cd "${start}"
if [[ ! -d "${project:?}/moved.txt" ]]; then rm -f -- "${project:?}/moved.txt"; fi
if [[ -d "${project:?}/build" ]]; then rm -rf -- "${project:?}/build"; fi
if [[ -d "${project:?}" ]]; then rm -rf -- "${project:?}"; fi
if [[ ! -e "${project}" ]]; then
    printf '%s\n' "Cleaned up"
fi
exit 0
```

</details>

- `make_dir()` creates every missing folder along the path.
- `write_file()` replaces the file and `append_file()` adds to it. Each ends with a line break.
- `remove()` only removes files and `remove_dir()` only removes folders, with everything inside them. Both do nothing if the path does not exist.
- If a variable in the path given to `remove()` or `remove_dir()` is empty, the script stops with exit code 1 instead of removing the wrong thing.
- `copy()` copies files and skips folders. `move()` moves or renames both.
- `get_cwd()` gives the current folder and `script_dir()` gives the folder the script is in.

## Input and environment

```csharp
let str name = read("Name: ");
print("Hi ", name);

print("Arguments: ", arg_count());
let int i = 1;
while i <= arg_count() {
    print("Argument ", i, " is ", arg(i));
    i = i + 1;
}

set_env("GREETING", "hello");
print("GREETING is ", env("GREETING"));
if env("ROSELLA_DOCS_UNSET") == "" {
    print("An unset variable is empty");
}
```

Prints after typing Sam, with the arguments first and second one:

```
Name: Hi Sam
Arguments: 2
Argument 1 is first
Argument 2 is second one
GREETING is hello
An unset variable is empty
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
set "name="
set /p "name=Name: "
echo(Hi !name!
set "rosella_result0=!rosella_argc!"
echo(Arguments: !rosella_result0!
set /a "i=1"
call :rosella_while0
set "GREETING=hello"
echo(GREETING is !GREETING!
if "!ROSELLA_DOCS_UNSET!"=="" (
    echo(An unset variable is empty
)
exit /b 0

:rosella_while0
set "rosella_result1=!rosella_argc!"
if !i! LEQ !rosella_result1! goto :rosella_while0_body
goto :eof
:rosella_while0_body
    set /a "rosella_index=i"
    set "rosella_result2="
    for %%i in (!rosella_index!) do set "rosella_result2=!rosella_arg_%%i!"
    echo(Argument !i! is !rosella_result2!
    set /a "i=i + 1"
goto :rosella_while0
```

</details>

<details><summary>Compiled Bash</summary>

```bash
#!/bin/bash
rosella_args=("$@")
printf '%s' "Name: "
IFS= read -r name
printf '%s\n' "Hi ${name}"
rosella_result0=${#rosella_args[@]}
printf '%s\n' "Arguments: ${rosella_result0}"
i=1
while rosella_result1=${#rosella_args[@]}; (( i <= rosella_result1 )); do
    rosella_result2=""
    if (( i >= 1 )); then rosella_result2="${rosella_args[i - 1]}"; fi
    printf '%s\n' "Argument ${i} is ${rosella_result2}"
    i=$(( i + 1 ))
done
export GREETING="hello"
printf '%s\n' "GREETING is ${GREETING}"
if [[ "${ROSELLA_DOCS_UNSET}" == "" ]]; then
    printf '%s\n' "An unset variable is empty"
fi
exit 0
```

</details>

- `read(prompt)` shows the prompt and returns the line that was typed, keeping spaces at the start. It can also be used on its own, as `read("Press enter to continue");`.
- `arg(n)` gives argument `n`, counting from 1. A missing argument is empty.
- `env("NAME")` and `set_env("NAME", value)` read and change environment variables. The name must be written in quotes. Changes last until the script ends and are seen by programs it runs.

## Running programs

```csharp
let int status = run("git", "--version");
if status == 0 {
    print("git is installed");
}

let str branch = run_output("git", "rev-parse", "--is-inside-work-tree");
if branch != "true" {
    print("Not inside a git repository");
}

let int dice = random(1, 6);
if dice >= 1 && dice <= 6 {
    print("Rolled between 1 and 6");
}

sleep(1);
print("Waited one second");
exit(3);
```

Prints (the version line comes from git itself):

```
git version 2.39.1.windows.1
git is installed
Not inside a git repository
Rolled between 1 and 6
Waited one second
```

The script exits with code 3.

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal
set "rosella_capture=%TEMP%\rosella_%RANDOM%%RANDOM%.tmp"
setlocal enabledelayedexpansion
set "rosella_exit="
set "rosella_command=git"
set "rosella_argument1=--version"
setlocal disabledelayedexpansion
call "%%rosella_command%%" "%%rosella_argument1%%"
endlocal
set "status=!errorlevel!"
if !status! EQU 0 (
    echo(git is installed
)
set "rosella_command=git"
set "rosella_argument1=rev-parse"
set "rosella_argument2=--is-inside-work-tree"
setlocal disabledelayedexpansion
call "%%rosella_command%%" "%%rosella_argument1%%" "%%rosella_argument2%%" >"%rosella_capture%"
endlocal
set "branch="
for /f usebackq^ delims^=^ eol^= %%f in ("!rosella_capture!") do if not defined branch call :rosella_keep branch
del "!rosella_capture!"
if not "!branch!"=="true" (
    echo(Not inside a git repository
)
set /a "dice=1 + !random! %% (6 - 1 + 1)"
set "rosella_condition0="
set "rosella_condition1="
if !dice! GEQ 1 set "rosella_condition1=1"
if defined rosella_condition1 (
    if !dice! LEQ 6 set "rosella_condition0=1"
)
if defined rosella_condition0 (
    echo(Rolled between 1 and 6
)
set /a "rosella_sleep=1 + 1"
ping -n !rosella_sleep! 127.0.0.1 >nul
echo(Waited one second
exit /b 3
exit /b 0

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
command "git" "--version"
status=$?
if (( status == 0 )); then
    printf '%s\n' "git is installed"
fi
rosella_line=""
branch=""
while IFS= read -r rosella_line; do rosella_line="${rosella_line%$'\r'}"; if [[ -n "${rosella_line}" ]]; then branch="${rosella_line}"; break; fi; done < <(command "git" "rev-parse" "--is-inside-work-tree")
if [[ "${branch}" != "true" ]]; then
    printf '%s\n' "Not inside a git repository"
fi
dice=$(( 1 + RANDOM % (6 - 1 + 1) ))
if (( dice >= 1 )) && (( dice <= 6 )); then
    printf '%s\n' "Rolled between 1 and 6"
fi
sleep 1
printf '%s\n' "Waited one second"
exit 3
exit 0
```

</details>

- `run(program, arguments...)` runs a program, lets it print as normal, and gives back its exit code. It can also be used on its own.
- `run_output(program, arguments...)` gives back the first line the program prints that has text in it.
- Arguments are passed exactly as written, including spaces, `%`, `!`, `^`, `&` and a backslash at the end.
- `random(min, max)` gives a number from `min` to `max`, including both.
- `exit(code)` stops the script with that exit code, even from inside functions and loops. A script that ends without `exit()` exits with 0.

## Platforms and raw lines

A `with windows` or `with linux` block is only kept when compiling for that target. A line starting with `|>` is copied into the output exactly as written, up to its last semicolon, for anything Rosella does not cover.

```csharp
let str separator = "/";
with windows {
    separator = "\\";
}
print("This system separates folders with ", separator);
print("path() picks the right one for you: ", path("a", "b"));

with windows { |> echo A raw shell line; }
with linux { |> echo A raw shell line; }

if length(script_dir()) > 0 {
    print("The script knows its own folder");
}
```

Prints on Linux, where Windows shows \ and a\b in the first two lines:

```
This system separates folders with /
path() picks the right one for you: a/b
A raw shell line
The script knows its own folder
```

<details><summary>Compiled Batch</summary>

```batch
@echo off
setlocal
set "rosella_script_dir=%~dp0"
set "rosella_script_dir=%rosella_script_dir:~0,-1%"
setlocal enabledelayedexpansion
set "rosella_exit="
set "separator=/"
set "separator=\"
echo(This system separates folders with !separator!
echo(path^(^) picks the right one for you: a\b
echo A raw shell line
call :rosella_length rosella_result0 rosella_script_dir
if !rosella_result0! GTR 0 (
    echo(The script knows its own folder
)
exit /b 0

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
```

</details>

<details><summary>Compiled Bash</summary>

```bash
#!/bin/bash
rosella_script_dir="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
separator="/"
printf '%s\n' "This system separates folders with ${separator}"
printf '%s\n' "path() picks the right one for you: a/b"
echo A raw shell line
if rosella_result0=${#rosella_script_dir}; (( rosella_result0 > 0 )); then
    printf '%s\n' "The script knows its own folder"
fi
exit 0
```

</details>

Rosella does not check raw lines, so keep them inside a `with` block for the shell they are written for.

## Built-in functions

| Function | Gives | Use |
|---|---|---|
| `print(values...)` | | Print the values on one line |
| `read(prompt)` | str | Ask for a line of input |
| `arg(n)` | str | Script argument `n`, from 1 |
| `arg_count()` | int | Number of script arguments |
| `env("NAME")` | str | Read an environment variable |
| `set_env("NAME", value)` | | Set an environment variable |
| `number(text)` | int | Text to number, 0 if it is not one |
| `is_number(text)` | check | Whether text is a whole number |
| `length(text)` | int | Number of characters |
| `slice(text, start, count)` | str | Part of the text |
| `replace(text, from, to)` | str | Replace every match |
| `upper(text)`, `lower(text)` | str | Change the case of A to Z |
| `concat(values...)` | str | Join values into text |
| `contains(text, part)` | check | Whether the text holds the part |
| `path(parts...)` | str | Join parts into a path |
| `get_cwd()` | str | The current folder |
| `script_dir()` | str | The folder the script is in |
| `cd(parts...)` | | Change the current folder |
| `make_dir(parts...)` | | Create a folder and any missing parents |
| `remove(parts...)` | | Remove a file |
| `remove_dir(parts...)` | | Remove a folder and its contents |
| `copy(from, to)` | | Copy a file |
| `move(from, to)` | | Move or rename |
| `write_file(path, text)` | | Replace a file's contents |
| `append_file(path, text)` | | Add to the end of a file |
| `exists(parts...)` | check | Whether the path exists |
| `not_exists(parts...)` | check | Whether the path does not exist |
| `is_file(parts...)` | check | Whether the path is a file |
| `is_dir(parts...)` | check | Whether the path is a folder |
| `files(parts...)` | str | Matching files, only in a `for` loop |
| `range(start, end, step)` | int | Numbers, only in a `for` loop |
| `run(program, args...)` | int | Run a program, give its exit code |
| `run_output(program, args...)` | str | Run a program, give its first line |
| `random(min, max)` | int | A random number in the range |
| `sleep(seconds)` | | Wait |
| `exit(code)` | | Stop the script |

A check can only be used in an `if` or `while` condition.

## Names you cannot use

Some names would break one of the two shells, so the compiler rejects them with a message saying why:

- Names starting with `rosella_`, which the compiler uses itself.
- Names of built-in functions, for your own functions.
- Shell commands the generated scripts rely on, such as `mkdir`, `printf`, `read`, `cd` or `coproc`, for your own functions.
- Shell variables, such as `PATH`, `HOME`, `GROUPS` or `TEMP`, for your variables.
- Two names that only differ by upper and lower case, such as `count` and `Count`, because Batch treats them as the same.
