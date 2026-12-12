# Chapter 067 - Group Related Fields in a Structure

| Previous: [Chapter 066 - Organize Values in a Two-Dimensional Array](066-organize-values-in-a-two-dimensional-array.md) | [All chapters](../README.md) | Next: [Chapter 068 - Represent Named Choices with an Enumeration](068-represent-named-choices-with-an-enumeration.md) |
| --- | --- | --- |

## Core idea

A struct groups fields that describe one record. An enum class represents a fixed set of named alternatives and avoids unclear numeric codes. Initialize fields and prefer meaningful names over magic values.
Apply this idea to **group related fields in a structure**. Trace the values in each expression and predict the result before running the program. Change one value at a time, rebuild, and explain what changed.

## Example 1

```cpp
#include <iostream>
#include <string>
struct Book { std::string title; int pages; };
int main() {
    Book book{"Field Notes", 80};
    std::cout << book.title << " " << book.pages << std::endl;
}
```

Expected result: Field Notes 80

## Example 2

```cpp
#include <iostream>
enum class Signal { red, yellow, green };
int main() {
    Signal current = Signal::green;
    std::cout << (current == Signal::green) << std::endl;
}
```

Expected result: 1

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check edge cases such as zero, empty input, and first or last valid positions.
- Read compiler warnings and fix the problems you understand.

## Solved review questions

1. **What is the key idea?** The example applies group related fields in a structure
 to a C++ program.
2. **What should you predict before running an example?** Its result and the values each operation uses.
3. **Why change one input at a time?** It reveals which value caused the output to change.

## Solved exercises

1. **Exercise: What does Example 1 show?** It applies this chapter idea; expected result: Field Notes 80.
2. **Exercise: How can you test another case?** Change one initializer, run again, and trace its effect on the result.

## Solved coding challenge: Demonstrate group related fields in a structure


Write a compact program that demonstrates the topic. One complete solution is:

```cpp
#include <iostream>
#include <string>
struct Book { std::string title; int pages; };
int main() {
    Book book{"Field Notes", 80};
    std::cout << book.title << " " << book.pages << std::endl;
}
```

Expected result: Field Notes 80
. Change an input or initializer and verify the new result.

| Previous: [Chapter 066 - Organize Values in a Two-Dimensional Array](066-organize-values-in-a-two-dimensional-array.md) | [All chapters](../README.md) | Next: [Chapter 068 - Represent Named Choices with an Enumeration](068-represent-named-choices-with-an-enumeration.md) |
| --- | --- | --- |



## References

- [Classes and structs](https://en.cppreference.com/w/cpp/language/class)
