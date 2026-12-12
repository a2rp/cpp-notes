# Chapter 015 - Read Values Typed by the User

| Previous: [Chapter 014 - Model Everyday Information with Variables](014-model-everyday-information-with-variables.md) | [All chapters](../README.md) | Next: [Chapter 016 - Choose a Type That Matches the Value](016-choose-a-type-that-matches-the-value.md) |
| --- | --- | --- |

## Core idea

Input lets a program respond to information supplied at runtime. Use std::cin for simple token-based input and std::getline for a complete line. Initialize variables, check whether input succeeded in real programs, and remember that mixing operator>> with getline may leave a newline waiting in the input buffer.

This chapter applies that idea to **read values typed by the user**. Trace the values used by each expression and predict the result before running the program. The examples are small on purpose: change one value, compile again, and explain what changed.

## Example 1

```cpp
#include <iostream>
int main() {
    int count{};
    std::cout << "Enter a count: ";
    std::cin >> count;
    std::cout << "You entered " << count << std::endl;
}
```

Expected result: For input 6, the program reports You entered 6.

## Example 2

```cpp
#include <iostream>
#include <string>
int main() {
    std::string name;
    std::cout << "Name: ";
    std::getline(std::cin, name);
    std::cout << "Hello, " << name << std::endl;
}
```

Expected result: Reads and echoes a complete name line.

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check boundary cases, such as an empty value, the first item, and the last item.
- Enable compiler warnings and read the first diagnostic carefully.

## Solved review questions

1. **What is the central idea?** Input lets a program respond to information supplied at runtime.
2. **What should you predict before running an example?** The values each expression uses and the result it produces.
3. **Why change one value at a time?** It makes the cause of a changed result easy to identify.

## Solved exercises

1. **Exercise: What does Example 1 show?** It demonstrates the chapter idea in a minimal program. Its expected result is For input 6, the program reports You entered 6..
2. **Exercise: How can you test Example 2 with a different case?** Change one initialized value, run the program, and trace how that value affects the output. This controlled change is the solution method.

## Solved coding challenge: Build a tiny read values typed by the user demo

Write a small program that demonstrates the topic with a familiar value. One complete solution is:

```cpp
#include <iostream>
int main() {
    double width{};
    double height{};
    std::cin >> width >> height;
    std::cout << width * height << std::endl;
}
```

Expected result: For input 4 2.5, the area is 10.. Change one input or initializer and check the new result.

| Previous: [Chapter 014 - Model Everyday Information with Variables](014-model-everyday-information-with-variables.md) | [All chapters](../README.md) | Next: [Chapter 016 - Choose a Type That Matches the Value](016-choose-a-type-that-matches-the-value.md) |
| --- | --- | --- |
## References

- [std::cin](https://en.cppreference.com/w/cpp/io/cin)
