# Chapter 087 - Understand Local and Global Scope

| Previous: [Chapter 086 - Reuse a Function Name for Different Inputs](086-reuse-a-function-name-for-different-inputs.md) | [All chapters](../README.md) | Next: [Chapter 088 - Solve a Problem by Calling the Function Again](088-solve-a-problem-by-calling-the-function-again.md) |
| --- | --- | --- |

## Core idea

Scope determines where a name can be used. A local variable exists within its block, while a namespace-scope variable is visible more broadly. Prefer local state and pass data explicitly; globals can couple unrelated functions and make tests harder.

## Example 1

```cpp
#include <iostream>
int main() { int count = 2; { int countHere = 3; std::cout << countHere << '\n'; } std::cout << count << '\n'; }
```

Expected result: 3; 2

## Example 2

```cpp
#include <iostream>
int main() { int score = 70; if (score >= 60) { int bonus = 5; score += bonus; } std::cout << score << '\n'; }
```

Expected result: 75

## Good habits

- A variable declared inside braces stops being accessible at the closing brace. Avoid reusing a name that shadows an outer variable.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **When does a local variable go out of scope?** At the closing brace of the block where it was declared.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 3; 2.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Use a local variable inside a helper and show that the caller's value stays unchanged when passed by value.

**Task:** Use a local variable inside a helper and show that the caller's value stays unchanged when passed by value. One complete solution is:

```cpp
#include <iostream>
int triple(int value) { int result = value * 3; return result; }
int main() { int number = 4; std::cout << triple(number) << ' ' << number << '\n'; }
```

Expected result: 12 4

| Previous: [Chapter 086 - Reuse a Function Name for Different Inputs](086-reuse-a-function-name-for-different-inputs.md) | [All chapters](../README.md) | Next: [Chapter 088 - Solve a Problem by Calling the Function Again](088-solve-a-problem-by-calling-the-function-again.md) |
| --- | --- | --- |

## References

- [Scope](https://en.cppreference.com/w/cpp/language/scope)
