# Chapter 108 - Write Type-Independent Functions and Classes

| Previous: [Chapter 107 - Give a User Type Natural Operators](107-give-a-user-type-natural-operators.md) | [All chapters](../README.md) | Next: [Chapter 109 - Persist Data in Files](109-persist-data-in-files.md) |
| --- | --- | --- |

## Core idea

A template describes code parameterized by a type or value. The compiler generates a specialization when it sees a use with concrete types. Template argument deduction infers types from arguments; operations used in the body must be valid for those types.

## Example 1

```cpp
#include <iostream>
template <typename T>
T larger(T first, T second) { return first > second ? first : second; }
int main() { std::cout << larger(4, 9) << ' ' << larger(2.5, 1.5) << '\n'; }
```

Expected result: 9 2.5

## Example 2

```cpp
#include <iostream>
#include <string>
template <typename T>
class Pair { public: T first; T second; };
int main() { Pair<std::string> names{"Asha", "Ravi"}; std::cout << names.first << ' ' << names.second << '\n'; }
```

Expected result: Asha Ravi

## Good habits

- Keep template definitions visible where they are instantiated, commonly in headers. Begin with a small type requirement and use standard algorithms when they already solve the task.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **When does a function template become a concrete function?** When the compiler instantiates it for argument types at a use site.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 9 2.5.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Write a template function that returns the first argument and use it with an integer and a string.

**Task:** Write a template function that returns the first argument and use it with an integer and a string. One complete solution is:

```cpp
#include <iostream>
#include <string>
template <typename T>
T echo(T value) { return value; }
int main() { std::cout << echo(12) << ' ' << echo(std::string("ready")) << '\n'; }
```

Expected result: 12 ready

| Previous: [Chapter 107 - Give a User Type Natural Operators](107-give-a-user-type-natural-operators.md) | [All chapters](../README.md) | Next: [Chapter 109 - Persist Data in Files](109-persist-data-in-files.md) |
| --- | --- | --- |

## References

- [Templates](https://en.cppreference.com/w/cpp/language/templates)
