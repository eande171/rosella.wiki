This section provides a comprehensive reference for syntax, keywords, functions and operators provided by **Rosella**.

# General Syntax
**Rosella** files (typically ending in `.rosella`) require no boilerplate and typically contain C-like statements.
```javascript
/* 
	This is a multiline comment.
	Comments are ignored and are NOT compiled.
*/

fn add(num1, num2) {
	/* Variable Declaration */
	let int result = num1 + num2;
	print(result) 
} 

/* 
Note:
Function calls DON'T end with a semicolon
*/
add(1, 2) /* prints 3 */
add(3, 4) /* prints 7 */
add(5, 6) /* prints 11 */
```
--- 
**Rosella** is case-sensitive. Using the example above, the variable `result` would be different to `Result`. 

---
**IMPORTANT:** The general rule of thumb is any statement that is **NOT** "self-delimiting" is followed by a semicolon. For example, `let int result = num1 + num2;` requires a semicolon. Statements such as code blocks (delimited by `{` and `}`) or function calls `add(1, 2)` do **NOT** use semicolons and will result in a compile-time error if included. 

# Keywords
## `let`
**Purpose:** Used to initialise a variable and are typically accessible globally due to the nature of Bash and Batch.
**Syntax:**
```javascript
let <type> <variable_name> = <value>;
```
 **Description:** `let` supports two types: `int` and `str` for integers and strings, respectively. **Note:** The `int` type is technically a float during compilation. However, Bash and Batch do **NOT** support floating point numbers without workarounds.    
 **Example:** 
```javascript
let str var1 = "Am I cool?";
let int var2 = 1 + 6; /* Becomes 7 at Runtime */
let int var3 = 3 + var2; /* Becomes 10 at Runtime, (3 + 7) */

/* Note: Strings cannot be concatenated with + */
```

## `if`
**Purpose:** Used to branch code if a particular condition is true. 
**Syntax:** 
`if` standalone:
```javascript
if <type>(<condition>) {
	<statements>
}
```
`else if` branches: 
```javascript
if <type>(<condition>) {
	<statements>
} 
else if <type>(<condition>) {
	<statements>
} 
else {
	<statements>
}

```
 **Description:** `if` supports three types: `int`, `str` and `file` for integers, strings and files respectively. **Note:** The `file` type should only be used with **specific** functions to prevent compilation errors.
 **Example:**
```javascript
let int x = 1;
if int(x > 0) {
	print("x is greater than 0")
} 
else if int(x < 0) {
	print("x is less than 0")
} 
else {
	print("x is 0")
}

let str value = "This is a string";
if str(value == "This is a string") {
    print("Value is a string")
} 
else {
    print("value is not a string") 
}

/* Assume file.txt is a file in the working directory */
if file(exists("file.txt")) {
    print("File exists!")
} 
else {
    print("File does not exist!")
}
```

## `while`
**Purpose:** Used to repeat code if a particular condition is true. 
**Syntax:**
```javascript
while <type>(<condition>) {
	<statements>
}
```
 **Description:** `while` supports two types: `int` and `str` for integers and strings, respectively. **Note:** Batch has no native implementation of a while loop, so an alternative with jump conditions has been implemented.
 **Example:**
```javascript
let int x = 0;
while int(x < 100) {
	print("Current value of x: ", x)
	let int x = x + 1;
	print("secret_index_", x)
}
```

## `with`
**Purpose:** A compile-time statement that will only compile the nested code if that operating system is the compilation target.
**Syntax:**
```javascript
with <os> { 
	<statements>
}
```
**Description:** `with` supports two operating systems: `windows` and `linux`. *Can* be used in conjunction with variables *outside* the scope to reduce redundant code/values. 
**Example:**
```javascript
let str x = "I'm running on ";
with windows {
	print(x, "Windows!")
}

with linux {
	print(x, "Linux!")
}
```

## `|>` Raw Instruction
**Purpose:** Allows you to write shell code like `echo "${x}Linux!"` directly in **Rosella**. In other words, it allows you to write things Rosella doesn't support, like `for` loops. 
**Syntax:** 
```javascript
|> <raw_statement>;
```
**Description:** Highly recommended this is used in conjunction with `with <os> {...}` as Raw Instructions will **NOT** adapt to various operating systems or shells. Therefore, all Bash/Linux compatible Raw Instructions should be inside a `with linux` statement; the same goes for Batch/Windows inside a `with windows` statement.
**Example:**
```javascript
/* Note: Raw Instructions are ended if a ';' is found */
with linux {
	|> echo "${x}Linux!";
}
```

