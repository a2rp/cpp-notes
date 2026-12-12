# Chapter 116 - Turn Requirements into Clear Logic

| Previous: [Chapter 115 - Plan a Program Before Coding](115-plan-a-program-before-coding.md) | [All chapters](../README.md) | Next: [Chapter 117 - Test Cases That Reveal Mistakes](117-test-cases-that-reveal-mistakes.md) |
| --- | --- | --- |

## Core idea

Program logic translates a plain-language rule into ordered operations and decisions. Use a truth table or a few carefully chosen inputs when conditions combine. Keep each branch understandable and handle invalid or boundary values intentionally.

## Example 1

```cpp
#include <iostream>
bool canBorrow(int age, bool hasCard) { return age >= 16 && hasCard; }
int main() { std::cout << std::boolalpha << canBorrow(18, true) << '\n'; }
```

Expected result: true

## Example 2

```cpp
#include <iostream>
const char* grade(int score) { if (score < 0 || score > 100) return "invalid"; if (score >= 80) return "high"; if (score >= 50) return "pass"; return "retry"; }
int main() { std::cout << grade(76) << '\n'; }
```

Expected result: pass

## Good habits

- Separate the rule from presentation. Give conditions names when their meaning is not obvious, and avoid nested branches when a simple early return is clearer.
- Trace values and control flow before running a program.
- Test a normal case and a boundary or failure case that matters here.

## Solved review questions

1. **How can a truth table help with a combined condition?** It enumerates combinations of inputs and the expected result, exposing missing cases.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: true.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or failure condition before relying on the result.

## Solved coding challenge: Implement a shipping rule: free delivery at 50 or more, otherwise charge 5.

**Task:** Implement a shipping rule: free delivery at 50 or more, otherwise charge 5. One complete solution is:

```cpp
#include <iostream>
double deliveryFee(double total) { if (total >= 50.0) return 0.0; return 5.0; }
int main() { std::cout << deliveryFee(42.0) << ' ' << deliveryFee(50.0) << '\n'; }
```

Expected result: 5 0

| Previous: [Chapter 115 - Plan a Program Before Coding](115-plan-a-program-before-coding.md) | [All chapters](../README.md) | Next: [Chapter 117 - Test Cases That Reveal Mistakes](117-test-cases-that-reveal-mistakes.md) |
| --- | --- | --- |

## References

- [C++ Core Guidelines: interfaces](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-interfaces)
