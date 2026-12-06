# Chapter 075 - Allocate an Object with new Carefully

| Previous: [Chapter 074 - Understand the Lifetime of Dynamic Objects](074-understand-the-lifetime-of-dynamic-objects.md) | [All chapters](../README.md) | Next: [Chapter 076 - Manage Ownership with Smart Pointers](076-manage-ownership-with-smart-pointers.md) |
| --- | --- | --- |

## Core idea

Dynamic allocation creates objects whose lifetime is controlled at runtime. Raw new and delete require precise pairing and are easy to misuse. Modern C++ normally expresses ownership with std::unique_ptr or std::shared_ptr so cleanup happens automatically.
Apply this idea to **allocate an object with new carefully**. Trace the values in each expression and predict the result before running the program. Change one value at a time, rebuild, and explain what changed.

## Example 1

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

## Example 2

```cpp
#include <iostream>
#include <memory>
int main() {
    auto score = std::make_unique<int>(90);
    std::cout << *score << std::endl;
}
```

Expected result: 90

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check edge cases such as zero, empty input, and first or last valid positions.
- Read compiler warnings and fix the problems you understand.

## Solved review questions

1. **What is the key idea?** The example applies allocate an object with new carefully to a C++ program.
2. **What should you predict before running an example?** Its result and the values each operation uses.
3. **Why change one input at a time?** It reveals which value caused the output to change.

## Solved exercises

1. **Exercise: What does Example 1 show?** It applies this chapter idea; expected result: 
7
.
2. **Exercise: How can you test another case?** Change one initializer, run again, and trace its effect on the result.

## Solved coding challenge: Demonstrate 
allocate an object with new carefully

Write a compact program that demonstrates the topic. One complete solution is:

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
. Change an input or initializer and verify the new result.

| Previous: [Chapter 074 - Understand the Lifetime of Dynamic Objects](074-understand-the-lifetime-of-dynamic-objects.md) | [All chapters](../README.md) | Next: [Chapter 076 - Manage Ownership with Smart Pointers](076-manage-ownership-with-smart-pointers.md) |
| --- | --- | --- |

