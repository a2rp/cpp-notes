# Chapter 117 - Test Cases That Reveal Mistakes

| Previous: [Chapter 116 - Turn Requirements into Clear Logic](116-turn-requirements-into-clear-logic.md) | [All chapters](../README.md) | Next: [Chapter 118 - Build a Small C++ Project from Parts](118-build-a-small-cpp-project-from-parts.md) |
| --- | --- | --- |

## Core idea

A test case gives known inputs and an expected result. Use normal cases, boundaries, invalid cases, and combinations that exercise each branch. Tests make intended behavior repeatable and reveal regressions after a change.

## Example 1

```cpp
#include <cassert>
int clampScore(int score) { if (score < 0) return 0; if (score > 100) return 100; return score; }
int main() { assert(clampScore(50) == 50); assert(clampScore(-1) == 0); assert(clampScore(101) == 100); }
```

Expected result: All assertions pass

## Example 2

```cpp
#include <cassert>
bool isWeekend(int day) { return day == 6 || day == 7; }
int main() { assert(!isWeekend(5)); assert(isWeekend(6)); assert(isWeekend(7)); }
```

Expected result: All assertions pass

## Good habits

- Choose tests from the rules, not just from examples in the implementation. A test should fail when the behavior is wrong.
- Trace values and control flow before running a program.
- Test a normal case and a boundary or failure case that matters here.

## Solved review questions

1. **Why test values at a boundary?** Off-by-one errors often appear exactly where a rule changes from one outcome to another.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: All assertions pass.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or failure condition before relying on the result.

## Solved coding challenge: Test a function that returns whether a temperature is in the inclusive range 18 to 26.

**Task:** Test a function that returns whether a temperature is in the inclusive range 18 to 26. One complete solution is:

```cpp
#include <cassert>
bool comfortable(int c) { return c >= 18 && c <= 26; }
int main() { assert(!comfortable(17)); assert(comfortable(18)); assert(comfortable(22)); assert(comfortable(26)); assert(!comfortable(27)); }
```

Expected result: All five assertions pass

| Previous: [Chapter 116 - Turn Requirements into Clear Logic](116-turn-requirements-into-clear-logic.md) | [All chapters](../README.md) | Next: [Chapter 118 - Build a Small C++ Project from Parts](118-build-a-small-cpp-project-from-parts.md) |
| --- | --- | --- |

## References

- [C++ Core Guidelines: testing](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-testing)
