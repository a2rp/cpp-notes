# Chapter 043 - Build Boolean Expressions

| Previous: [Chapter 042 - Represent Conditions as Boolean Values](042-represent-conditions-as-boolean-values.md) | [All chapters](../README.md) | Next: [Chapter 044 - Use Boolean Values in Simple Rules](044-use-boolean-values-in-simple-rules.md) |
| --- | --- | --- |

## Core idea

A bool stores true or false. Comparisons produce Boolean results and logical operators combine tests. Use std::boolalpha to display the words true and false. Write compound conditions so each part has a clear meaning.
Apply this idea to **build boolean expressions**. Trace the values in each expression and predict the result before running the program. Change one value at a time, rebuild, and explain what changed.

## Example 1

```cpp
#include <iostream>
int main() {
    bool hasTicket = true;
    bool isAdult = false;
    std::cout << std::boolalpha << (hasTicket || isAdult) << std::endl;
}
```

Expected result: true

## Example 2

```cpp
#include <iostream>
int main() {
    int price = 45;
    std::cout << std::boolalpha << (price <= 50) << std::endl;
}
```

Expected result: true

## Good habits

- Initialize values before reading them.
- Prefer descriptive names and direct expressions.
- Check edge cases such as zero, empty input, and first or last valid positions.
- Read compiler warnings and fix the problems you understand.

## Solved review questions

1. **What is the key idea?** The example applies build boolean expressions
 to a C++ program.
2. **What should you predict before running an example?** Its result and the values each operation uses.
3. **Why change one input at a time?** It reveals which value caused the output to change.

## Solved exercises

1. **Exercise: What does Example 1 show?** It applies this chapter idea; expected result: true.
2. **Exercise: How can you test another case?** Change one initializer, run again, and trace its effect on the result.

## Solved coding challenge: Demonstrate build boolean expressions


Write a compact program that demonstrates the topic. One complete solution is:

```cpp
#include <iostream>
int main() {
    bool hasTicket = true;
    bool isAdult = false;
    std::cout << std::boolalpha << (hasTicket || isAdult) << std::endl;
}
```

Expected result: true
. Change an input or initializer and verify the new result.

| Previous: [Chapter 042 - Represent Conditions as Boolean Values](042-represent-conditions-as-boolean-values.md) | [All chapters](../README.md) | Next: [Chapter 044 - Use Boolean Values in Simple Rules](044-use-boolean-values-in-simple-rules.md) |
| --- | --- | --- |




## References

- [Logical operators](https://en.cppreference.com/w/cpp/language/operator_logical)
