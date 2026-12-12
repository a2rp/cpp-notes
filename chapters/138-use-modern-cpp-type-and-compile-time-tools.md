# Chapter 138 - Use Modern C++ Type and Compile-Time Tools

| Previous: [Chapter 137 - Choose Useful Standard Library Types](137-choose-useful-standard-library-types.md) | [All chapters](../README.md) | Next: [Chapter 139 - Verify Programs with Warnings and Tests](139-verify-programs-with-warnings-and-tests.md) |
| --- | --- | --- |

## Core idea

Modern C++ adds tools that help express intent and catch mistakes earlier. A scoped enumeration keeps its values inside a named type. `constexpr` allows an expression to be evaluated at compile time when its inputs are constant. `if constexpr` selects a template branch during compilation. C++20's `std::span` is a non-owning view over contiguous elements that carries a size.

Know the minimum language version for each feature. The examples in this chapter use C++17 unless a section explicitly says C++20. You can request a standard with `g++ -std=c++17 file.cpp` or set `CMAKE_CXX_STANDARD` in a CMake project.

## Use `enum class` for named states

An unscoped enum can leak names into the surrounding scope and convert to an integer. A scoped enum keeps names qualified and avoids implicit integer conversion:

```cpp
#include <iostream>

enum class OrderState { newOrder, packed, shipped };

int main() {
    OrderState state = OrderState::packed;
    if (state == OrderState::packed) std::cout << "ready to ship\n";
}
```

Expected result: `ready to ship`.

Convert to a numeric value explicitly with `static_cast` only when a number is needed:

```cpp
#include <iostream>

enum class Level { low = 1, medium = 2, high = 3 };

int main() {
    int value = static_cast<int>(Level::high);
    std::cout << value << '\n';
}
```

Expected result: `3`.

## Evaluate simple work at compile time

A `constexpr` function can be evaluated at compile time when called with constant expressions. It can also run at runtime when inputs are not known until runtime. `static_assert` asks the compiler to verify a condition:

```cpp
constexpr int square(int value) {
    return value * value;
}

static_assert(square(6) == 36);
```

No runtime output is produced. Compilation succeeds only if the assertion is true.

Do not add `constexpr` merely to make code look modern. Use it when a value can meaningfully be computed from constants and compile-time checking is useful.

## Select a template branch with `if constexpr`

In C++17, `if constexpr` discards the branch that does not apply to the instantiated type:

```cpp
#include <iostream>
#include <type_traits>

template <typename T>
void describe(T value) {
    if constexpr (std::is_integral_v<T>) {
        std::cout << "whole number: " << value << '\n';
    } else {
        std::cout << "other numeric value: " << value << '\n';
    }
}

int main() {
    describe(7);
    describe(2.5);
}
```

Expected result: `whole number: 7`, then `other numeric value: 2.5`.

## View a contiguous range with `std::span` in C++20

`std::span<T>` does not own data. It points at a contiguous range and remembers its length, so a function can accept arrays and vectors without a separate pointer and count pair. The owner must stay alive for the entire time the span is used.

```cpp
#include <iostream>
#include <span>
#include <vector>

void printValues(std::span<const int> values) {
    for (int value : values) std::cout << value << ' ';
    std::cout << '\n';
}

int main() {
    std::vector<int> scores{81, 92, 87};
    printValues(scores);
}
```

Compile this example as C++20, for example with `g++ -std=c++20 span.cpp -o span`.

Expected result: `81 92 87`.

## Good habits

- Prefer `enum class` for new enumerations unless implicit conversion is specifically part of the design.
- Use `static_assert` to verify compile-time facts that should never change.
- Keep template branches readable, and use `if constexpr` when a branch is invalid for other types.
- Treat `std::span` as a view, not an owner. Never return or store a span whose source data may already be gone.
- State the C++ standard required by a code example or project.

## Solved review questions

1. **How do you name a scoped enum value?** With its type, such as `OrderState::packed`.
2. **When can a `constexpr` function run at compile time?** When it is called in a context requiring a constant expression and its inputs and operations permit constant evaluation.
3. **Does `std::span` own the values it views?** No. The original array or container remains responsible for their lifetime.

## Solved exercises

1. **Exercise: Why does `int state = OrderState::packed;` fail?** A scoped enum does not convert implicitly to an integer. Use an explicit cast if a numeric representation is needed.
2. **Exercise: What does `static_assert(square(6) == 36);` check?** It asks the compiler to verify at compile time that the expression is true.
3. **Exercise: Which standard introduced `std::span`?** C++20.

## Solved coding challenge: Validate a compile-time page size and print a named mode

**Task:** Define a scoped mode enum, choose a mode, and use a compile-time constant for the maximum page size.

```cpp
#include <iostream>

enum class DisplayMode { compact, detailed };
constexpr int maxPageSize = 100;
static_assert(maxPageSize >= 1);

int main() {
    DisplayMode mode = DisplayMode::detailed;
    if (mode == DisplayMode::detailed) std::cout << "Detailed view, max " << maxPageSize << '\n';
}
```

Expected result: `Detailed view, max 100`.

| Previous: [Chapter 137 - Choose Useful Standard Library Types](137-choose-useful-standard-library-types.md) | [All chapters](../README.md) | Next: [Chapter 139 - Verify Programs with Warnings and Tests](139-verify-programs-with-warnings-and-tests.md) |
| --- | --- | --- |

## References

- [Type traits](https://en.cppreference.com/w/cpp/meta)
