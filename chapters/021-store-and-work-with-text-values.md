# Chapter 021 - Store and Work with Text Values

| Previous: [Chapter 020 - Represent a Single Character](020-represent-a-single-character.md) | [All chapters](../README.md) | Next: [Chapter 022 - Let the Compiler Deduce a Local Type](022-let-the-compiler-deduce-a-local-type.md) |
| --- | --- | --- |

## Core idea

Use std::string for ordinary text. Its size and length report the number of characters, indexing begins at zero, and at() checks bounds. Concatenation can use + or +=. Escape sequences represent special characters, and getline reads spaces as part of a line.

This chapter applies that idea to **store and work with text values**. Trace the values used by each expression and predict the result before running the program. The examples are small on purpose: change one value, compile again, and explain what changed.

## Example 1

```cpp
#include <iostream>
#include <string>
int main() {
    std::string city = "Pune";
    std::cout << city << " has " << city.size() << " letters" << std::endl;
}
```

Expected result: Pune has 4 letters

## Example 2

```cpp
#include <iostream>
#include <string>
int main() {
    std::string label = "C++";
    label += " Notes";
    std::cout << label << std::endl;
}
```

Expected result: C++ Notes

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check boundary cases, such as an empty value, the first item, and the last item.
- Enable compiler warnings and read the first diagnostic carefully.

## Solved review questions

1. **What is the central idea?** Use std::string for ordinary text.
2. **What should you predict before running an example?** The values each expression uses and the result it produces.
3. **Why change one value at a time?** It makes the cause of a changed result easy to identify.

## Solved exercises

1. **Exercise: What does Example 1 show?** It demonstrates the chapter idea in a minimal program. Its expected result is Pune has 4 letters.
2. **Exercise: How can you test Example 2 with a different case?** Change one initialized value, run the program, and trace how that value affects the output. This controlled change is the solution method.

## Solved coding challenge: Build a tiny store and work with text values demo

Write a small program that demonstrates the topic with a familiar value. One complete solution is:

```cpp
#include <iostream>
#include <string>
int main() {
    std::string word = "code";
    std::cout << word.at(0) << " " << word.at(3) << std::endl;
}
```

Expected result: c e. Change one input or initializer and check the new result.

| Previous: [Chapter 020 - Represent a Single Character](020-represent-a-single-character.md) | [All chapters](../README.md) | Next: [Chapter 022 - Let the Compiler Deduce a Local Type](022-let-the-compiler-deduce-a-local-type.md) |
| --- | --- | --- |
## References

- [std::string](https://en.cppreference.com/w/cpp/string/basic_string)
