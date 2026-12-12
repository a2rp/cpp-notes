# Chapter 076 - Manage Ownership with Smart Pointers

| Previous: [Chapter 075 - Allocate an Object with new Carefully](075-allocate-an-object-with-new-carefully.md) | [All chapters](../README.md) | Next: [Chapter 077 - Break a Program into Reusable Functions](077-break-a-program-into-reusable-functions.md) |
| --- | --- | --- |

## Core idea

Dynamic allocation creates objects whose lifetime is controlled at runtime. Raw new and delete require precise pairing and are easy to misuse. Modern C++ normally expresses ownership with std::unique_ptr or std::shared_ptr so cleanup happens automatically.
Apply this idea to **manage ownership with smart pointers**. Trace the values in each expression and predict the result before running the program. Change one value at a time, rebuild, and explain what changed.

## Example 1

```cpp
#include <iostream>
#include <memory>
int main() {
    auto score = std::make_unique<int>(90);
    std::cout << *score << std::endl;
}
```

Expected result: 90

## Example 2

```cpp
#include <iostream>
#include <memory>
int main() {
    auto value = std::make_shared<int>(7);
    auto copy = value;
    std::cout << *copy << std::endl;
}
```

Expected result: 7

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check edge cases such as zero, empty input, and first or last valid positions.
- Read compiler warnings and fix the problems you understand.

## Solved review questions

1. **What is the key idea?** The example applies manage ownership with smart pointers to a C++ program.
2. **What should you predict before running an example?** Its result and the values each operation uses.
3. **Why change one input at a time?** It reveals which value caused the output to change.

## Solved exercises

1. **Exercise: What does Example 1 show?** It applies this chapter idea; expected result: 90.
2. **Exercise: How can you test another case?** Change one initializer, run again, and trace its effect on the result.

## Solved coding challenge: Demonstrate manage ownership with smart pointers

Write a compact program that demonstrates the topic. One complete solution is:

```cpp
#include <iostream>
#include <memory>
int main() {
    auto score = std::make_unique<int>(90);
    std::cout << *score << std::endl;
}
```

Expected result: 90
. Change an input or initializer and verify the new result.

| Previous: [Chapter 075 - Allocate an Object with new Carefully](075-allocate-an-object-with-new-carefully.md) | [All chapters](../README.md) | Next: [Chapter 077 - Break a Program into Reusable Functions](077-break-a-program-into-reusable-functions.md) |
| --- | --- | --- |



## References

- [std::unique_ptr](https://en.cppreference.com/w/cpp/memory/unique_ptr)
