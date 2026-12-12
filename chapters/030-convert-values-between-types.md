# Chapter 030 - Convert Values Between Types

| Previous: [Chapter 029 - Understand the Order of Operations](029-understand-the-order-of-operations.md) | [All chapters](../README.md) | Next: [Chapter 031 - Build and Inspect Text with std::string](031-build-and-inspect-text-with-std-string.md) |
| --- | --- | --- |

## Core idea

A type describes what a value means and which operations are valid. Integers represent whole-number quantities, floating-point types approximate decimal measurements, bool stores truth values, char stores one character, and std::string stores text. Match types to data and watch for conversions that lose information.
Apply this idea to **convert values between types**. Trace the values in each expression and predict the result before running the program. Change one value at a time, rebuild, and explain what changed.

## Example 1

```cpp
#include <iostream>
int main() {
    char shelf = 'B';
    bool ready = true;
    std::cout << shelf << " " << std::boolalpha << ready << std::endl;
}
```

Expected result: B true

## Example 2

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

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check edge cases such as zero, empty input, and first or last valid positions.
- Read compiler warnings and fix the problems you understand.

## Solved review questions

1. **What is the key idea?** The example applies convert values between types
 to a C++ program.
2. **What should you predict before running an example?** Its result and the values each operation uses.
3. **Why change one input at a time?** It reveals which value caused the output to change.

## Solved exercises

1. **Exercise: What does Example 1 show?** It applies this chapter idea; expected result: B true.
2. **Exercise: How can you test another case?** Change one initializer, run again, and trace its effect on the result.

## Solved coding challenge: Demonstrate convert values between types


Write a compact program that demonstrates the topic. One complete solution is:

```cpp
#include <iostream>
int main() {
    char shelf = 'B';
    bool ready = true;
    std::cout << shelf << " " << std::boolalpha << ready << std::endl;
}
```

Expected result: B true
. Change an input or initializer and verify the new result.

| Previous: [Chapter 029 - Understand the Order of Operations](029-understand-the-order-of-operations.md) | [All chapters](../README.md) | Next: [Chapter 031 - Build and Inspect Text with std::string](031-build-and-inspect-text-with-std-string.md) |
| --- | --- | --- |




## References

- [Explicit type conversion](https://en.cppreference.com/w/cpp/language/explicit_cast)
