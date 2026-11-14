# Batch and Bash Differences

Rosella aims for the same script to behave the same way in both shells. These are the places where it does not, or where Batch cannot do what Bash can.

Every row was measured by running the same script in Bash on Linux, Git Bash on Windows and `cmd`.

## Behaviour that differs

| Situation | Bash | Batch |
|---|---|---|
| `run()` of a command that does not exist | Returns 127 | Returns 1 |
| A value holding `"` passed to `run()` or `run_output()` | The program receives it unchanged | The program receives it without the quotes |
| Whole numbers past 2147483647 or below -2147483648 | Keep growing | Wrap around, so `2147483647 + 1` is `-2147483648` |
| `<` and `>` on numbers more than 2147483647 apart | Correct | Can give the wrong answer, because the difference wraps around |
| `<` and `>` on text whose letters differ in case | Capital letters come first, so `"B" < "a"` | Case is ignored first, so `"a" < "B"` |
| `length()` and `slice()` on letters outside plain English, like `é` | Linux counts `café` as 4 | Counts `café` as 5, as does Git Bash |
| `slice()` with a negative start further back than the text is long | Gives nothing | Starts from the first character |
| `exit()` with a code outside 0 to 255 | Wraps, so `exit(300)` is 44 and `exit(-1)` is 255 | Keeps 300 and -1 |
| Files made by `write_file()` and `append_file()` | Lines end the Unix way | Lines end the Windows way |
| Several lines piped into a script with more than one `read()` | Each `read()` gets the next line | Only the first line arrives |
| `make_dir()` or `write_file()` with `*` or `?` held in a variable | Linux creates a file or folder with that name | Fails, because Windows does not allow those names |

Advice that follows from the table:

- Check the result of `run()` with `!= 0` rather than a specific number.
- Keep `exit()` codes between 0 and 255.
- Compare text with `<` and `>` only when the case matches.
- To feed several lines to a Batch script, type them or redirect a file with `<` instead of piping them.

## Rules that keep the shells the same

- Wildcards only work when written directly into `files()`, like `files("*.txt")`. A `*` or `?` written into any other path is a compile error.
- A `*` or `?` held in a variable matches nothing. `remove()`, `remove_dir()`, `copy()`, `move()`, `cd()`, the file checks and `files()` all skip it.
- `files()` skips names that start with a dot, unless the name part of the pattern starts with a dot, like `files(".*")`.
- `remove()` only removes files and `remove_dir()` only removes folders. `copy()` skips folders.
- `remove()` and `remove_dir()` stop the script with exit code 1 when a variable in the path is empty.
- An empty path is not a file or a folder, and does not exist.
- A script ends with exit code 0 unless it calls `exit()`.
- A number variable that was never given a value counts as 0.
- `upper()` and `lower()` change A to Z only. Other letters are left alone.
- `read()` always shows its prompt and keeps spaces at the start of what was typed.
- Function, parameter or variable names that differ only by upper and lower case are a compile error, because Batch ignores case in names.
- Names a shell already uses are a compile error. This covers functions like `mkdir` or `coproc` and variables like `PATH`, `GROUPS` or `errorlevel`.

## What Batch cannot do

These are compile errors when the target is Batch.

- A function that calls itself, directly or through other functions.
- A `"` or a line break written into a value, path or argument. `print()` and the text given to `write_file()` accept both.

## Not tested

- Text ordering with `<` and `>` under language settings other than the default. Linux systems set to a spoken language may order text the way Batch does.
- A Windows temporary folder whose path contains `!`. `run_output()` keeps its working file there.
- Values longer than 8191 characters, which is the most a Batch variable can hold.