## Function Definition
**Purpose:** Allows you to create reusable blocks of code that can be called elsewhere in the program.
**Syntax:**
```javascript
fn <function_name>(<parameter1>, <parameter2>, ...) {
	<statements>
}
```
**Description:** Functions are defined using the `fn` keyword, followed by the function name and a list of parameters in parentheses. The code to be executed when the function is called is placed within the `{}` block. Parameters are treated as local variables within the function's scope. Arguments are optional and are not required for the function to be defined properly. 
**Example:**
```javascript
/* Defines a function that prints a greeting */
fn greet(name) {
	print("Hello, ", name, "!")
}

/* Defines a function with no arguments */
fn show_status() {
    print("System is running.")
}
```

## Function Calling
**Purpose:** To execute a previously defined function.
**Syntax:**
```javascript
<function_name>(<argument1>, <argument2>, ...)
```
**Description:** To call a function, you use its name followed by parentheses containing the values (arguments) you want to pass to its parameters. As per the general syntax rules, function calls do **NOT** end with a semicolon. Arguments are optional if the called function does not have arguments.
**Example:**
```javascript
/* Defines a function 'multiply' */
fn multiply(a, b) {
	let int product = a * b;
	print("The product is: ", product)
}

/* Calls the 'multiply' function with different arguments */
multiply(5, 10)  /* prints "The product is: 50" */
multiply(7, 3)   /* prints "The product is: 21" */
```

# Standard Functions
The following functions are part of the **Rosella** Standard Library. While functions can be defined with the names of these functions, at compile time, the function will be compiled differently (unless using `raw_instructions`). In this documentation, functions separated by `|`, for example `print(str) | echo` will produce the same output as `echo` is an alias. 

## `cd(path)`
**Purpose:** Changes the current working directory.
**Syntax:**
```javascript
cd(<path_parts>)
```
**Description:** Navigates the file system to the specified directory path. Each argument to `cd` is a part of the path; these are joined together to form the full path.
**Example:**
```javascript
/* Changes directory to "my_project/src" */
let str project_folder = "my_project";
cd(project_folder, "src")
```

## `print(str) | echo`
**Purpose:** Outputs text to the console.
**Syntax:**
```javascript
print(<argument1>, <argument2>, ...)
```
**Description:** Prints the given arguments to the standard output. It can take multiple string or variable arguments, which will be concatenated in the output.
**Example:**
```javascript
let str name = "World";
print("Hello, ", name, "!") /* prints "Hello, World!" */
```

## `make_dir(path) | mkdir`
**Purpose:** Creates a new directory.
**Syntax:**
```javascript
make_dir(<path_parts>)
```
**Description:** Creates a new directory at the specified path.
**Example:**
```javascript
/* Creates a directory named "new_folder" in the current directory */
make_dir("new_folder")
```

## `remove_dir(path) | rmdir`
**Purpose:** Deletes a directory and all of its contents.
**Syntax:**
```javascript
remove_dir(<path_parts>)
```
**Description:** This function is used to remove a directory, including all files and subdirectories within it. On Linux, this corresponds to `rm -r`, and on Windows, it uses `rmdir /s /q`. It's a forceful and recursive deletion.
**Example:**
```javascript
/* Removes the "build" directory inside the "my_project" folder */
let str project_name = "my_project";
remove_dir(project_name, "build")

/* Removes the "temp_files" directory in the current directory */
remove_dir("temp_files")
```

## `remove(path) | del`
**Purpose:** Deletes a file inside a directory.
**Syntax:**
```javascript
remove(<path_parts>)
```
**Description:** Removes the specified file.
**Example:**
```javascript
/* Deletes the file "unwanted_file.txt" */
remove("unwanted_file.txt")
```

## `path(str)`
**Purpose:** Constructs a file path for use in other functions.
**Syntax:**
```javascript
path(<part1>, <part2>, ...)
```
**Description:** This is a helper function used within other functions like `copy` and `move` to build a valid file path from multiple parts.
**Warning:** This function is **NOT** to be used by functions like `cd()`, `make_dir()` or `remove()` as it is already applied during compilation.
**Example:**
```javascript
/* This function is typically used nested within another function */
copy(
	path("source_folder", "file.txt"), 
	path("destination_folder", "file.txt")
)
```

## `copy(path1, path2) | cp`
**Purpose:** Copies a file from a source to a destination.
**Syntax:**
```javascript
copy(<source_path>, <destination_path>)
```
**Description:** Copies a file from the `source_path` to the `destination_path`. The `path()` function is used to construct the source and destination paths.
**Example:**
```javascript
/* Copies "file.txt" from "source_dir" to "dest_dir" */
copy(
	path("source_dir", "file.txt"), 
	path("dest_dir", "file.txt")
)
```

