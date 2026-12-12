# Chapter 088 - Solve a Problem by Calling the Function Again

| Previous: [Chapter 087 - Understand Local and Global Scope](087-understand-local-and-global-scope.md) | [All chapters](../README.md) | Next: [Chapter 089 - Create a Small Lambda Function](089-create-a-small-lambda-function.md) |
| --- | --- | --- |

## Core idea

Recursion is when a function calls itself on a smaller problem. A correct recursive function needs a base case that stops and a recursive step that makes progress toward it. Deep recursion can use substantial call stack, so a loop may be safer for large inputs.

## Example 1

```cpp
#include <iostream>
int sumTo(int n) { if (n <= 0) return 0; return n + sumTo(n - 1); }
int main() { std::cout << sumTo(4) << '\n'; }
```

Expected result: 10

## Example 2

```cpp
#include <iostream>
int factorial(int n) { if (n <= 1) return 1; return n * factorial(n - 1); }
int main() { std::cout << factorial(5) << '\n'; }
```

Expected result: 120

## Good habits

- Test the base case first, then trace a small input by hand. Confirm every recursive call moves closer to stopping.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **What two parts prevent a recursive function from running forever?** A base case and a recursive step that makes progress toward that base case.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 10.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Write a recursive function that counts down from a positive number and prints each value.

**Task:** Write a recursive function that counts down from a positive number and prints each value. One complete solution is:

```cpp
#include <iostream>
void countdown(int n) { if (n <= 0) { std::cout << "Go!\n"; return; } std::cout << n << ' '; countdown(n - 1); }
int main() { countdown(3); }
```

Expected result: 3 2 1 Go!

| Previous: [Chapter 087 - Understand Local and Global Scope](087-understand-local-and-global-scope.md) | [All chapters](../README.md) | Next: [Chapter 089 - Create a Small Lambda Function](089-create-a-small-lambda-function.md) |
| --- | --- | --- |

## References

- [Recursion](https://en.cppreference.com/w/cpp/language/recursion)
