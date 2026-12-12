# Chapter 041 - Use Standard Math Tools

| Previous: [Chapter 040 - Convert Between Text and Numbers](040-convert-between-text-and-numbers.md) | [All chapters](../README.md) | Next: [Chapter 042 - Represent Conditions as Boolean Values](042-represent-conditions-as-boolean-values.md) |
| --- | --- | --- |

## Core idea

The <cmath> header provides common math functions such as sqrt, round, abs, and pow. Check input domains and result types. Use floating-point arguments when fractional results matter and guard operations such as division when a denominator could be zero.
Apply this idea to **use standard math tools**. Trace the values in each expression and predict the result before running the program. Change one value at a time, rebuild, and explain what changed.

## Example 1

```cpp
#include <iostream>
#include <cmath>
int main() {
    std::cout << std::round(4.6) << " " << std::abs(-7) << std::endl;
}
```

Expected result: 5 7

## Example 2

```cpp
#include <iostream>
#include <cmath>
int main() {
    std::cout << std::sqrt(81.0) << " " << std::pow(2.0, 5.0) << std::endl;
}
```

Expected result: 9 32

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check edge cases such as zero, empty input, and first or last valid positions.
- Read compiler warnings and fix the problems you understand.

## Solved review questions

1. **What is the key idea?** The example applies use standard math tools
 to a C++ program.
2. **What should you predict before running an example?** Its result and the values each operation uses.
3. **Why change one input at a time?** It reveals which value caused the output to change.

## Solved exercises

1. **Exercise: What does Example 1 show?** It applies this chapter idea; expected result: 5 7.
2. **Exercise: How can you test another case?** Change one initializer, run again, and trace its effect on the result.

## Solved coding challenge: Demonstrate use standard math tools


Write a compact program that demonstrates the topic. One complete solution is:

```cpp
#include <iostream>
#include <cmath>
int main() {
    std::cout << std::round(4.6) << " " << std::abs(-7) << std::endl;
}
```

Expected result: 5 7
. Change an input or initializer and verify the new result.

| Previous: [Chapter 040 - Convert Between Text and Numbers](040-convert-between-text-and-numbers.md) | [All chapters](../README.md) | Next: [Chapter 042 - Represent Conditions as Boolean Values](042-represent-conditions-as-boolean-values.md) |
| --- | --- | --- |




## References

- [<cmath> header](https://en.cppreference.com/w/cpp/header/cmath)
