# Chapter 008 - Shape Console Output with New Lines

| Previous: [Chapter 007 - Display Numbers and Calculated Results](007-display-numbers-and-calculated-results.md) | [All chapters](../README.md) | Next: [Chapter 009 - Leave Helpful Notes in Source Code](009-leave-helpful-notes-in-source-code.md) |
| --- | --- | --- |

## Core idea

Console output lets a program report labels, values, and results. Use the insertion operator to send each piece to std::cout. Add labels so a reader knows what a number means, and use std::endl or a newline when you want the next output on a new line.

This chapter applies that idea to **shape console output with new lines**. Trace the values used by each expression and predict the result before running the program. The examples are small on purpose: change one value, compile again, and explain what changed.

## Example 1

```cpp
#include <iostream>
int main() {
    std::cout << "Total: " << 7 + 5 << std::endl;
}
```

Expected result: Total: 12

## Example 2

```cpp
#include <iostream>
int main() {
    std::cout << "Welcome to the workshop" << std::endl;
    std::cout << "Ready to experiment" << std::endl;
}
```

Expected result: Two labeled messages appear on separate lines.

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check boundary cases, such as an empty value, the first item, and the last item.
- Enable compiler warnings and read the first diagnostic carefully.

## Solved review questions

1. **What is the central idea?** Console output lets a program report labels, values, and results.
2. **What should you predict before running an example?** The values each expression uses and the result it produces.
3. **Why change one value at a time?** It makes the cause of a changed result easy to identify.

## Solved exercises

1. **Exercise: What does Example 1 show?** It demonstrates the chapter idea in a minimal program. Its expected result is Total: 12.
2. **Exercise: How can you test Example 2 with a different case?** Change one initialized value, run the program, and trace how that value affects the output. This controlled change is the solution method.

## Solved coding challenge: Build a tiny shape console output with new lines demo

Write a small program that demonstrates the topic with a familiar value. One complete solution is:

```cpp
#include <iostream>
int main() {
    int seats = 18;
    std::cout << "Seats available: " << seats << std::endl;
}
```

Expected result: Seats available: 18. Change one input or initializer and check the new result.

| Previous: [Chapter 007 - Display Numbers and Calculated Results](007-display-numbers-and-calculated-results.md) | [All chapters](../README.md) | Next: [Chapter 009 - Leave Helpful Notes in Source Code](009-leave-helpful-notes-in-source-code.md) |
| --- | --- | --- |
## References

- [std::endl](https://en.cppreference.com/w/cpp/io/manip/endl)
