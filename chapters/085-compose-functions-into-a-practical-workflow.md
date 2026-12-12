# Chapter 085 - Compose Functions into a Practical Workflow

| Previous: [Chapter 084 - Create a Lambda Function](089-create-a-small-lambda-function.md) | [All chapters](../README.md) | Next: [Chapter 086 - Reuse a Function Name for Different Inputs](086-reuse-a-function-name-for-different-inputs.md) |
| --- | --- | --- |

## Core idea

A real program often uses small functions in sequence: read or receive data, validate it, calculate, then present a result. A useful workflow makes each step testable and gives every helper one clear responsibility.

## Example 1

```cpp
#include <iostream>
double subtotal(int quantity, double price) { return quantity * price; }
double withTax(double amount) { return amount * 1.08; }
int main() { std::cout << withTax(subtotal(3, 25.0)) << '\n'; }
```

Expected result: 81

## Example 2

```cpp
#include <iostream>
bool eligible(int age, bool hasId) { return age >= 18 && hasId; }
int main() { std::cout << std::boolalpha << eligible(20, true) << '\n'; }
```

Expected result: true

## Good habits

- Avoid a single enormous main. Keep input, domain calculation, and display work separated when the program begins to grow.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **Why split a workflow into functions?** Each step becomes easier to name, test, and change without rewriting unrelated work.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 81.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Create a ticket total workflow with a quantity-price calculation followed by a 5 percent fee.

**Task:** Create a ticket total workflow with a quantity-price calculation followed by a 5 percent fee. One complete solution is:

```cpp
#include <iostream>
double lineTotal(int count, double price) { return count * price; }
double addFee(double amount) { return amount * 1.05; }
int main() { std::cout << addFee(lineTotal(2, 40.0)) << '\n'; }
```

Expected result: 84

| Previous: [Chapter 084 - Create a Lambda Function](089-create-a-small-lambda-function.md) | [All chapters](../README.md) | Next: [Chapter 086 - Reuse a Function Name for Different Inputs](086-reuse-a-function-name-for-different-inputs.md) |
| --- | --- | --- |

## References

- [Functions](https://en.cppreference.com/w/cpp/language/functions)
