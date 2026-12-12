# Chapter 012 - Choose Clear and Valid Variable Names

| Previous: [Chapter 011 - Declare Related Values Clearly](011-declare-related-values-clearly.md) | [All chapters](../README.md) | Next: [Chapter 013 - Protect Values That Should Not Change](013-protect-values-that-should-not-change.md) |
| --- | --- | --- |

## Core idea

A variable is a named object with a type and a lifetime. Initialize it when you declare it, choose a name that describes its role, and use const when a value should not be reassigned. Keep related data in clearly named declarations so each value can be checked independently.

This chapter applies that idea to **choose clear and valid variable names**. Trace the values used by each expression and predict the result before running the program. The examples are small on purpose: change one value, compile again, and explain what changed.

## Example 1

```cpp
#include <iostream>
#include <string>
int main() {
    std::string learner = "Mina";
    int lessons = 4;
    std::cout << learner << " completed " << lessons << std::endl;
}
```

Expected result: Mina completed 4

## Example 2

```cpp
#include <iostream>
int main() {
    const int minutesPerHour = 60;
    int hours = 3;
    std::cout << hours * minutesPerHour << std::endl;
}
```

Expected result: 180

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check boundary cases, such as an empty value, the first item, and the last item.
- Enable compiler warnings and read the first diagnostic carefully.

## Solved review questions

1. **What is the central idea?** A variable is a named object with a type and a lifetime.
2. **What should you predict before running an example?** The values each expression uses and the result it produces.
3. **Why change one value at a time?** It makes the cause of a changed result easy to identify.

## Solved exercises

1. **Exercise: What does Example 1 show?** It demonstrates the chapter idea in a minimal program. Its expected result is Mina completed 4.
2. **Exercise: How can you test Example 2 with a different case?** Change one initialized value, run the program, and trace how that value affects the output. This controlled change is the solution method.

## Solved coding challenge: Build a tiny choose clear and valid variable names demo

Write a small program that demonstrates the topic with a familiar value. One complete solution is:

```cpp
#include <iostream>
int main() {
    double price = 12.5;
    int quantity = 2;
    std::cout << price * quantity << std::endl;
}
```

Expected result: 25. Change one input or initializer and check the new result.

| Previous: [Chapter 011 - Declare Related Values Clearly](011-declare-related-values-clearly.md) | [All chapters](../README.md) | Next: [Chapter 013 - Protect Values That Should Not Change](013-protect-values-that-should-not-change.md) |
| --- | --- | --- |
## References

- [C++ Core Guidelines: naming](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#nl-naming-and-layout-rules)