## `move(path1, path2) | mv`
**Purpose:** Moves or renames a file or directory.
**Syntax:**
```javascript
move(<source_path>, <destination_path>)
```
**Description:** Moves a file or directory from the `source_path` to the `destination_path`. This can also be used to rename a file or directory by specifying a new name in the `destination_path`. The `path()` function is used to construct the source and destination paths.
**Example:**
```javascript
/* Moves "document.txt" from "old_location" to "new_location" */
move(
	path("old_location", "document.txt"), 
	path("new_location", "document.txt")
)

/* Renames "old_name.txt" to "new_name.txt" in the current directory */
move(
	path("old_name.txt"), 
	path("new_name.txt")
)
```

## `write_file(path, content)`
**Purpose:** Writes string data to a file, overwriting the file if it already exists.
**Syntax:**
```javascript
write_file(path(<path_parts>), concat(<content>))
```
**Description:** Creates a new file at the specified path or completely overwrites an existing one before writing the new `content` to it. The first argument must be a `path()` function call to construct the destination path.
**Example:**
```javascript
let str config_data = "theme=dark\nfontSize=14";
/* Creates or overwrites config.ini with new settings */
write_file(
	path("settings", "config.ini"), 
	concat(config_data)
)
```

## `append_file(path, content)`
**Purpose:** Appends string data to the end of a file.
**Syntax:**
```javascript
append_file(path(<path_parts>), concat(<content>))
```
**Description:** Adds the given `content` to the end of the specified file. If the file does not exist, it will be created automatically. This is ideal for tasks like logging, where you need to add new lines without deleting existing data.
**Example:**
```javascript
let str log_entry = "User successfully logged in.\n";
/* Adds a new line to the activity log for today */
append_file(
	path("logs", "today.log"), 
	concat(log_entry)
)
```

## `get_cwd()`
**Purpose:** Gets the current working directory
**Syntax:**
```javascript
let str <name> = get_cwd();
``` 
**Description:** Assigns a variable to the path of the current working directory. It is not designed for use outside of `let` and should **NOT** be called by itself.
**Example:**
```javascript
let str cwd = get_cwd();
print(cwd)
```

## `read(prompt, variable)`
**Purpose:** Reads user input from the console and stores it in a variable.
**Syntax:**
```javascript
read(<prompt_string>, <variable_name>)
```
**Description:** Displays a `prompt_string` to the user and waits for them to enter text. The entered text is then assigned to the specified `variable_name`.
**Example:**
```javascript
/* 
Note: user_name does NOT need to be defined with let.
let str user_name = "";

The following code will work as expected.
*/
read("Please enter your name: ", user_name)
print("Hello, ", user_name)
```

## `exit(int)`
**Purpose:** Terminates the script with a specific exit code.
**Syntax:**
```javascript
exit(<exit_code>)
```
**Description:** Immediately stops the execution of the script and returns an `exit_code` to the operating system. An exit code of `0` typically indicates success, while any other number indicates an error.
**Example:**
```javascript
let int error_condition = 1;
if int(error_condition == 1) {
	print("An error occurred. Exiting.")
	exit(1)
}
```

## `exists(path)`
**Purpose:** Checks if a file or directory exists at the specified path.
**Syntax:**
```javascript
exists(<path_parts>)
```
**Description:** Returns a truthy value if the specified file or directory exists. This function is intended to be used within `if file()` conditions.
**Example:**
```javascript
if file(exists("config.txt")) {
	print("Configuration file found.")
} else {
	print("Configuration file not found.")
}
```

## `not_exists(path)`
**Purpose:** Checks if a file or directory does not exist at the specified path.
**Syntax:**
```javascript
not_exists(<path_parts>)
```
**Description:** Returns a truthy value if the specified file or directory does not exist. This is the logical opposite of `exists` and is used for convenience within `if file()` conditions.
**Example:**
```javascript
if file(not_exists("setup_complete.flag")) {
	print("Setup has not been completed yet.")
}
```

## `concat(str)`
**Purpose:** Concatenates multiple strings into one.
**Syntax:**
```javascript
concat(<string1>, <string2>, ...)
```
**Description:** Takes multiple string literals or string variables as arguments and returns a single string with all of them joined together.
**Example:**
```javascript
let str part1 = "Hello";
let str part2 = "Rosella";
let str combined = concat(part1, ", ", part2, "!");
print(combined) /* prints "Hello, Rosella!" */
```
