# Chapter 107 - Give a User Type Natural Operators

| Previous: [Chapter 106 - Define a Contract with Abstract Classes](106-define-a-contract-with-abstract-classes.md) | [All chapters](../README.md) | Next: [Chapter 108 - Write Type-Independent Functions and Classes](108-write-type-independent-functions-and-classes.md) |
| --- | --- | --- |

## Core idea

Operator overloading defines how an operator works for a user-defined type. It can make value types readable, such as adding two points. It cannot change operator precedence, arity, or meaning for built-in types. Avoid overloads that surprise readers.

## Example 1

```cpp
#include <iostream>
struct Point { int x; int y; };
Point operator+(Point a, Point b) { return {a.x + b.x, a.y + b.y}; }
int main() { Point p = Point{2, 3} + Point{4, 1}; std::cout << p.x << ',' << p.y << '\n'; }
```

Expected result: 6,4

## Example 2

```cpp
#include <iostream>
struct Money { int cents; };
bool operator==(Money a, Money b) { return a.cents == b.cents; }
int main() { std::cout << std::boolalpha << (Money{500} == Money{500}) << '\n'; }
```

Expected result: true

## Good habits

- Overload only when the operator meaning is natural. Preserve expected symmetry and avoid hidden I/O or state changes in arithmetic operators.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **Can an overloaded operator change precedence?** No. The built-in precedence and number of operands remain fixed.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 6,4.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Overload plus for a two-dimensional vector value and add two vectors.

**Task:** Overload plus for a two-dimensional vector value and add two vectors. One complete solution is:

```cpp
#include <iostream>
struct Vector2 { double x; double y; };
Vector2 operator+(Vector2 a, Vector2 b) { return {a.x + b.x, a.y + b.y}; }
int main() { Vector2 v = Vector2{1.5, 2.0} + Vector2{2.5, 1.0}; std::cout << v.x << ' ' << v.y << '\n'; }
```

Expected result: 4 3

| Previous: [Chapter 106 - Define a Contract with Abstract Classes](106-define-a-contract-with-abstract-classes.md) | [All chapters](../README.md) | Next: [Chapter 108 - Write Type-Independent Functions and Classes](108-write-type-independent-functions-and-classes.md) |
| --- | --- | --- |

## References

- [Operator overloading](https://en.cppreference.com/w/cpp/language/operators)
