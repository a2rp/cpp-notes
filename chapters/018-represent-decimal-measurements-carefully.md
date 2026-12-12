# Chapter 018 - Represent Decimal Measurements Carefully

| Previous: [Chapter 017 - Select Integer Types for Whole Numbers](017-select-integer-types-for-whole-numbers.md) | [All chapters](../README.md) | Next: [Chapter 019 - Store True-or-False Results](019-store-true-or-false-results.md) |
| --- | --- | --- |

## Core idea

C++ types describe the kinds of values a program stores. Integers represent whole-number counts, floating-point types approximate decimal measurements, bool represents truth values, char stores one character, and std::string stores text. Choose types based on meaning and range, and avoid silent conversions that discard information.

This chapter applies that idea to **represent decimal measurements carefully**. Trace the values used by each expression and predict the result before running the program. The examples are small on purpose: change one value, compile again, and explain what changed.

## Example 1

```cpp
#include <iostream>
#include <string>
int main() {
    int books = 7;
    double weightKg = 1.25;
    bool isReady = true;
    char shelf = 'C';
    std::string title = "Field Guide";
    std::cout << title << ": " << books << ", " << weightKg << ", " << isReady << ", " << shelf << std::endl;
}
```

Expected result: Shows text, a whole number, a decimal, a Boolean, and one character.

## Example 2

```cpp
#include <iostream>
int main() {
    unsigned int visitors = 12;
    long population = 120000L;
    std::cout << visitors + 3 << " " << population << std::endl;
}
```

Expected result: 15 120000

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check boundary cases, such as an empty value, the first item, and the last item.
- Enable compiler warnings and read the first diagnostic carefully.

## Solved review questions

1. **What is the central idea?** C++ types describe the kinds of values a program stores.
2. **What should you predict before running an example?** The values each expression uses and the result it produces.
3. **Why change one value at a time?** It makes the cause of a changed result easy to identify.

## Solved exercises

1. **Exercise: What does Example 1 show?** It demonstrates the chapter idea in a minimal program. Its expected result is Shows text, a whole number, a decimal, a Boolean, and one character..
2. **Exercise: How can you test Example 2 with a different case?** Change one initialized value, run the program, and trace how that value affects the output. This controlled change is the solution method.

## Solved coding challenge: Build a tiny represent decimal measurements carefully demo

Write a small program that demonstrates the topic with a familiar value. One complete solution is:

```cpp
#include <iostream>
int main() {
    auto distanceKm = 2.5;
    auto floors = 8;
    std::cout << distanceKm * floors << std::endl;
}
```

Expected result: 20. Change one input or initializer and check the new result.

| Previous: [Chapter 017 - Select Integer Types for Whole Numbers](017-select-integer-types-for-whole-numbers.md) | [All chapters](../README.md) | Next: [Chapter 019 - Store True-or-False Results](019-store-true-or-false-results.md) |
| --- | --- | --- |
## References

- [Floating-point types](https://en.cppreference.com/w/cpp/language/types)
