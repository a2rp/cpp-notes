# Chapter 069 - Give a Variable Another Name with a Reference

| Previous: [Chapter 068 - Represent Named Choices with an Enumeration](068-represent-named-choices-with-an-enumeration.md) | [All chapters](../README.md) | Next: [Chapter 070 - Understand References and Object Identity](070-understand-references-and-object-identity.md) |
| --- | --- | --- |

## Core idea

A reference is an alias to an existing object; a pointer stores an address and can be null. The address-of operator obtains an address and the dereference operator accesses the object. Dereference only a pointer to a live object.
Apply this idea to **give a variable another name with a reference**. Trace the values in each expression and predict the result before running the program. Change one value at a time, rebuild, and explain what changed.

## Example 1

```cpp
#include <iostream>
int main() {
    int score = 90;
    int* address = &score;
    *address = 95;
    std::cout << score << std::endl;
}
```

Expected result: 95

## Example 2

```cpp
#include <iostream>
int main() {
    int temperature = 20;
    int& reading = temperature;
    reading += 2;
    std::cout << temperature << std::endl;
}
```

Expected result: 22

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check edge cases such as zero, empty input, and first or last valid positions.
- Read compiler warnings and fix the problems you understand.

## Solved review questions

1. **What is the key idea?** The example applies give a variable another name with a reference
 to a C++ program.
2. **What should you predict before running an example?** Its result and the values each operation uses.
3. **Why change one input at a time?** It reveals which value caused the output to change.

## Solved exercises

1. **Exercise: What does Example 1 show?** It applies this chapter idea; expected result: 95.
2. **Exercise: How can you test another case?** Change one initializer, run again, and trace its effect on the result.

## Solved coding challenge: Demonstrate give a variable another name with a reference


Write a compact program that demonstrates the topic. One complete solution is:

```cpp
#include <iostream>
int main() {
    int score = 90;
    int* address = &score;
    *address = 95;
    std::cout << score << std::endl;
}
```

Expected result: 95
. Change an input or initializer and verify the new result.

| Previous: [Chapter 068 - Represent Named Choices with an Enumeration](068-represent-named-choices-with-an-enumeration.md) | [All chapters](../README.md) | Next: [Chapter 070 - Understand References and Object Identity](070-understand-references-and-object-identity.md) |
| --- | --- | --- |



## References

- [References](https://en.cppreference.com/w/cpp/language/reference)
