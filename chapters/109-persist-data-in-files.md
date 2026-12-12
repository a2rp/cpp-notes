# Chapter 109 - Persist Data in Files

| Previous: [Chapter 108 - Write Type-Independent Functions and Classes](108-write-type-independent-functions-and-classes.md) | [All chapters](../README.md) | Next: [Chapter 110 - Represent and Format Dates](110-represent-and-format-dates.md) |
| --- | --- | --- |

## Core idea

File streams let a program read or write data that lasts beyond one run. Use `std::ofstream` to write, `std::ifstream` to read, and `std::fstream` for both. Check stream state after opening and after operations, and choose whether you intend to replace or append.

## Example 1

```cpp
#include <fstream>
#include <iostream>
int main() { std::ofstream out("notes.txt"); if (!out) { std::cerr << "open failed\n"; return 1; } out << "Review functions\n"; }
```

Expected result: Writes one line to notes.txt

## Example 2

```cpp
#include <fstream>
#include <iostream>
#include <string>
int main() { std::ifstream in("notes.txt"); std::string line; if (std::getline(in, line)) std::cout << line << '\n'; }
```

Expected result: Review functions

## Good habits

- Use RAII streams so they close automatically. Never assume a relative path points where you expect; it is relative to the program's working directory.
- Trace values and control flow before running a program.
- Test a normal case and a boundary or failure case that matters here.

## Solved review questions

1. **Why check a file stream after opening?** The file may be missing, inaccessible, or the path may be wrong; a failed stream cannot perform the expected operation.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: Writes one line to notes.txt.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or failure condition before relying on the result.

## Solved coding challenge: Write a number to a file, reopen it, and read that number back.

**Task:** Write a number to a file, reopen it, and read that number back. One complete solution is:

```cpp
#include <fstream>
#include <iostream>
int main() { { std::ofstream out("count.txt"); out << 42; } std::ifstream in("count.txt"); int count = 0; if (in >> count) std::cout << count << '\n'; else std::cerr << "read failed\n"; }
```

Expected result: 42

| Previous: [Chapter 108 - Write Type-Independent Functions and Classes](108-write-type-independent-functions-and-classes.md) | [All chapters](../README.md) | Next: [Chapter 110 - Represent and Format Dates](110-represent-and-format-dates.md) |
| --- | --- | --- |

## References

- [File stream classes](https://en.cppreference.com/w/cpp/io/basic_fstream)
