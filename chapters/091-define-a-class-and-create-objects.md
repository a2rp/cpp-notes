# Chapter 091 - Define a Class and Create Objects

| Previous: [Chapter 090 - Model a Problem with Objects](090-model-a-problem-with-objects.md) | [All chapters](../README.md) | Next: [Chapter 092 - Give a Class Useful Methods](092-give-a-class-useful-methods.md) |
| --- | --- | --- |

## Core idea

A class defines members shared by its instances, while each object stores its own non-static data. In a class, members are private by default; use public to expose a deliberate interface. Construct an object with its type and a variable name.

## Example 1

```cpp
#include <iostream>
class Lamp { public: bool on = false; };
int main() { Lamp deskLamp; deskLamp.on = true; std::cout << std::boolalpha << deskLamp.on << '\n'; }
```

Expected result: true

## Example 2

```cpp
#include <iostream>
class Score { private: int value = 0; public: int read() const { return value; } };
int main() { Score game; std::cout << game.read() << '\n'; }
```

Expected result: 0

## Good habits

- Encapsulate data by keeping representation private and offering operations that preserve valid state.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **Are class members public by default?** No. Members of class are private by default; a struct's members are public by default.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: true.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Create a class named Badge with a public label and display one object.

**Task:** Create a class named Badge with a public label and display one object. One complete solution is:

```cpp
#include <iostream>
#include <string>
class Badge { public: std::string label; };
int main() { Badge badge; badge.label = "Visitor"; std::cout << badge.label << '\n'; }
```

Expected result: Visitor

| Previous: [Chapter 090 - Model a Problem with Objects](090-model-a-problem-with-objects.md) | [All chapters](../README.md) | Next: [Chapter 092 - Give a Class Useful Methods](092-give-a-class-useful-methods.md) |
| --- | --- | --- |

## References

- [Classes and structs](https://en.cppreference.com/w/cpp/language/class)
