# Chapter 037 - Read a Full Line of Text

| Previous: [Chapter 036 - Write Special Characters with Escapes](036-write-special-characters-with-escapes.md) | [All chapters](../README.md) | Next: [Chapter 038 - Use the Standard Namespace Explicitly](038-use-the-standard-namespace-explicitly.md) |
| --- | --- | --- |

## Core idea

Use std::cin for whitespace-separated values and std::getline for a complete line. Initialize variables and check stream state in robust programs. When mixing formatted extraction with getline, consume the leftover newline first.
Apply this idea to **read a full line of text**. Trace the values in each expression and predict the result before running the program. Change one value at a time, rebuild, and explain what changed.

## Example 1

```cpp
#include <iostream>
#include <string>
int main() {
    std::string name;
    std::getline(std::cin, name);
    std::cout << "Hello, " << name << std::endl;
}
```

Expected result: Reads and greets the full line entered by the user.

## Example 2

```cpp
#include <iostream>
#include <string>
int main() {
    std::string name;
    std::getline(std::cin, name);
    std::cout << "Hello, " << name << std::endl;
}
```

Expected result: Reads and greets the full line entered by the user.

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check edge cases such as zero, empty input, and first or last valid positions.
- Read compiler warnings and fix the problems you understand.

## Solved review questions

1. **What is the key idea?** The example applies read a full line of text
 to a C++ program.
2. **What should you predict before running an example?** Its result and the values each operation uses.
3. **Why change one input at a time?** It reveals which value caused the output to change.

## Solved exercises

1. **Exercise: What does Example 1 show?** It applies this chapter idea; expected result: Reads and greets the full line entered by the user..
2. **Exercise: How can you test another case?** Change one initializer, run again, and trace its effect on the result.

## Solved coding challenge: Demonstrate read a full line of text


Write a compact program that demonstrates the topic. One complete solution is:

```cpp
#include <iostream>
#include <string>
int main() {
    std::string name;
    std::getline(std::cin, name);
    std::cout << "Hello, " << name << std::endl;
}
```

Expected result: Reads and greets the full line entered by the user.
. Change an input or initializer and verify the new result.

| Previous: [Chapter 036 - Write Special Characters with Escapes](036-write-special-characters-with-escapes.md) | [All chapters](../README.md) | Next: [Chapter 038 - Use the Standard Namespace Explicitly](038-use-the-standard-namespace-explicitly.md) |
| --- | --- | --- |




## References

- [std::getline](https://en.cppreference.com/w/cpp/string/basic_string/getline)
