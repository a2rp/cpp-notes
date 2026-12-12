# Chapter 002 - Understand What C++ Can Do

| Previous: [Chapter 001 - Map Your First Steps into C++](001-map-your-first-steps-into-cpp.md) | [All chapters](../README.md) | Next: [Chapter 003 - Set Up and Run a C++ Program](003-set-up-and-run-a-cpp-program.md) |
| --- | --- | --- |

## What C++ is

C++ is a general-purpose programming language. You describe data and operations in source code, then a compiler translates that code into a program for a target system. C++ gives programmers tools for both high-level design and close control over resources, so it is used in areas such as game engines, desktop applications, simulations, and embedded software.

The language has evolved over decades. Modern C++ includes safer and more expressive tools such as `std::string`, `std::vector`, and smart pointers. In these notes we will learn fundamentals first and introduce modern library tools when they fit the topic.

## A program is a set of precise instructions

Consider a program that converts a measurement from hours to minutes:

```cpp
#include <iostream>

int main() {
    int hours = 3;
    int minutes = hours * 60;
    std::cout << minutes << " minutes" << '\n';
    return 0;
}
```

The computer follows the statements in order: store `3`, calculate `3 * 60`, then display `180 minutes`. Small, explicit steps make the program easier to reason about.

Here is a second example that uses C++ standard library text:

```cpp
#include <iostream>
#include <string>

int main() {
    std::string tool = "C++";
    std::cout << "Today I am exploring " << tool << '.' << '\n';
}
```

`std::string` stores text. `std::cout` can combine text, variables, and characters in one output expression.

## Why choose C++?

C++ is useful when an application needs responsive performance, broad platform support, or explicit control over resources. It also teaches foundational programming ideas: types, functions, memory, and how a program is built. These strengths come with responsibility. Low-level choices can create bugs, so later chapters will show safer patterns and common mistakes.

## Review questions with answers

1. **What does general-purpose mean?** The language can be used to build many kinds of software rather than one narrow category.
2. **What is the role of a compiler?** It translates source code into a runnable form for a target platform.
3. **Why are small ordered statements useful?** They make each calculation and action easier to inspect and test.

## Solved exercises

1. **Exercise: If `hours` is `5`, how many minutes does the conversion example calculate?** `5 * 60`, which is `300` minutes.
2. **Exercise: Which header is needed for `std::string`?** Include `<string>`.

## Solved coding challenge: Estimate a short trip

Create a program that stores a trip duration in hours and prints its equivalent in minutes and seconds.

```cpp
#include <iostream>

int main() {
    int hours = 2;
    int minutes = hours * 60;
    int seconds = minutes * 60;

    std::cout << hours << " hours = " << minutes << " minutes = "
              << seconds << " seconds" << '\n';
    return 0;
}
```

The result is `2 hours = 120 minutes = 7200 seconds`. Change `hours` to `1` and verify that both derived values change.

| Previous: [Chapter 001 - Map Your First Steps into C++](001-map-your-first-steps-into-cpp.md) | [All chapters](../README.md) | Next: [Chapter 003 - Set Up and Run a C++ Program](003-set-up-and-run-a-cpp-program.md) |
| --- | --- | --- |
## References

- [C++ overview and resources](https://en.cppreference.com/w/cpp/resources)
