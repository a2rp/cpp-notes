# Chapter 092 - Give a Class Useful Methods

| Previous: [Chapter 091 - Define a Class and Create Objects](091-define-a-class-and-create-objects.md) | [All chapters](../README.md) | Next: [Chapter 093 - Initialize Objects at Construction](093-initialize-objects-at-construction.md) |
| --- | --- | --- |

## Core idea

A member function, or method, is declared in a class and can operate on that object's members. A const method promises not to modify ordinary object state. Methods can be defined inside the class or declared there and defined outside with `ClassName::method`.

## Example 1

```cpp
#include <iostream>
class Meter { public: int centimeters = 0; int asMeters() const { return centimeters / 100; } };
int main() { Meter m{250}; std::cout << m.asMeters() << '\n'; }
```

Expected result: 2

## Example 2

```cpp
#include <iostream>
class Lamp { public: bool on = false; void toggle() { on = !on; } };
int main() { Lamp desk; desk.toggle(); std::cout << std::boolalpha << desk.on << '\n'; }
```

Expected result: true

## Good habits

- Use const on read-only methods. Keep method names action-oriented and avoid exposing internal details unnecessarily.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **What does a const member function promise?** It will not modify the object's ordinary members through this.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 2.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Add a method that converts a rectangle object's width and height into area.

**Task:** Add a method that converts a rectangle object's width and height into area. One complete solution is:

```cpp
#include <iostream>
class Rectangle { public: int width; int height; int area() const { return width * height; } };
int main() { Rectangle card{8, 5}; std::cout << card.area() << '\n'; }
```

Expected result: 40

| Previous: [Chapter 091 - Define a Class and Create Objects](091-define-a-class-and-create-objects.md) | [All chapters](../README.md) | Next: [Chapter 093 - Initialize Objects at Construction](093-initialize-objects-at-construction.md) |
| --- | --- | --- |

## References

- [Member functions](https://en.cppreference.com/w/cpp/language/member_functions)
