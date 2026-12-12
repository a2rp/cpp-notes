# Chapter 089 - Create a Small Lambda Function

| Previous: [Chapter 088 - Solve a Problem by Calling the Function Again](088-solve-a-problem-by-calling-the-function-again.md) | [All chapters](../README.md) | Next: [Chapter 090 - Model a Problem with Objects](090-model-a-problem-with-objects.md) |
| --- | --- | --- |

## Core idea

A lambda is an unnamed function object written where it is useful. Its basic form is `[capture](parameters) { body }`. Captures determine which outside values it can use. Lambdas work well for short local behavior, predicates, and algorithms.

## Example 1

```cpp
#include <iostream>
int main() { auto twice = [](int value) { return value * 2; }; std::cout << twice(7) << '\n'; }
```

Expected result: 14

## Example 2

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
int main() { std::vector<int> values{1, 4, 7, 8}; int limit = 5; int count = std::count_if(values.begin(), values.end(), [limit](int n) { return n > limit; }); std::cout << count << '\n'; }
```

Expected result: 2

## Good habits

- Capture only what the lambda needs. Use a named function when the logic is long or deserves reuse and a descriptive name.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **What does a capture list control?** It states which surrounding values a lambda can access and whether it stores copies or references.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 14.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Sort values in descending order with a lambda comparator.

**Task:** Sort values in descending order with a lambda comparator. One complete solution is:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
int main() { std::vector<int> values{3, 9, 2}; std::sort(values.begin(), values.end(), [](int a, int b) { return a > b; }); for (int n : values) std::cout << n << ' '; }
```

Expected result: 9 3 2

| Previous: [Chapter 088 - Solve a Problem by Calling the Function Again](088-solve-a-problem-by-calling-the-function-again.md) | [All chapters](../README.md) | Next: [Chapter 090 - Model a Problem with Objects](090-model-a-problem-with-objects.md) |
| --- | --- | --- |

## References

- [Lambda expressions](https://en.cppreference.com/w/cpp/language/lambda)
