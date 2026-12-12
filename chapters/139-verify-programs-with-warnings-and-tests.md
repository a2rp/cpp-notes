# Chapter 139 - Verify Programs with Warnings and Tests

| Previous: [Chapter 138 - Use Modern C++ Type and Compile-Time Tools](138-use-modern-cpp-type-and-compile-time-tools.md) | [All chapters](../README.md) | Next: [All chapters](../README.md) |
| --- | --- | --- |

## Core idea

Compilation only checks some classes of mistakes. A reliable workflow also enables compiler warnings, tests expected behavior with repeatable cases, and uses runtime tools to find memory and undefined-behavior errors. When a bug appears, make a small test that reproduces it, fix the cause, and keep the test so the problem does not quietly return.

## Enable useful compiler warnings

With GCC or Clang, start a project build with warnings enabled:

```text
g++ -std=c++17 -Wall -Wextra -Wpedantic -Wconversion main.cpp -o app
```

The warning set and wording vary by compiler. Fix warnings you understand instead of hiding them. On MSVC, `/W4` enables a useful warning level:

```text
cl /std:c++17 /W4 main.cpp
```

Warnings can catch suspicious conversions, unused values, and other issues before runtime. They do not prove the program is correct.

## Write repeatable tests

A test compares actual behavior with a known expected result. Use normal values, boundaries, empty cases, and invalid inputs where the function contract allows them:

```cpp
#include <iostream>

int square(int value) {
    return value * value;
}

bool checkSquare(int input, int expected) {
    int actual = square(input);
    if (actual == expected) return true;
    std::cerr << "square(" << input << ") expected " << expected
              << " but got " << actual << '\n';
    return false;
}

int main() {
    bool passed = checkSquare(4, 16);
    passed = checkSquare(0, 0) && passed;
    passed = checkSquare(-3, 9) && passed;
    if (!passed) return 1;
    std::cout << "All checks passed\n";
}
```

Expected result: `All checks passed`, and the process returns success. A failed check prints the mismatch and returns a non-zero status.

`assert` is useful for checking assumptions during development, but standard assertions can be disabled when `NDEBUG` is defined. Do not use `assert` as the only mechanism for validating user input or testing a release build.

## Run tests through CTest

CMake can build a test executable and register it with CTest:

```cmake
cmake_minimum_required(VERSION 3.20)
project(MathChecks LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(CTest)
add_executable(math_checks math_checks.cpp)
add_test(NAME math_checks COMMAND math_checks)
```

Configure, build, and run the registered tests:

```text
cmake -S . -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

CTest reports a non-zero test program as a failed test and shows its output when a test fails.

## Look for memory and undefined behavior errors

Where the compiler supports sanitizers, build a debug version with AddressSanitizer and UndefinedBehaviorSanitizer:

```text
g++ -std=c++17 -g -fsanitize=address,undefined -fno-omit-frame-pointer main.cpp -o app
```

Run the program with representative inputs. Sanitizers can report errors such as out-of-bounds access, use-after-free, and several forms of undefined behavior. Support depends on the compiler and platform, and a clean run does not prove the absence of every bug.

## A practical debugging loop

1. Reproduce the failure with a small input.
2. Identify the expected result and compare it with the actual result.
3. Use a debugger breakpoint or a temporary diagnostic to inspect values near the fault.
4. Change one cause, rebuild, and run the reproducing test.
5. Run the nearby tests to check that the fix did not break another behavior.
6. Keep the regression test and remove temporary logging that no longer helps.

## Good habits

- Compile with warnings during normal development.
- Give tests names that describe behavior, not implementation details.
- Include boundary and failure cases, not only the happy path.
- Make test failures return a non-zero process status so build tools can detect them.
- Use sanitizers in development builds when available.
- Keep production input validation separate from debug assertions.

## Solved review questions

1. **Do warnings prove a program is correct?** No. They identify suspicious code that deserves review, but cannot verify every runtime behavior.
2. **Why should a failed test return a non-zero status?** Build and test tools use the status to recognize failure automatically.
3. **Can a clean sanitizer run prove there are no memory bugs?** No. It only reports problems reached during that run and supported by the sanitizer.
4. **Can `assert` replace input validation?** No. Assertions may be disabled and are meant for program assumptions, not untrusted input.

## Solved exercises

1. **Exercise: Which command enables common GCC warnings?** `g++ -Wall -Wextra -Wpedantic ...`.
2. **Exercise: What should a test do when actual output differs from expected output?** Report the mismatch and return a non-zero status.
3. **Exercise: How do you ask CTest to show output from failing tests?** Run `ctest --test-dir build --output-on-failure`.
4. **Exercise: Why test both zero and a negative value for `square`?** They exercise cases that ordinary positive inputs would not cover.

## Solved coding challenge: Add boundary tests for a safe percentage function

**Task:** Accept percentages from 0 through 100 inclusive and reject anything outside the range. Test the lower bound, upper bound, and one invalid value on each side.

```cpp
#include <iostream>

bool validPercent(int value) {
    return value >= 0 && value <= 100;
}

bool expect(bool actual, bool expected, int value) {
    if (actual == expected) return true;
    std::cerr << "unexpected result for " << value << '\n';
    return false;
}

int main() {
    bool passed = expect(validPercent(-1), false, -1);
    passed = expect(validPercent(0), true, 0) && passed;
    passed = expect(validPercent(100), true, 100) && passed;
    passed = expect(validPercent(101), false, 101) && passed;
    if (!passed) return 1;
    std::cout << "4 boundary checks passed\n";
}
```

Expected result: `4 boundary checks passed`.

| Previous: [Chapter 138 - Use Modern C++ Type and Compile-Time Tools](138-use-modern-cpp-type-and-compile-time-tools.md) | [All chapters](../README.md) | Next: [All chapters](../README.md) |
| --- | --- | --- |

## References

- [C++ Core Guidelines: testing](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#S-testing)
