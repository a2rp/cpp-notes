# Chapter 033 - Mix Text and Numeric Values Safely

| Previous: [Chapter 032 - Join Text into Useful Messages](032-join-text-into-useful-messages.md) | [All chapters](../README.md) | Next: [Chapter 034 - Measure the Length of a String](034-measure-the-length-of-a-string.md) |
| --- | --- | --- |

## Core idea

Use std::string for everyday text. Its length can be measured, characters can be accessed by position, and strings can be joined. Positions begin at zero. Use at() for checked access, escape sequences for special characters, and getline when spaces should remain in input.
Apply this idea to **mix text and numeric values safely**. Trace the values in each expression and predict the result before running the program. Change one value at a time, rebuild, and explain what changed.

## Example 1

```cpp
#include <iostream>
#include <string>
int main() {
    std::string label = "C++";
    label += " Notes";
    std::cout << label << " " << label.size() << std::endl;
}
```

Expected result: C++ Notes 9

## Example 2

```cpp
#include <iostream>
#include <string>
int main() {
    std::string word = "code";
    std::cout << word.at(0) << " " << word.at(3) << std::endl;
}
```

Expected result: c e

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check edge cases such as zero, empty input, and first or last valid positions.
- Read compiler warnings and fix the problems you understand.

## Solved review questions

1. **What is the key idea?** The example applies mix text and numeric values safely
 to a C++ program.
2. **What should you predict before running an example?** Its result and the values each operation uses.
3. **Why change one input at a time?** It reveals which value caused the output to change.

## Solved exercises

1. **Exercise: What does Example 1 show?** It applies this chapter idea; expected result: C++ Notes 9.
2. **Exercise: How can you test another case?** Change one initializer, run again, and trace its effect on the result.

## Solved coding challenge: Demonstrate mix text and numeric values safely


Write a compact program that demonstrates the topic. One complete solution is:

```cpp
#include <iostream>
#include <string>
int main() {
    std::string label = "C++";
    label += " Notes";
    std::cout << label << " " << label.size() << std::endl;
}
```

Expected result: C++ Notes 9
. Change an input or initializer and verify the new result.

| Previous: [Chapter 032 - Join Text into Useful Messages](032-join-text-into-useful-messages.md) | [All chapters](../README.md) | Next: [Chapter 034 - Measure the Length of a String](034-measure-the-length-of-a-string.md) |
| --- | --- | --- |




## References

- [std::to_string](https://en.cppreference.com/w/cpp/string/basic_string/to_string)
