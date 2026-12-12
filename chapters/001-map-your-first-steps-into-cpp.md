# Chapter 001 - Map Your First Steps into C++

| Previous: [All chapters](../README.md) | [All chapters](../README.md) | Next: [Chapter 002 - Understand What C++ Can Do](002-understand-what-cpp-can-do.md) |
| --- | --- | --- |

## What you will learn

This opening chapter gives you a map of the course and a way to study C++ without trying to memorize everything at once. C++ is a compiled, general-purpose language used for applications where control over performance and resources matters. You can use it for games, desktop tools, embedded devices, simulations, and many other programs.

The course starts with tiny programs, then builds up through values, decisions, repetition, collections, functions, and object-oriented design. Later chapters cover pointers, dynamic memory, and smart pointers. Those topics make more sense after you can already read and write small programs.

## A useful learning loop

For every new idea, follow the same cycle:

1. Read a short explanation and predict what the code will do.
2. Type the example yourself instead of copying it blindly.
3. Compile and run it, then compare the result with your prediction.
4. Change one value or line and observe the effect.
5. Solve a small exercise before moving forward.

For example, if a program prints a total, change its input values and verify the arithmetic. This habit helps you notice both syntax mistakes and incorrect assumptions.

## How C++ code becomes a program

A C++ source file is commonly saved with a `.cpp` extension. A compiler translates that source into a program your operating system can run. The broad workflow is:

```text
source code -> compiler -> executable program -> output
```

Here is a tiny complete program to recognize as we build the course:

```cpp
#include <iostream>

int main() {
    std::cout << "I am learning C++" << '\n';
    return 0;
}
```

`#include <iostream>` makes standard input and output tools available. `main` is where this program begins. `std::cout` writes text, and `return 0` reports that the program finished successfully. The next chapters unpack each part carefully.

Another simple example uses two output lines:

```cpp
#include <iostream>

int main() {
    std::cout << "First experiment" << '\n';
    std::cout << "Second experiment" << '\n';
}
```

This course uses standard C++ style and introduces features in small steps. When a later chapter uses a feature such as a vector or a smart pointer, it will explain the required header and why the feature is useful.

## Review questions with answers

1. **Why compile a C++ source file?** The compiler checks and translates the source into an executable form that the computer can run.
2. **Where does a simple C++ program begin?** Execution begins in the `main` function.
3. **Why should you type examples yourself?** Typing and experimenting helps you connect each symbol to the program's behavior and spot mistakes early.

## Solved exercises

1. **Exercise: Name three steps in the learning loop.** Predict the result, run the program, and change one thing to test your understanding.
2. **Exercise: In the sample, which expression writes text?** `std::cout << "I am learning C++" << '\n';` writes the text and then a newline.

## Solved coding challenge: Your first course greeting

Write a complete program that prints a greeting and one goal for your study session.

```cpp
#include <iostream>

int main() {
    std::cout << "Welcome to my C++ practice" << '\n';
    std::cout << "Goal: understand one idea and test it" << '\n';
    return 0;
}
```

The solution uses two output statements so each message appears on its own line. Compile it, then replace the goal with something specific you want to learn.

| Previous: [All chapters](../README.md) | [All chapters](../README.md) | Next: [Chapter 002 - Understand What C++ Can Do](002-understand-what-cpp-can-do.md) |
| --- | --- | --- |
## References

- [C++ language reference](https://en.cppreference.com/w/cpp/language)
