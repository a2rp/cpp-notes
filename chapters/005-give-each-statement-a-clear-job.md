# Chapter 005 - Give Each Statement a Clear Job

| Previous: [Chapter 004 - Read the Shape of a C++ Program](004-read-the-shape-of-a-cpp-program.md) | [All chapters](../README.md) | Next: [Chapter 006 - Send Useful Messages to the Console](006-send-useful-messages-to-the-console.md) |
| --- | --- | --- |

## Statements are complete instructions

A statement tells C++ to do something, such as declare a variable, assign a value, call a function, or return from a function. Most statements end with a semicolon. Expressions can appear inside statements: `subtotal + tax` computes a value, while `total = subtotal + tax;` assigns that value and forms a statement.

```cpp
#include <iostream>

int main() {
    int subtotal = 18;
    int tax = 2;
    int total = subtotal + tax;
    std::cout << "Total: " << total << '\n';
    return 0;
}
```

The program executes these statements in order. First it initializes `subtotal`, then `tax`, then calculates `total`, and finally displays it. The output is `Total: 20`.

## Compound statements and scope

Braces combine statements into a compound statement, also called a block. Functions and control structures use blocks. A variable declared inside a block is local to that block and is not usable after its closing brace.

```cpp
#include <iostream>

int main() {
    int itemCount = 2;
    {
        int bonusItems = 1;
        std::cout << itemCount + bonusItems << '\n';
    }
    return 0;
}
```

This prints `3`. `bonusItems` exists only inside the inner braces. Keeping temporary values local reduces accidental use elsewhere.

## Statements are not the same as lines

Formatting can place a statement across several source lines, or place several short statements on one line. Prefer one logical statement per line while learning. It is easier to find missing semicolons and inspect program flow.

```cpp
int width = 4;
int height = 6;
int area = width * height;
```

Each line above is a separate declaration statement. The blank lines and indentation in source code help people read; semicolons and braces define the structure.

## Solved review questions

1. **What punctuation usually ends a simple statement?** A semicolon.
2. **What does a pair of braces create?** A block that groups statements and establishes a scope.
3. **In what order does the first example execute?** It initializes two inputs, calculates the total, prints it, then returns from `main`.

## Solved exercises

1. **Exercise: What is the output of the first example?** `Total: 20`.
2. **Exercise: Can code after the inner closing brace use `bonusItems`?** No. Its scope ended with the inner block.

## Solved coding challenge: Calculate a rectangle

Write separate statements to store two side lengths, calculate the perimeter, and display the result.

```cpp
#include <iostream>

int main() {
    int width = 5;
    int height = 3;
    int perimeter = 2 * (width + height);
    std::cout << "Perimeter: " << perimeter << '\n';
    return 0;
}
```

The result is `Perimeter: 16`. Each statement has one clear job, which makes the calculation easy to review.

| Previous: [Chapter 004 - Read the Shape of a C++ Program](004-read-the-shape-of-a-cpp-program.md) | [All chapters](../README.md) | Next: [Chapter 006 - Send Useful Messages to the Console](006-send-useful-messages-to-the-console.md) |
| --- | --- | --- |
## References

- [Statements](https://en.cppreference.com/w/cpp/language/statements)
