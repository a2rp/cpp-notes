# Chapter 083 - Pass Array Data into a Function

| Previous: [Chapter 082 - Let a Function Update a Caller's Value](082-let-a-function-update-a-callers-value.md) | [All chapters](../README.md) | Next: [Chapter 084 - Share Records with Function Interfaces](084-share-records-with-function-interfaces.md) |
| --- | --- | --- |

## Core idea

A traditional array parameter is adjusted to a pointer, so its original length is not available inside the function. Pass the count separately, or prefer std::array or std::vector when the size should travel with the data.

## Example 1

```cpp
#include <iostream>
int total(const int values[], int count) { int sum = 0; for (int i = 0; i < count; ++i) sum += values[i]; return sum; }
int main() { int scores[] = {8, 7, 10}; std::cout << total(scores, 3) << '\n'; }
```

Expected result: 25

## Example 2

```cpp
#include <array>
#include <iostream>
int main() { std::array<int, 4> temps{18, 20, 19, 21}; for (int value : temps) std::cout << value << ' '; }
```

Expected result: 18 20 19 21

## Good habits

- Do not use sizeof on an array parameter to infer the caller's array length. Check for an empty collection before reading its first element.
- Trace values and control flow before running a program.
- Test an ordinary input and a boundary case that matters to this topic.

## Solved review questions

1. **Why does a raw array function need a count?** An array parameter behaves like a pointer and carries no element count.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea, and its expected result is 25.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Find the smallest value in a non-empty four-element array.

**Task:** Find the smallest value in a non-empty four-element array. The complete solution is:

```cpp
#include <iostream>
int smallest(const int values[], int count) { int result = values[0]; for (int i = 1; i < count; ++i) if (values[i] < result) result = values[i]; return result; }
int main() { int values[] = {12, 4, 9, 6}; std::cout << smallest(values, 4) << '\n'; }
```

Expected result: 4

| Previous: [Chapter 082 - Let a Function Update a Caller's Value](082-let-a-function-update-a-callers-value.md) | [All chapters](../README.md) | Next: [Chapter 084 - Share Records with Function Interfaces](084-share-records-with-function-interfaces.md) |
| --- | --- | --- |

## References

- [Function parameters and arrays](https://en.cppreference.com/w/cpp/language/array)
