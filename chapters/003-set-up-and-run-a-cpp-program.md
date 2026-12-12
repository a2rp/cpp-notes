# Chapter 003 - Set Up and Run a C++ Program

| Previous: [Chapter 002 - Understand What C++ Can Do](002-understand-what-cpp-can-do.md) | [All chapters](../README.md) | Next: [Chapter 004 - Read the Shape of a C++ Program](004-read-the-shape-of-a-cpp-program.md) |
| --- | --- | --- |

## Your first build

To write C++, you need a text editor and a compiler. A compiler such as GCC, Clang, or Microsoft's C++ compiler can translate a `.cpp` source file. An IDE may bundle an editor, compiler configuration, and run button, while a command-line workflow makes each build step visible.

Save this as `hello.cpp`:

```cpp
#include <iostream>

int main() {
    std::cout << "Hello from C++!" << '\n';
    return 0;
}
```

With GCC or Clang, a typical command is `g++ -std=c++17 -Wall -Wextra hello.cpp -o hello`. Run the resulting program from your terminal. On Windows the executable is commonly `hello.exe`; on macOS or Linux it is commonly `./hello`. IDE menus differ, but the same source and compile-run idea applies.

Compiler flags are helpful: `-std=c++17` selects a language standard, while `-Wall -Wextra` asks GCC or Clang to report many useful warnings. Fix warnings rather than ignoring them as your programs grow.

## Read the program from top to bottom

- `#include <iostream>` provides standard console input/output declarations.
- `int main()` defines the program's entry point.
- Braces mark the body of `main`.
- `std::cout` sends output to the console.
- `return 0;` indicates normal completion.

The next small program prints a label and a calculation:

```cpp
#include <iostream>

int main() {
    std::cout << "Items: " << 4 + 3 << '\n';
    return 0;
}
```

Its output is `Items: 7`. The compiler performs `4 + 3` before the stream displays the result.

## Common first-run problems

If the compiler says a file cannot be found, check the current folder and filename. If the linker cannot find `main`, confirm that the source contains `int main()`. If the program builds but prints nothing, check that an output statement actually runs. Compiler error messages often include a file and line number; start reading at the first error.

## Solved review questions

1. **What is the source file extension used here?** `.cpp`.
2. **What does a compiler do?** It translates source code and reports problems it can detect.
3. **Why enable warnings?** They can reveal suspicious code before it becomes a runtime bug.

## Solved exercises

1. **Exercise: Which line provides `std::cout`?** `#include <iostream>`.
2. **Exercise: What should you inspect if the output is missing?** Confirm the program reaches the `std::cout` statement and that the compiled executable is the one being run.

## Solved coding challenge: Print a build badge

Make a program that prints a project name and a successful-build message.

```cpp
#include <iostream>

int main() {
    std::cout << "Project: Pocket Planner" << '\n';
    std::cout << "Build check: ready" << '\n';
    return 0;
}
```

Compile the file, run it, then edit the project name and rebuild. Rebuilding after edits ensures that you are testing the newest source.

| Previous: [Chapter 002 - Understand What C++ Can Do](002-understand-what-cpp-can-do.md) | [All chapters](../README.md) | Next: [Chapter 004 - Read the Shape of a C++ Program](004-read-the-shape-of-a-cpp-program.md) |
| --- | --- | --- |
## References

- [C++ compiler setup tutorial](https://www.learncpp.com/cpp-tutorial/introduction-to-cpp-development/)
