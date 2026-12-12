# Chapter 131 - Keep Names Organized with Namespaces

| Previous: [Chapter 130 - Solve Common Tasks with Standard Algorithms](130-solve-common-tasks-with-standard-algorithms.md) | [All chapters](../README.md) | Next: [Chapter 132 - Choose Practical Standard Library Tools](132-choose-practical-standard-library-tools.md) |
| --- | --- | --- |

## Core idea

A namespace groups related names and reduces collisions between libraries or project modules. Qualify a name with `namespace::name`, or use a narrow using declaration inside a small scope. Avoid `using namespace std;` in headers because it can affect every file that includes them.

## Example 1

```cpp
#include <iostream>
namespace geometry { int area(int width, int height) { return width * height; } }
int main() { std::cout << geometry::area(6, 4) << '\n'; }
```

Expected result: 24

## Example 2

```cpp
#include <iostream>
namespace app { namespace version { int major = 2; } }
int main() { std::cout << app::version::major << '\n'; }
```

Expected result: 2

## Good habits

- Give project namespaces distinctive names. Keep implementation names out of the global namespace when a project grows.
- Include the header that declares each standard library feature you use.
- Check ordering, membership, empty-state, and mutation behavior before relying on it.

## Solved review questions

1. **Why avoid a broad using namespace directive in a header?** It injects names into every including file's scope and can create collisions.
2. **What should you check in an API declaration?** The parameter and return types, side effects, and relevant guarantees.
3. **Why test an edge case?** It can show where your assumptions about data or container behavior fail.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 24.
2. **Exercise: Name one useful check.** Check empty input, duplicate data, ordering, or the relevant operation's return value.

## Solved coding challenge: Create a namespace for a temperature conversion helper and call it with a qualified name.

**Task:** Create a namespace for a temperature conversion helper and call it with a qualified name. One complete solution is:

```cpp
#include <iostream>
namespace weather { double toCelsius(double f) { return (f - 32.0) * 5.0 / 9.0; } }
int main() { std::cout << weather::toCelsius(68) << '\n'; }
```

Expected result: 20

| Previous: [Chapter 130 - Solve Common Tasks with Standard Algorithms](130-solve-common-tasks-with-standard-algorithms.md) | [All chapters](../README.md) | Next: [Chapter 132 - Choose Practical Standard Library Tools](132-choose-practical-standard-library-tools.md) |
| --- | --- | --- |

## References

- [Namespaces](https://en.cppreference.com/w/cpp/language/namespace)
