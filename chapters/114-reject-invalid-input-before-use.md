# Chapter 114 - Reject Invalid Input Before Use

| Previous: [Chapter 113 - Handle Exceptional Conditions with Exceptions](113-handle-exceptional-conditions-with-exceptions.md) | [All chapters](../README.md) | Next: [Chapter 115 - Plan a Program Before Coding](115-plan-a-program-before-coding.md) |
| --- | --- | --- |

## Core idea

Input validation checks data at the boundary before the program relies on it. With `std::cin`, test extraction, clear the error state when recovering, and discard invalid input as needed. Validate semantic constraints such as ranges separately from parsing.

## Example 1

```cpp
#include <iostream>
int main() { int age; std::cout << "Age: "; if (!(std::cin >> age)) { std::cerr << "Enter a whole number\n"; return 1; } if (age < 0 || age > 130) { std::cerr << "Age is out of range\n"; return 1; } std::cout << "Accepted\n"; }
```

Expected result: Valid integer from 0 to 130: Accepted

## Example 2

```cpp
#include <iostream>
int main() { double price = 12.5; int quantity = 3; if (price >= 0 && quantity >= 0) std::cout << price * quantity << '\n'; }
```

Expected result: 37.5

## Good habits

- Do not silently convert malformed input into a plausible value. Explain what failed and allow a bounded retry or exit.
- Trace values and control flow before running a program.
- Test a normal case and a boundary or failure case that matters here.

## Solved review questions

1. **Why are parsing and range validation separate checks?** Parsing checks whether input has the expected form; range validation checks whether the parsed value makes sense.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: Valid integer from 0 to 130: Accepted.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or failure condition before relying on the result.

## Solved coding challenge: Read a whole number and reject negative values before calculating a square.

**Task:** Read a whole number and reject negative values before calculating a square. One complete solution is:

```cpp
#include <iostream>
int main() { int value; if (!(std::cin >> value)) { std::cerr << "Expected an integer\n"; return 1; } if (value < 0) { std::cerr << "Use a non-negative integer\n"; return 1; } std::cout << value * value << '\n'; }
```

Expected result: Input 6 produces 36; negative input is rejected

| Previous: [Chapter 113 - Handle Exceptional Conditions with Exceptions](113-handle-exceptional-conditions-with-exceptions.md) | [All chapters](../README.md) | Next: [Chapter 115 - Plan a Program Before Coding](115-plan-a-program-before-coding.md) |
| --- | --- | --- |

## References

- [C++ Core Guidelines: preconditions](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rf-pre)
