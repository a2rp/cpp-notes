# Chapter 059 - Automate a Repeated Calculation

| Previous: [Chapter 058 - Visit Every Item with a Range Loop](058-visit-every-item-with-a-range-loop.md) | [All chapters](../README.md) | Next: [Chapter 060 - Stop a Loop When the Goal Is Reached](060-stop-a-loop-when-the-goal-is-reached.md) |
| --- | --- | --- |

## Core idea

Every loop needs a starting state, a condition that eventually becomes false, and progress on each pass. A while loop checks before repeating, a do-while loop checks after one pass, and a for loop keeps counting steps together.
Apply this idea to **automate a repeated calculation**. Trace the values in each expression and predict the result before running the program. Change one value at a time, rebuild, and explain what changed.

## Example 1

```cpp
#include <iostream>
int main() {
    int count = 3;
    while (count > 0) { std::cout << count << " "; --count; }
    std::cout << "Go!" << std::endl;
}
```

Expected result: 3 2 1 Go!

## Example 2

```cpp
#include <iostream>
int main() {
    for (int day = 1; day <= 3; ++day) std::cout << day << " ";
    std::cout << std::endl;
}
```

Expected result: 1 2 3

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check edge cases such as zero, empty input, and first or last valid positions.
- Read compiler warnings and fix the problems you understand.

## Solved review questions

1. **What is the key idea?** The example applies automate a repeated calculation
 to a C++ program.
2. **What should you predict before running an example?** Its result and the values each operation uses.
3. **Why change one input at a time?** It reveals which value caused the output to change.

## Solved exercises

1. **Exercise: What does Example 1 show?** It applies this chapter idea; expected result: 3 2 1 Go!.
2. **Exercise: How can you test another case?** Change one initializer, run again, and trace its effect on the result.

## Solved coding challenge: Demonstrate automate a repeated calculation


Write a compact program that demonstrates the topic. One complete solution is:

```cpp
#include <iostream>
int main() {
    int count = 3;
    while (count > 0) { std::cout << count << " "; --count; }
    std::cout << "Go!" << std::endl;
}
```

Expected result: 3 2 1 Go!
. Change an input or initializer and verify the new result.

| Previous: [Chapter 058 - Visit Every Item with a Range Loop](058-visit-every-item-with-a-range-loop.md) | [All chapters](../README.md) | Next: [Chapter 060 - Stop a Loop When the Goal Is Reached](060-stop-a-loop-when-the-goal-is-reached.md) |
| --- | --- | --- |



## References

- [for loop](https://en.cppreference.com/w/cpp/language/for)
