# Chapter 110 - Represent and Format Dates

| Previous: [Chapter 109 - Persist Data in Files](109-persist-data-in-files.md) | [All chapters](../README.md) | Next: [Chapter 111 - Recognize Compile-Time and Runtime Errors](111-recognize-compile-time-and-runtime-errors.md) |
| --- | --- | --- |

## Core idea

C++ date and time facilities can represent calendar dates and clock times. With C++20, `<chrono>` provides calendar types such as `year_month_day` and formatting support depends on the standard library implementation. For introductory output, use a clear representation and validate date components before treating them as valid.

## Example 1

```cpp
#include <chrono>
#include <iostream>
int main() { using namespace std::chrono; year_month_day today{year{2026}, month{12}, day{6}}; std::cout << int(today.year()) << '-' << unsigned(today.month()) << '-' << unsigned(today.day()) << '\n'; }
```

Expected result: 2026-12-6

## Example 2

```cpp
#include <chrono>
#include <iostream>
int main() { using namespace std::chrono; year_month_day date{year{2024}, month{2}, day{29}}; std::cout << date.ok() << '\n'; }
```

Expected result: 1

## Good habits

- A date is not just three integers: month lengths and leap years matter. Be explicit about the C++ standard and library support required by an example.
- Trace values and control flow before running a program.
- Test a normal case and a boundary or failure case that matters here.

## Solved review questions

1. **What does year_month_day::ok check?** It checks whether the stored year, month, and day form a valid calendar date.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 2026-12-6.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or failure condition before relying on the result.

## Solved coding challenge: Represent a valid leap day and print its year, month, and day as separate numeric parts.

**Task:** Represent a valid leap day and print its year, month, and day as separate numeric parts. One complete solution is:

```cpp
#include <chrono>
#include <iostream>
int main() { using namespace std::chrono; year_month_day leap{year{2024}, month{2}, day{29}}; if (leap.ok()) std::cout << int(leap.year()) << ' ' << unsigned(leap.month()) << ' ' << unsigned(leap.day()) << '\n'; }
```

Expected result: 2024 2 29

| Previous: [Chapter 109 - Persist Data in Files](109-persist-data-in-files.md) | [All chapters](../README.md) | Next: [Chapter 111 - Recognize Compile-Time and Runtime Errors](111-recognize-compile-time-and-runtime-errors.md) |
| --- | --- | --- |

## References

- [Chrono library](https://en.cppreference.com/w/cpp/chrono)
