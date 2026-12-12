# Chapter 115 - Plan a Program Before Coding

| Previous: [Chapter 114 - Reject Invalid Input Before Use](114-reject-invalid-input-before-use.md) | [All chapters](../README.md) | Next: [Chapter 116 - Turn Requirements into Clear Logic](116-turn-requirements-into-clear-logic.md) |
| --- | --- | --- |

## Core idea

Problem solving starts by restating the requirement, identifying inputs and outputs, listing constraints, and choosing a sequence of steps. A small plan prevents coding against an unclear assumption and reveals which parts deserve separate functions.

## Example 1

```cpp
#include <iostream>
int main() { int minutes = 135; int hours = minutes / 60; int remainder = minutes % 60; std::cout << hours << " h " << remainder << " min\n"; }
```

Expected result: 2 h 15 min

## Example 2

```cpp
#include <iostream>
int main() { int a = 4, b = 7; int total = a + b; double average = total / 2.0; std::cout << average << '\n'; }
```

Expected result: 5.5

## Good habits

- Write a tiny example by hand first. Identify edge cases and decide how success or failure should appear to the user.
- Trace values and control flow before running a program.
- Test a normal case and a boundary or failure case that matters here.

## Solved review questions

1. **What should a plan identify before code is written?** The inputs, expected outputs, constraints, steps, and meaningful edge cases.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 2 h 15 min.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or failure condition before relying on the result.

## Solved coding challenge: Plan and implement a program that converts a number of seconds into minutes and remaining seconds.

**Task:** Plan and implement a program that converts a number of seconds into minutes and remaining seconds. One complete solution is:

```cpp
#include <iostream>
int main() { int seconds = 367; int minutes = seconds / 60; int remainder = seconds % 60; std::cout << minutes << " min " << remainder << " sec\n"; }
```

Expected result: 6 min 7 sec

| Previous: [Chapter 114 - Reject Invalid Input Before Use](114-reject-invalid-input-before-use.md) | [All chapters](../README.md) | Next: [Chapter 116 - Turn Requirements into Clear Logic](116-turn-requirements-into-clear-logic.md) |
| --- | --- | --- |

## References

- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines)
