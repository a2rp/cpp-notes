# Chapter 050 - Combine Decisions with Logical Tests

| Previous: [Chapter 049 - Place One Decision Inside Another](049-place-one-decision-inside-another.md) | [All chapters](../README.md) | Next: [Chapter 051 - Turn a Practical Rule into a Decision](051-turn-a-practical-rule-into-a-decision.md) |
| --- | --- | --- |

## Core idea

Use if and else to choose a path. Order multi-case tests carefully, use braces for branch bodies, and make fallback behavior clear. A switch is useful for discrete constant choices.
Apply this idea to **combine decisions with logical tests**. Trace the values in each expression and predict the result before running the program. Change one value at a time, rebuild, and explain what changed.

## Example 1

```cpp
#include <iostream>
int main() {
    int choice = 2;
    switch (choice) {
        case 1: std::cout << "Start"; break;
        case 2: std::cout << "Settings"; break;
        default: std::cout << "Unknown";
    }
}
```

Expected result: Settings

## Example 2

```cpp
#include <iostream>
int main() {
    int score = 84;
    if (score >= 80) std::cout << "Excellent";
    else if (score >= 50) std::cout << "Passed";
    else std::cout << "Try again";
}
```

Expected result: Excellent

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check edge cases such as zero, empty input, and first or last valid positions.
- Read compiler warnings and fix the problems you understand.

## Solved review questions

1. **What is the key idea?** The example applies combine decisions with logical tests
 to a C++ program.
2. **What should you predict before running an example?** Its result and the values each operation uses.
3. **Why change one input at a time?** It reveals which value caused the output to change.

## Solved exercises

1. **Exercise: What does Example 1 show?** It applies this chapter idea; expected result: Settings.
2. **Exercise: How can you test another case?** Change one initializer, run again, and trace its effect on the result.

## Solved coding challenge: Demonstrate combine decisions with logical tests


Write a compact program that demonstrates the topic. One complete solution is:

```cpp
#include <iostream>
int main() {
    int choice = 2;
    switch (choice) {
        case 1: std::cout << "Start"; break;
        case 2: std::cout << "Settings"; break;
        default: std::cout << "Unknown";
    }
}
```

Expected result: Settings
. Change an input or initializer and verify the new result.

| Previous: [Chapter 049 - Place One Decision Inside Another](049-place-one-decision-inside-another.md) | [All chapters](../README.md) | Next: [Chapter 051 - Turn a Practical Rule into a Decision](051-turn-a-practical-rule-into-a-decision.md) |
| --- | --- | --- |




## References

- [Logical operators](https://en.cppreference.com/w/cpp/language/operator_logical)
