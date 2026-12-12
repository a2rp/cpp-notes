# Chapter 077 - Break a Program into Reusable Functions

| Previous: [Chapter 076 - Manage Ownership with Smart Pointers](076-manage-ownership-with-smart-pointers.md) | [All chapters](../README.md) | Next: [Chapter 078 - Pass Information into a Function](078-pass-information-into-a-function.md) |
| --- | --- | --- |

## Core idea

A function gives a named job to reusable code. Its declaration describes the name and types; its definition supplies the body; a call runs that body. Keep each function focused so its purpose is easy to name.

## Example 1

```cpp
#include <iostream>
void printWelcome() { std::cout << "Welcome to the garden shop\n"; }
int main() { printWelcome(); }
```

Expected result: Welcome to the garden shop

## Example 2

```cpp
#include <iostream>
int square(int number) { return number * number; }
int main() { std::cout << square(6) << '\n'; }
```

Expected result: 36

## Good habits

- Use a clear verb for the function name. Return computed information instead of printing it when callers may need to reuse the result.
- Trace values and control flow before running a program.
- Test an ordinary input and a boundary case that matters to this topic.

## Solved review questions

1. **What does a function call do?** It runs the function body, then execution continues after the call.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea, and its expected result is Welcome to the garden shop.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Write a function that prints two menu options, then call it from main.

**Task:** Write a function that prints two menu options, then call it from main. The complete solution is:

```cpp
#include <iostream>
void printMenu() { std::cout << "1. View plants\n2. Exit\n"; }
int main() { printMenu(); }
```

Expected result: 1. View plants; 2. Exit

| Previous: [Chapter 076 - Manage Ownership with Smart Pointers](076-manage-ownership-with-smart-pointers.md) | [All chapters](../README.md) | Next: [Chapter 078 - Pass Information into a Function](078-pass-information-into-a-function.md) |
| --- | --- | --- |

## References

- [Functions](https://en.cppreference.com/w/cpp/language/functions)
