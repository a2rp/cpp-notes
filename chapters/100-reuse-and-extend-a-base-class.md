# Chapter 100 - Reuse and Extend a Base Class

| Previous: [Chapter 099 - Grant a Function Specific Access](099-grant-a-function-specific-access.md) | [All chapters](../README.md) | Next: [Chapter 101 - Build an Inheritance Chain](101-build-an-inheritance-chain.md) |
| --- | --- | --- |

## Core idea

Inheritance defines a derived class from a base class. Public inheritance usually models an "is-a" relationship: derived objects can be used where the base interface is expected. Derived classes inherit accessible behavior and can add their own members.

## Example 1

```cpp
#include <iostream>
class Animal { public: void breathe() const { std::cout << "breathing\n"; } };
class Bird : public Animal { public: void fly() const { std::cout << "flying\n"; } };
int main() { Bird b; b.breathe(); b.fly(); }
```

Expected result: breathing; flying

## Example 2

```cpp
#include <iostream>
class Shape { public: int sides = 0; };
class Triangle : public Shape { public: Triangle() { sides = 3; } };
int main() { Triangle t; std::cout << t.sides << '\n'; }
```

Expected result: 3

## Good habits

- Make base classes represent stable shared behavior. Use composition when one type merely contains or uses another instead of being a kind of it.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **What relationship should public inheritance usually express?** A derived object is a specialized kind of its base object and supports the base interface.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: breathing; flying.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Create a Vehicle base class and a Bicycle derived class that adds a gear count.

**Task:** Create a Vehicle base class and a Bicycle derived class that adds a gear count. One complete solution is:

```cpp
#include <iostream>
class Vehicle { public: void move() const { std::cout << "moving\n"; } };
class Bicycle : public Vehicle { public: int gears = 7; };
int main() { Bicycle bike; bike.move(); std::cout << bike.gears << '\n'; }
```

Expected result: moving; 7

| Previous: [Chapter 099 - Grant a Function Specific Access](099-grant-a-function-specific-access.md) | [All chapters](../README.md) | Next: [Chapter 101 - Build an Inheritance Chain](101-build-an-inheritance-chain.md) |
| --- | --- | --- |

## References

- [Derived classes](https://en.cppreference.com/w/cpp/language/derived_class)
