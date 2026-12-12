# Chapter 066 - Organize Values in a Two-Dimensional Array

| Previous: [Chapter 065 - Use an Array for a Small Collection](065-use-an-array-for-a-small-collection.md) | [All chapters](../README.md) | Next: [Chapter 067 - Group Related Fields in a Structure](067-group-related-fields-in-a-structure.md) |
| --- | --- | --- |

## Core idea

An array stores a fixed collection of same-type elements. Index zero is the first element, so the last valid index is its size minus one. Iterate with a range-based for loop when possible and never access outside the array bounds.
Apply this idea to **organize values in a two-dimensional array**. Trace the values in each expression and predict the result before running the program. Change one value at a time, rebuild, and explain what changed.

## Example 1

```cpp
#include <iostream>
int main() {
    int grid[2][2] = {{1, 2}, {3, 4}};
    std::cout << grid[1][0] << std::endl;
}
```

Expected result: 3

## Example 2

```cpp
#include <iostream>
int main() {
    int values[] = {3, 5, 7};
    int total = 0;
    for (int value : values) total += value;
    std::cout << total << std::endl;
}
```

Expected result: 15

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check edge cases such as zero, empty input, and first or last valid positions.
- Read compiler warnings and fix the problems you understand.

## Solved review questions

1. **What is the key idea?** The example applies organize values in a two-dimensional array
 to a C++ program.
2. **What should you predict before running an example?** Its result and the values each operation uses.
3. **Why change one input at a time?** It reveals which value caused the output to change.

## Solved exercises

1. **Exercise: What does Example 1 show?** It applies this chapter idea; expected result: 3.
2. **Exercise: How can you test another case?** Change one initializer, run again, and trace its effect on the result.

## Solved coding challenge: Demonstrate organize values in a two-dimensional array


Write a compact program that demonstrates the topic. One complete solution is:

```cpp
#include <iostream>
int main() {
    int grid[2][2] = {{1, 2}, {3, 4}};
    std::cout << grid[1][0] << std::endl;
}
```

Expected result: 3
. Change an input or initializer and verify the new result.

| Previous: [Chapter 065 - Use an Array for a Small Collection](065-use-an-array-for-a-small-collection.md) | [All chapters](../README.md) | Next: [Chapter 067 - Group Related Fields in a Structure](067-group-related-fields-in-a-structure.md) |
| --- | --- | --- |



## References

- [Multidimensional arrays](https://en.cppreference.com/w/cpp/language/array)
