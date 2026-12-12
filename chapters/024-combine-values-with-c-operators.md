# Chapter 024 - Combine Values with C++ Operators

| Previous: [Chapter 023 - Match Program Types to Real Data](023-match-program-types-to-real-data.md) | [All chapters](../README.md) | Next: [Chapter 025 - Calculate with Arithmetic Operators](025-calculate-with-arithmetic-operators.md) |
| --- | --- | --- |

## Core idea

Operators calculate, assign, compare, and combine values. Integer division discards fractions, compound assignment updates an object, comparisons produce Boolean results, and logical operators combine tests. Parentheses make intent clear when precedence could surprise a reader.
Apply this idea to **combine values with c++ operators**. Trace the values in each expression and predict the result before running the program. Change one value at a time, rebuild, and explain what changed.

## Example 1

```cpp
#include <iostream>
int main() {
    std::cout << 2 + 3 * 4 << " " << (2 + 3) * 4 << std::endl;
}
```

Expected result: 14 20

## Example 2

```cpp
#include <iostream>
int main() {
    int score = 10;
    score += 5;
    bool passed = score >= 12 && score < 100;
    std::cout << score << " " << std::boolalpha << passed << std::endl;
}
```

Expected result: 15 true

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check edge cases such as zero, empty input, and first or last valid positions.
- Read compiler warnings and fix the problems you understand.

## Solved review questions

1. **What is the key idea?** The example applies combine values with c++ operators to a C++ program.
2. **What should you predict before running an example?** Its result and the values each operation uses.
3. **Why change one input at a time?** It reveals which value caused the output to change.

## Solved exercises

1. **Exercise: What does Example 1 show?** It applies this chapter idea; expected result: 14 20.
2. **Exercise: How can you test another case?** Change one initializer, run again, and trace its effect on the result.

## Solved coding challenge: Demonstrate combine values with c++ operators

Write a compact program that demonstrates the topic. One complete solution is:

```cpp
#include <iostream>
int main() {
    std::cout << 2 + 3 * 4 << " " << (2 + 3) * 4 << std::endl;
}
```

Expected result: 14 20
. Change an input or initializer and verify the new result.

| Previous: [Chapter 023 - Match Program Types to Real Data](023-match-program-types-to-real-data.md) | [All chapters](../README.md) | Next: [Chapter 025 - Calculate with Arithmetic Operators](025-calculate-with-arithmetic-operators.md) |
| --- | --- | --- |
## References

- [Operators](https://en.cppreference.com/w/cpp/language/expressions)
