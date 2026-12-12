# Chapter 004 - Read the Shape of a C++ Program

| Previous: [Chapter 003 - Set Up and Run a C++ Program](003-set-up-and-run-a-cpp-program.md) | [All chapters](../README.md) | Next: [Chapter 005 - Give Each Statement a Clear Job](005-give-each-statement-a-clear-job.md) |
| --- | --- | --- |

## The basic structure

A small C++ program is built from declarations and statements. A statement is an instruction, and most simple statements end with a semicolon. Braces group statements into a block. The `main` function is the entry point of an executable program.

```cpp
#include <iostream>

int main() {
    int score = 12;
    std::cout << "Score: " << score << '\n';
    return 0;
}
```

The include directive is processed before compilation of the program body. `int score = 12;` declares an integer variable and initializes it. The output line is an expression statement. Each semicolon ends one statement; braces mark the function body.

Names are case-sensitive: `score`, `Score`, and `SCORE` are three different identifiers. A function can return a value to its caller. In a program's `main`, returning zero conventionally means success.

## Blocks and indentation

Indentation does not change C++ meaning, but it helps people see which statements belong together. Keep related statements inside the same braces and indent consistently:

```cpp
#include <iostream>

int main() {
    int boxes = 3;
    int itemsPerBox = 4;
    int totalItems = boxes * itemsPerBox;

    std::cout << "Total items: " << totalItems << '\n';
    return 0;
}
```

The output is `Total items: 12`. The blank line separates calculation from display for readability. It has no effect on execution.

## Common syntax slips

- Missing a semicolon after a declaration or statement.
- Using parentheses or braces in the wrong place.
- Typing a name with different capitalization from its declaration.
- Forgetting to include the header that declares a library feature.

When an error appears on one line, inspect the line before it too. A missing semicolon may cause a later line to be reported as the problem.

## Solved review questions

1. **What do braces do around `main`?** They mark the function's body.
2. **Are `total` and `Total` the same C++ identifier?** No. C++ is case-sensitive.
3. **Does a blank line change the result?** No. It is formatting for readers.

## Solved exercises

1. **Exercise: How many statements are in the example's body before the closing brace?** Four: two declarations, one output statement, and the return statement.
2. **Exercise: Find the missing punctuation: `int level = 4`** Add a semicolon: `int level = 4;`.

## Solved coding challenge: Build a receipt line

Declare a quantity and unit price, calculate the total, and print a readable receipt line.

```cpp
#include <iostream>

int main() {
    int quantity = 3;
    double unitPrice = 2.50;
    double total = quantity * unitPrice;

    std::cout << quantity << " notebooks at " << unitPrice
              << " each = " << total << '\n';
    return 0;
}
```

With these values, the total is `7.5`. The line break inside the output expression is only source formatting; it does not split the output into separate lines.

| Previous: [Chapter 003 - Set Up and Run a C++ Program](003-set-up-and-run-a-cpp-program.md) | [All chapters](../README.md) | Next: [Chapter 005 - Give Each Statement a Clear Job](005-give-each-statement-a-clear-job.md) |
| --- | --- | --- |
## References

- [The main function](https://en.cppreference.com/w/cpp/language/main_function)
