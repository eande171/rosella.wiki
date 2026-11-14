# Rosella

Rosella is a small scripting language that compiles to **Batch** for Windows and **Bash** for Linux. You write one script with C-style syntax, and the compiler writes a `.bat` or `.sh` file that behaves the same way on either system.

```csharp
let str name = read("Name: ");
for int i in range(1, 4) {
    print(i, ". Hello ", name);
}
```

You can try it without installing anything in the [playground](https://eande171.github.io/rosella/demo/).

## Why Rosella?

Batch and Bash solve the same problems in very different ways, and each has its own traps. Rosella checks your script before anything runs, reports mistakes with a line and column, and writes Batch and Bash that print the same text and exit with the same code.

## Pages

- [Getting Started](Getting-Started): install the compiler and write your first script.
- [Language Reference](Language-Reference): everything the language can do, with the Batch and Bash each example compiles to.
- [CLI Reference](Rosella-CLI-Reference): the `rosella` command and its options.
- [Examples](Examples): complete scripts you can copy.
- [Batch and Bash Differences](Differences): the few places where the two shells still behave differently.
- [How It Works](How-It-Works): what the compiler does and how it keeps Batch and Bash in step.
- [Contributing](Contributing): building, testing and changing Rosella.

Every example on this wiki was compiled with Rosella 0.2.0 and run in Bash on Linux, Git Bash and Windows `cmd`, and printed the same thing in all three.
