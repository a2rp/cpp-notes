# Chapter 080 - Coordinate Multiple Function Inputs

| Previous: [Chapter 079 - Give Parameters Useful Defaults](079-give-parameters-useful-defaults.md) | [All chapters](../README.md) | Next: [Chapter 081 - Return a Result to the Caller](081-return-a-result-to-the-caller.md) |
| --- | --- | --- |

## Core idea

Several parameters can describe one operation. Their types and order are part of the interface. Calls supply compatible arguments in matching order. If same-typed inputs are easy to confuse, use clear names or group related data in a struct.

## Example 1

```cpp
#include <iostream>
int rectangleArea(int width, int height) { return width * height; }
int main() { std::cout << rectangleArea(7, 4) << '\n'; }
```

Expected result: 28

## Example 2

```cpp
#include <iostream>
double finalPrice(double price, double taxRate, double discount) { return price * (1.0 - discount) * (1.0 + taxRate); }
int main() { std::cout << finalPrice(100.0, 0.08, 0.10) << '\n'; }
```

Expected result: 97.2

## Good habits

- Prefer a small number of meaningful parameters over a long list of unrelated values.
- Trace values and control flow before running a program.
- Test an ordinary input and a boundary case that matters to this topic.

## Solved review questions

1. **Can a function take several same-typed parameters?** Yes, but their positions matter. Use precise names and verify each argument at the call.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea, and its expected result is 28.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Calculate travel time from distance and average speed for a 150 km trip at 50 km/h.

**Task:** Calculate travel time from distance and average speed for a 150 km trip at 50 km/h. The complete solution is:

```cpp
#include <iostream>
double travelHours(double distanceKm, double speedKmh) { return distanceKm / speedKmh; }
int main() { std::cout << travelHours(150, 50) << " hours\n"; }
```

Expected result: 3 hours

| Previous: [Chapter 079 - Give Parameters Useful Defaults](079-give-parameters-useful-defaults.md) | [All chapters](../README.md) | Next: [Chapter 081 - Return a Result to the Caller](081-return-a-result-to-the-caller.md) |
| --- | --- | --- |

## References

- [Function parameters](https://en.cppreference.com/w/cpp/language/function)
