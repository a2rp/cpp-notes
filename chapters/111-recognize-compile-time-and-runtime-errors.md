# Chapter 111 - Recognize Compile-Time and Runtime Errors

| Previous: [Chapter 110 - Represent and Format Dates](110-represent-and-format-dates.md) | [All chapters](../README.md) | Next: [Chapter 112 - Trace a Bug with a Debugging Routine](112-trace-a-bug-with-a-debugging-routine.md) |
| --- | --- | --- |

## Core idea

A syntax or type error prevents a program from compiling. A linker error happens when required definitions cannot be connected. A runtime error occurs while the program runs; a logical error runs but produces the wrong result. Different error classes need different debugging steps.

## Example 1

```cpp
#include <iostream>
int main() { int total = 4; // A type mismatch would be diagnosed at compile time if assigned text.
    std::cout << total << '\n';
}
```

Expected result: 4

## Example 2

```cpp
#include <iostream>
int main() { int width = 5, height = 3; int wrongArea = width + height; std::cout << wrongArea << '\n'; }
```

Expected result: 8, a logical error because area should be 15

## Good habits

- Read the first useful compiler diagnostic and source location. Do not change unrelated code until you can explain the failure.
- Trace values and control flow before running a program.
- Test a normal case and a boundary or failure case that matters here.

## Solved review questions

1. **How is a logical error different from a compile error?** A logical error still produces a running program, but the behavior or result is wrong.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 4.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or failure condition before relying on the result.

## Solved coding challenge: Fix a deliberate logical mistake where a rectangle's area is calculated with addition instead of multiplication.

**Task:** Fix a deliberate logical mistake where a rectangle's area is calculated with addition instead of multiplication. One complete solution is:

```cpp
#include <iostream>
int main() { int width = 5, height = 3; int area = width * height; std::cout << area << '\n'; }
```

Expected result: 15

| Previous: [Chapter 110 - Represent and Format Dates](110-represent-and-format-dates.md) | [All chapters](../README.md) | Next: [Chapter 112 - Trace a Bug with a Debugging Routine](112-trace-a-bug-with-a-debugging-routine.md) |
| --- | --- | --- |

## References

- [C++ Core Guidelines: error handling](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-errors)
