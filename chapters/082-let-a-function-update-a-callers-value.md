# Chapter 082 - Let a Function Update a Caller's Value

| Previous: [Chapter 081 - Return a Result to the Caller](081-return-a-result-to-the-caller.md) | [All chapters](../README.md) | Next: [Chapter 083 - Pass Array Data into a Function](083-pass-array-data-into-a-function.md) |
| --- | --- | --- |

## Core idea

A reference parameter aliases the caller's object, so assignment through it updates the original. Use const T& for larger read-only inputs and T& only when mutation is intentional. The interface should make that effect visible.

## Example 1

```cpp
#include <iostream>
void addBonus(int& score) { score += 5; }
int main() { int score = 80; addBonus(score); std::cout << score << '\n'; }
```

Expected result: 85

## Example 2

```cpp
#include <iostream>
#include <string>
void showName(const std::string& name) { std::cout << name << '\n'; }
int main() { std::string student = "Ravi"; showName(student); }
```

Expected result: Ravi

## Good habits

- References must bind to existing objects. Use a return value when it explains the result more clearly than hidden mutation.
- Trace values and control flow before running a program.
- Test an ordinary input and a boundary case that matters to this topic.

## Solved review questions

1. **Why use const T& for a read-only string?** It avoids copying the string and prevents the function from changing the caller's object through that parameter.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea, and its expected result is 85.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Swap two integers using reference parameters.

**Task:** Swap two integers using reference parameters. The complete solution is:

```cpp
#include <iostream>
void swapValues(int& left, int& right) { int temporary = left; left = right; right = temporary; }
int main() { int a = 3, b = 9; swapValues(a, b); std::cout << a << ' ' << b << '\n'; }
```

Expected result: 9 3

| Previous: [Chapter 081 - Return a Result to the Caller](081-return-a-result-to-the-caller.md) | [All chapters](../README.md) | Next: [Chapter 083 - Pass Array Data into a Function](083-pass-array-data-into-a-function.md) |
| --- | --- | --- |

## References

- [Reference parameters](https://en.cppreference.com/w/cpp/language/reference)
