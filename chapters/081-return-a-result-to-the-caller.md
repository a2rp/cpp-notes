# Chapter 081 - Return a Result to the Caller

| Previous: [Chapter 080 - Coordinate Multiple Function Inputs](080-coordinate-multiple-function-inputs.md) | [All chapters](../README.md) | Next: [Chapter 082 - Let a Function Update a Caller's Value](082-let-a-function-update-a-callers-value.md) |
| --- | --- | --- |

## Core idea

A non-void function sends a result back with return. The caller can store, print, or combine it. A void function performs an action without returning a value. Returning data keeps calculation separate from presentation.

## Example 1

```cpp
#include <iostream>
double toFahrenheit(double celsius) { return celsius * 9.0 / 5.0 + 32.0; }
int main() { double room = toFahrenheit(20); std::cout << room << '\n'; }
```

Expected result: 68

## Example 2

```cpp
#include <iostream>
bool isAdult(int age) { return age >= 18; }
int main() { std::cout << std::boolalpha << isAdult(21) << '\n'; }
```

Expected result: true

## Good habits

- Choose a return type that matches the result. Every reachable path in a non-void function should return a value.
- Trace values and control flow before running a program.
- Test an ordinary input and a boundary case that matters to this topic.

## Solved review questions

1. **What happens after return runs?** The function ends immediately and gives its result to the caller when its type is not void.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea, and its expected result is 68.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Return the larger of two integer scores.

**Task:** Return the larger of two integer scores. The complete solution is:

```cpp
#include <iostream>
int higherScore(int first, int second) { return first > second ? first : second; }
int main() { std::cout << higherScore(82, 91) << '\n'; }
```

Expected result: 91

| Previous: [Chapter 080 - Coordinate Multiple Function Inputs](080-coordinate-multiple-function-inputs.md) | [All chapters](../README.md) | Next: [Chapter 082 - Let a Function Update a Caller's Value](082-let-a-function-update-a-callers-value.md) |
| --- | --- | --- |

## References

- [Return statement](https://en.cppreference.com/w/cpp/language/return)
