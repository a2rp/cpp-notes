# 001 - Meet C++ and Its First Program

**Course section:** Getting started

**Prerequisites:** None

**Core idea:** C++ is a compiled, general-purpose programming language used to build everything from command-line tools and games to large applications. A C++ program starts at `main`, and a compiler translates its source code into a program the computer can run.

| [All chapters](../README.md) | [All chapters](../README.md) | [Next: Set Up a C++ Compiler](002-set-up-a-cpp-compiler.md) |
| --- | :---: | --- |

## What C++ is

C++ supports several styles of programming. You can write direct functions, organize data and behavior into classes, and use generic templates to write reusable code. Beginners can start with small functions and values before learning those larger ideas.

C++ shares some syntax with C, but it is a separate language with its own standard library and features. A C program is not automatically a C++ program, and C++ code should be compiled with a C++ compiler.

## Your first C++ program

Create a file named `hello.cpp`:

```cpp
#include <iostream>

int main()
{
    std::cout << "Hello, C++!\n";
    return 0;
}
```

The output is:

```text
Hello, C++!
```

`#include <iostream>` makes standard input and output tools available. `int main()` is where this program begins. The braces mark the function body. `std::cout` writes text to the console, `<<` sends a value to the output stream, and `\n` ends the line. `return 0` reports successful completion.

## Compile, then run

With GCC or a compatible compiler available in your terminal, compile the source:

```sh
g++ -std=c++17 -Wall -Wextra -Wpedantic hello.cpp -o hello
```

Then run the program:

```sh
./hello
```

On Windows, the executable is usually `hello.exe`, so run `hello.exe` from PowerShell or Command Prompt. A compiler error means the source could not be translated. A runtime result appears only after compilation succeeds and the executable is run.

## Change the output

One program can print several pieces of text:

```cpp
#include <iostream>

int main()
{
    std::cout << "Name: Mira\n";
    std::cout << "Course: C++ basics\n";
    return 0;
}
```

Each `std::cout` expression can contain text, values, or a chain of values. Statements usually end with a semicolon.

## Solved review questions

1. **What is the entry point of this program?** `main` is the function where execution begins.
2. **Why do we include `<iostream>`?** It declares standard stream tools such as `std::cout`.
3. **What does the compiler do?** It translates C++ source code into a program the operating system can run, while reporting problems it detects.

## Solved exercises

1. **Print your name on one line.** Replace the greeting with `std::cout << "Name: Ashish\n";`. The program prints `Name: Ashish`.
2. **Print two lines.** Write `std::cout << "First line\nSecond line\n";`. The newline characters place the words on separate lines.

## Solved coding challenge: introduce a learner

Write a program that prints a learner's name, current subject, and a reason for learning C++.

```cpp
#include <iostream>

int main()
{
    std::cout << "Learner: Asha\n";
    std::cout << "Subject: C++\n";
    std::cout << "Goal: Build useful programs step by step\n";
    return 0;
}
```

The program prints three labeled lines and exits successfully. Change the example values to make the introduction your own.
