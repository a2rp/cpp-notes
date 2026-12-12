# Chapter 096 - Refer to the Current Object

| Previous: [Chapter 095 - Release Resources When Objects End](095-release-resources-when-objects-end.md) | [All chapters](../README.md) | Next: [Chapter 097 - Control Public and Private Access](097-control-public-and-private-access.md) |
| --- | --- | --- |

## Core idea

Inside a non-static member function, `this` is a pointer to the object on which the method was called. It can disambiguate a member from a parameter with the same name or return the current object by reference. Static functions have no this pointer.

## Example 1

```cpp
#include <iostream>
class Volume { int level = 0; public: void setLevel(int level) { this->level = level; } int read() const { return level; } };
int main() { Volume v; v.setLevel(7); std::cout << v.read() << '\n'; }
```

Expected result: 7

## Example 2

```cpp
#include <iostream>
class Counter { int value = 0; public: Counter& addOne() { ++this->value; return *this; } int read() const { return value; } };
int main() { Counter c; c.addOne().addOne(); std::cout << c.read() << '\n'; }
```

Expected result: 2

## Good habits

- Use this when it clarifies intent, not on every member access. Do not return a reference to a temporary or a local object.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **What does this point to inside a member function?** It points to the object whose member function is currently running.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 7.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Use this-> to distinguish a constructor parameter from a member field.

**Task:** Use this-> to distinguish a constructor parameter from a member field. One complete solution is:

```cpp
#include <iostream>
class Badge { int number; public: explicit Badge(int number) { this->number = number; } int read() const { return number; } };
int main() { Badge b{24}; std::cout << b.read() << '\n'; }
```

Expected result: 24

| Previous: [Chapter 095 - Release Resources When Objects End](095-release-resources-when-objects-end.md) | [All chapters](../README.md) | Next: [Chapter 097 - Control Public and Private Access](097-control-public-and-private-access.md) |
| --- | --- | --- |

## References

- [this pointer](https://en.cppreference.com/w/cpp/language/this)
