# 002 - Set Up a C++ Compiler

**Course section:** Getting started

**Prerequisites:** Chapter 001 - Meet C++ and Its First Program

**Core idea:** A compiler turns a `.cpp` source file into an executable. An editor helps you write the source, while the compiler checks and builds it. You can use either an editor with an integrated build tool or a terminal.

| [Previous: Meet C++ and Its First Program](001-meet-cpp-and-its-first-program.md) | [All chapters](../README.md) | [All chapters](../README.md) |
| --- | :---: | --- |

## Check whether a compiler is available

Open a terminal and check for a compiler command:

```sh
g++ --version
```

Clang users can check `clang++ --version`. With Microsoft Visual C++, open a Developer Command Prompt and run `cl`. A version response means the command is available in that terminal. If the command is not found, install a C++ toolchain and ensure its compiler directory is available to the shell, or use the toolchain's configured developer terminal.

An IDE is not itself the C++ language. It is an application that can combine a text editor, compiler integration, debugger, and project tools.

## Build with GCC or Clang

Save the first chapter's program as `hello.cpp`, then build it with warnings enabled:

```sh
g++ -std=c++17 -Wall -Wextra -Wpedantic hello.cpp -o hello
```

To run on macOS or Linux, use `./hello`. In PowerShell on Windows, use `./hello.exe` or `hello.exe`, depending on the shell configuration.

Clang uses a similar command:

```sh
clang++ -std=c++17 -Wall -Wextra -Wpedantic hello.cpp -o hello
```

## Build with Microsoft Visual C++

From a Visual Studio Developer Command Prompt, build with:

```text
cl /std:c++17 /W4 /EHsc hello.cpp /Fe:hello.exe
```

Run `hello.exe` from that prompt. Compiler flags differ between toolchains, so use the command appropriate for the compiler you selected.

## Understand the build command

- `-std=c++17` selects the language edition for GCC or Clang.
- `-Wall`, `-Wextra`, and `-Wpedantic` enable useful diagnostics.
- `hello.cpp` is the source file.
- `-o hello` names the generated executable for GCC or Clang.
- MSVC uses its own options such as `/std:c++17` and `/Fe:hello.exe`.

Warnings are clues that deserve attention. Fix them when possible instead of suppressing them without understanding the reason.

## Common setup problems

- **Command not found:** the compiler is missing or its executable folder is not configured for that terminal.
- **File not found:** confirm the terminal is in the folder containing `hello.cpp`, or provide the correct file path.
- **Linker errors:** make sure the source contains `main` and the C++ compiler driver is being used.
- **IDE builds but terminal does not:** the IDE may use its own configured toolchain that is not available on the shell path.

## Solved review questions

1. **What is the difference between an editor and a compiler?** An editor changes source text; a compiler translates source code and reports diagnostics.
2. **Why use warning options?** They help find suspicious or non-portable code before it becomes a runtime problem.
3. **Can you pass GCC flags unchanged to MSVC?** No. Each compiler has its own command-line options.

## Solved exercises

1. **Build `hello.cpp` with GCC or Clang.** Run `g++ -std=c++17 -Wall -Wextra -Wpedantic hello.cpp -o hello`, then execute the generated program.
2. **Build it with MSVC.** In the Developer Command Prompt, run `cl /std:c++17 /W4 /EHsc hello.cpp /Fe:hello.exe`, then run `hello.exe`.

## Solved coding challenge: verify a local C++ setup

Create `setup_check.cpp`:

```cpp
#include <iostream>

int main()
{
    std::cout << "C++ compiler is building this program.\n";
    return 0;
}
```

Build it with the compiler command for your toolchain and run the executable. A successful setup prints `C++ compiler is building this program.`. If building fails, use the error category above to check the source path, compiler command, and terminal configuration.
