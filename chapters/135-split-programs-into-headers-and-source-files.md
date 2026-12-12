# Chapter 135 - Split Programs into Headers and Source Files

| Previous: [Chapter 134 - Read Standard Library Declarations with Confidence](134-read-standard-library-declarations-with-confidence.md) | [All chapters](../README.md) | Next: [Chapter 136 - Copy and Move Objects Safely](136-copy-and-move-objects-safely.md) |
| --- | --- | --- |

## Core idea

A small C++ program can live in one `.cpp` file. As it grows, split the public declarations into a header and the definitions into source files. A header tells other files what functions or types exist. A source file provides their definitions. The compiler processes each source file, then the linker joins the resulting object files into a program. Include guards prevent a header from being processed more than once in the same translation unit.

For a header named `greeting.hpp`, a portable include guard looks like this:

```cpp
#ifndef GREETING_HPP
#define GREETING_HPP

#include <string>

std::string makeGreeting(const std::string& name);

#endif
```

The implementation belongs in a `.cpp` file:

```cpp
#include "greeting.hpp"

std::string makeGreeting(const std::string& name) {
    return "Hello, " + name + "!";
}
```

The program that uses it includes the header:

```cpp
#include <iostream>
#include "greeting.hpp"

int main() {
    std::cout << makeGreeting("Mina") << '\n';
}
```

Compile both source files together with a compiler such as g++:

```text
g++ -std=c++17 -Wall -Wextra -pedantic main.cpp greeting.cpp -o greeting
```

## Example 1

The header contains a declaration. It ends with a semicolon and no body:

```cpp
#ifndef MATH_TOOLS_HPP
#define MATH_TOOLS_HPP

int square(int value);

#endif
```

## Example 2

The definition appears once in a source file. If a non-inline function is defined in multiple source files, the linker will report a duplicate definition:

```cpp
#include "math_tools.hpp"

int square(int value) {
    return value * value;
}
```

## Build with CMake

CMake describes a build project independently of a particular build tool. A minimal `CMakeLists.txt` can name the project, set the language version, and list the source files:

```cmake
cmake_minimum_required(VERSION 3.20)
project(GreetingApp LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

add_executable(greeting main.cpp greeting.cpp)
```

Run configuration and build from the folder containing that file:

```text
cmake -S . -B build
cmake --build build
```

The generated executable location differs across operating systems and build tools. CMake keeps generated files in the build directory instead of mixing them with source files.

## Good habits

- Put declarations in headers and put one non-inline definition in a source file.
- Include the header that declares a function from the source file that defines it. This helps the compiler check that declaration and definition agree.
- Use angle brackets for standard headers and quotes for project headers.
- Keep implementation-only includes in `.cpp` files where possible.
- Do not put `using namespace std;` in a header.
- Use a build directory and keep generated files out of source control.
- Treat a linker error differently from a compiler error. A declaration without a linked definition often compiles and then fails at link time.

## Solved review questions

1. **What belongs in a header?** Public declarations that other source files need to compile against.
2. **What is the job of the linker?** It joins compiled object files and libraries and resolves references to definitions.
3. **Why use an include guard?** It prevents duplicate declarations when a header is included through multiple paths.

## Solved exercises

1. **Exercise: Where should the declaration of `double average(int, int);` go?** In a header such as `statistics.hpp`, enclosed by an include guard.
2. **Exercise: What command compiles `main.cpp` and `statistics.cpp` as C++17 with common warnings?** `g++ -std=c++17 -Wall -Wextra -pedantic main.cpp statistics.cpp -o app`.
3. **Exercise: Why should the function body not be copied into several source files?** A non-inline function must have one definition in the final program or the linker can report a duplicate symbol.

## Solved coding challenge: Split a greeting utility into three files

**Task:** Create a header, an implementation file, and a `main.cpp` that uses a greeting function. The complete solution is:

`greeting.hpp`

```cpp
#ifndef GREETING_HPP
#define GREETING_HPP

#include <string>

std::string makeGreeting(const std::string& name);

#endif
```

`greeting.cpp`

```cpp
#include "greeting.hpp"

std::string makeGreeting(const std::string& name) {
    return "Welcome, " + name;
}
```

`main.cpp`

```cpp
#include <iostream>
#include "greeting.hpp"

int main() {
    std::cout << makeGreeting("Asha") << '\n';
}
```

Build command: `g++ -std=c++17 -Wall -Wextra -pedantic main.cpp greeting.cpp -o greeting`

Expected result: `Welcome, Asha`

| Previous: [Chapter 134 - Read Standard Library Declarations with Confidence](134-read-standard-library-declarations-with-confidence.md) | [All chapters](../README.md) | Next: [Chapter 136 - Copy and Move Objects Safely](136-copy-and-move-objects-safely.md) |
| --- | --- | --- |

## References

- [One-definition rule](https://en.cppreference.com/w/cpp/language/definition)
