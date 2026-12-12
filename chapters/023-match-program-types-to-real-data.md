# Chapter 023 - Match Program Types to Real Data

| Previous: [Chapter 022 - Let the Compiler Deduce a Local Type](022-let-the-compiler-deduce-a-local-type.md) | [All chapters](../README.md) | Next: [Chapter 024 - Combine Values with C++ Operators](024-combine-values-with-c-operators.md) |
| --- | --- | --- |

## Core idea

A type describes what a value means and which operations are valid. Integers represent whole-number quantities, floating-point types approximate decimal measurements, bool stores truth values, char stores one character, and std::string stores text. Match types to data and watch for conversions that lose information.
Apply this idea to **match program types to real data**. Trace the values in each expression and predict the result before running the program. Change one value at a time, rebuild, and explain what changed.

## Example 1

```cpp
#include <iostream>
#include <string>
int main() {
    std::string name = "Asha";
    int books = 3;
    double price = 4.5;
    std::cout << name << " " << books << " " << price << std::endl;
}
```

Expected result: Asha 3 4.5

## Example 2

```cpp
#include <iostream>
int main() {
    char shelf = 'B';
    bool ready = true;
    std::cout << shelf << " " << std::boolalpha << ready << std::endl;
}
```

Expected result: B true

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check edge cases such as zero, empty input, and first or last valid positions.
- Read compiler warnings and fix the problems you understand.

## Solved review questions

1. **What is the key idea?** The example applies match program types to real data to a C++ program.
2. **What should you predict before running an example?** Its result and the values each operation uses.
3. **Why change one input at a time?** It reveals which value caused the output to change.

## Solved exercises

1. **Exercise: What does Example 1 show?** It applies this chapter idea; expected result: Asha 3 4.5.
2. **Exercise: How can you test another case?** Change one initializer, run again, and trace its effect on the result.

## Solved coding challenge: Demonstrate match program types to real data

Write a compact program that demonstrates the topic. One complete solution is:

```cpp
#include <iostream>
#include <string>
int main() {
    std::string name = "Asha";
    int books = 3;
    double price = 4.5;
    std::cout << name << " " << books << " " << price << std::endl;
}
```

Expected result: Asha 3 4.5
. Change an input or initializer and verify the new result.

| Previous: [Chapter 022 - Let the Compiler Deduce a Local Type](022-let-the-compiler-deduce-a-local-type.md) | [All chapters](../README.md) | Next: [Chapter 024 - Combine Values with C++ Operators](024-combine-values-with-c-operators.md) |
| --- | --- | --- |
## References

- [C++ types](https://en.cppreference.com/w/cpp/language/types)
