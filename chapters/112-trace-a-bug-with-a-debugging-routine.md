# Chapter 112 - Trace a Bug with a Debugging Routine

| Previous: [Chapter 111 - Recognize Compile-Time and Runtime Errors](111-recognize-compile-time-and-runtime-errors.md) | [All chapters](../README.md) | Next: [Chapter 113 - Handle Exceptional Conditions with Exceptions](113-handle-exceptional-conditions-with-exceptions.md) |
| --- | --- | --- |

## Core idea

Debugging is a repeatable process: reproduce the problem, reduce it to a small case, inspect values, form a hypothesis, change one thing, then verify both the fix and nearby behavior. A debugger can pause at breakpoints and inspect variables step by step.

## Example 1

```cpp
#include <iostream>
int main() { int price = 40, quantity = 3; int total = price * quantity; std::cout << "price=" << price << " quantity=" << quantity << " total=" << total << '\n'; }
```

Expected result: price=40 quantity=3 total=120

## Example 2

```cpp
#include <iostream>
int main() { int values[] = {4, 7, 9}; for (int i = 0; i < 3; ++i) std::cout << i << ':' << values[i] << '\n'; }
```

Expected result: 0:4; 1:7; 2:9

## Good habits

- Prefer a minimal failing example and meaningful names. Temporary logging is useful, but remove noisy diagnostics after the cause is understood.
- Trace values and control flow before running a program.
- Test a normal case and a boundary or failure case that matters here.

## Solved review questions

1. **Why change one thing at a time while debugging?** It lets you connect a change to its effect and avoids introducing unrelated causes.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: price=40 quantity=3 total=120.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or failure condition before relying on the result.

## Solved coding challenge: Debug a total that mistakenly omits the final item by tracing index and accumulator values.

**Task:** Debug a total that mistakenly omits the final item by tracing index and accumulator values. One complete solution is:

```cpp
#include <iostream>
int main() { int values[] = {2, 3, 5}; int total = 0; for (int i = 0; i < 3; ++i) { total += values[i]; std::cout << "after " << i << ": " << total << '\n'; } }
```

Expected result: after 0: 2; after 1: 5; after 2: 10

| Previous: [Chapter 111 - Recognize Compile-Time and Runtime Errors](111-recognize-compile-time-and-runtime-errors.md) | [All chapters](../README.md) | Next: [Chapter 113 - Handle Exceptional Conditions with Exceptions](113-handle-exceptional-conditions-with-exceptions.md) |
| --- | --- | --- |

## References

- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
