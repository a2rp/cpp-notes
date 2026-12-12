# Chapter 079 - Give Parameters Useful Defaults

| Previous: [Chapter 078 - Pass Information into a Function](078-pass-information-into-a-function.md) | [All chapters](../README.md) | Next: [Chapter 080 - Coordinate Multiple Function Inputs](080-coordinate-multiple-function-inputs.md) |
| --- | --- | --- |

## Core idea

A default argument supplies a value when a call omits a trailing argument. A caller can use the default or pass a replacement. Put defaults in one visible declaration and do not repeat them in a separate definition.

## Example 1

```cpp
#include <iostream>
#include <string>
void printReceipt(const std::string& item, int quantity = 1) { std::cout << item << " x " << quantity << '\n'; }
int main() { printReceipt("Notebook"); printReceipt("Pen", 3); }
```

Expected result: Notebook x 1; Pen x 3

## Example 2

```cpp
#include <iostream>
double shipping(double subtotal, double rate = 0.05) { return subtotal * rate; }
int main() { std::cout << shipping(200) << '\n' << shipping(200, 0.10) << '\n'; }
```

Expected result: 10; 20

## Good habits

- Default only inputs with a sensible value. Parameters with defaults must follow required parameters.
- Trace values and control flow before running a program.
- Test an ordinary input and a boundary case that matters to this topic.

## Solved review questions

1. **Why must defaulted parameters trail required parameters?** Otherwise a supplied argument after an omitted one would be ambiguous.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea, and its expected result is Notebook x 1; Pen x 3.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Give a greeting function a default name Guest and allow an override.

**Task:** Give a greeting function a default name Guest and allow an override. The complete solution is:

```cpp
#include <iostream>
#include <string>
void greet(const std::string& name = "Guest") { std::cout << "Welcome, " << name << '\n'; }
int main() { greet(); greet("Asha"); }
```

Expected result: Welcome, Guest; Welcome, Asha

| Previous: [Chapter 078 - Pass Information into a Function](078-pass-information-into-a-function.md) | [All chapters](../README.md) | Next: [Chapter 080 - Coordinate Multiple Function Inputs](080-coordinate-multiple-function-inputs.md) |
| --- | --- | --- |

## References

- [Default arguments](https://en.cppreference.com/w/cpp/language/default_arguments)
