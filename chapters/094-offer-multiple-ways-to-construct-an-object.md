# Chapter 094 - Offer Multiple Ways to Construct an Object

| Previous: [Chapter 093 - Initialize Objects at Construction](093-initialize-objects-at-construction.md) | [All chapters](../README.md) | Next: [Chapter 095 - Release Resources When Objects End](095-release-resources-when-objects-end.md) |
| --- | --- | --- |

## Core idea

Constructor overloading gives a class multiple initialization paths with different parameter lists. Each path should establish a valid object. A default constructor can provide a meaningful initial state; avoid overload sets that make brace initialization ambiguous.

## Example 1

```cpp
#include <iostream>
#include <string>
class Tag { std::string text; public: Tag() : text("untitled") {} explicit Tag(std::string value) : text(value) {} void print() const { std::cout << text << '\n'; } };
int main() { Tag a; Tag b{"featured"}; a.print(); b.print(); }
```

Expected result: untitled; featured

## Example 2

```cpp
#include <iostream>
class Point { int x, y; public: Point() : Point(0, 0) {} Point(int xValue, int yValue) : x(xValue), y(yValue) {} void print() const { std::cout << x << ',' << y << '\n'; } };
int main() { Point origin; Point p{3, 5}; origin.print(); p.print(); }
```

Expected result: 0,0; 3,5

## Good habits

- Delegate one constructor to another when initialization logic is shared, or use clear member initializers to avoid duplicated rules.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **How do constructors form an overload set?** They share the class name but differ in parameter lists, letting callers choose a valid initialization.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: untitled; featured.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Provide a default and parameterized constructor for a small named counter.

**Task:** Provide a default and parameterized constructor for a small named counter. One complete solution is:

```cpp
#include <iostream>
class Counter { int value; public: Counter() : value(0) {} explicit Counter(int start) : value(start) {} int read() const { return value; } };
int main() { Counter a; Counter b{12}; std::cout << a.read() << ' ' << b.read() << '\n'; }
```

Expected result: 0 12

| Previous: [Chapter 093 - Initialize Objects at Construction](093-initialize-objects-at-construction.md) | [All chapters](../README.md) | Next: [Chapter 095 - Release Resources When Objects End](095-release-resources-when-objects-end.md) |
| --- | --- | --- |

## References

- [Constructors](https://en.cppreference.com/w/cpp/language/constructor)
