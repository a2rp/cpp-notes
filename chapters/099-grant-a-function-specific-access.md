# Chapter 099 - Grant a Function Specific Access

| Previous: [Chapter 098 - Protect State Behind a Safe Interface](098-protect-state-behind-a-safe-interface.md) | [All chapters](../README.md) | Next: [Chapter 100 - Reuse and Extend a Base Class](100-reuse-and-extend-a-base-class.md) |
| --- | --- | --- |

## Core idea

A friend function is not a member, but a class can grant it access to private and protected members. Friendship is explicit, not inherited, and is not automatically reciprocal. Use it sparingly because it couples the friend to the class representation.

## Example 1

```cpp
#include <iostream>
class Point { int x; int y; public: Point(int a, int b) : x(a), y(b) {} friend void print(const Point&); };
void print(const Point& p) { std::cout << p.x << ',' << p.y << '\n'; }
int main() { print(Point{3, 6}); }
```

Expected result: 3,6

## Example 2

```cpp
#include <iostream>
class Box { int width; public: explicit Box(int w) : width(w) {} friend int doubleWidth(const Box& b) { return b.width * 2; } };
int main() { std::cout << doubleWidth(Box{5}) << '\n'; }
```

Expected result: 10

## Good habits

- For symmetric operations such as stream output, a friend may be practical. Prefer public methods when they provide a clean interface.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **Does friendship make a function a class member?** No. A friend remains a separate function with specifically granted access.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 3,6.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Create a friend display function that prints a private two-dimensional point.

**Task:** Create a friend display function that prints a private two-dimensional point. One complete solution is:

```cpp
#include <iostream>
class Point { int x, y; public: Point(int a, int b) : x(a), y(b) {} friend void display(const Point& p); };
void display(const Point& p) { std::cout << '(' << p.x << ", " << p.y << ")\n"; }
int main() { display(Point{2, 7}); }
```

Expected result: (2, 7)

| Previous: [Chapter 098 - Protect State Behind a Safe Interface](098-protect-state-behind-a-safe-interface.md) | [All chapters](../README.md) | Next: [Chapter 100 - Reuse and Extend a Base Class](100-reuse-and-extend-a-base-class.md) |
| --- | --- | --- |

## References

- [Friend declaration](https://en.cppreference.com/w/cpp/language/friend)
