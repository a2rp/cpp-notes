# Chapter 078 - Pass Information into a Function

| Previous: [Chapter 077 - Break a Program into Reusable Functions](077-break-a-program-into-reusable-functions.md) | [All chapters](../README.md) | Next: [Chapter 079 - Give Parameters Useful Defaults](079-give-parameters-useful-defaults.md) |
| --- | --- | --- |

## Core idea

A parameter is a named typed input in a function definition. An argument is the value supplied by a call. Ordinary value parameters receive copies, so changing one does not change the caller's variable.

## Example 1

```cpp
#include <iostream>
#include <string>
void greet(const std::string& name) { std::cout << "Hello, " << name << "!\n"; }
int main() { greet("Mira"); }
```

Expected result: Hello, Mira!

## Example 2

```cpp
#include <iostream>
int add(int left, int right) { return left + right; }
int main() { std::cout << add(12, 8) << '\n'; }
```

Expected result: 20

## Good habits

- Use parameter names that explain each input. Keep argument order and types aligned with the declaration.
- Trace values and control flow before running a program.
- Test an ordinary input and a boundary case that matters to this topic.

## Solved review questions

1. **How is a parameter different from an argument?** The parameter is the named input in the function; the argument is the value passed by the caller.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea, and its expected result is Hello, Mira!.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Print a product label and stock count using two parameters.

**Task:** Print a product label and stock count using two parameters. The complete solution is:

```cpp
#include <iostream>
#include <string>
void showStock(const std::string& item, int count) { std::cout << item << ": " << count << " in stock\n"; }
int main() { showStock("Tea", 14); }
```

Expected result: Tea: 14 in stock

| Previous: [Chapter 077 - Break a Program into Reusable Functions](077-break-a-program-into-reusable-functions.md) | [All chapters](../README.md) | Next: [Chapter 079 - Give Parameters Useful Defaults](079-give-parameters-useful-defaults.md) |
| --- | --- | --- |

## References

- [Function parameters](https://en.cppreference.com/w/cpp/language/function)
