# Chapter 106 - Define a Contract with Abstract Classes

| Previous: [Chapter 105 - Dispatch Overrides at Runtime](105-dispatch-overrides-at-runtime.md) | [All chapters](../README.md) | Next: [Chapter 107 - Give a User Type Natural Operators](107-give-a-user-type-natural-operators.md) |
| --- | --- | --- |

## Core idea

A class with at least one pure virtual function, declared with `= 0`, is abstract and cannot be instantiated. Derived concrete classes must implement the required interface. Abstract classes can also hold shared data or implemented operations.

## Example 1

```cpp
#include <iostream>
class Report { public: virtual void render() const = 0; virtual ~Report() = default; };
class TextReport : public Report { public: void render() const override { std::cout << "plain report\n"; } };
int main() { TextReport r; r.render(); }
```

Expected result: plain report

## Example 2

```cpp
#include <iostream>
class Cost { public: virtual double total() const = 0; virtual ~Cost() = default; };
class FixedCost : public Cost { double amount; public: explicit FixedCost(double n) : amount(n) {} double total() const override { return amount; } };
int main() { FixedCost c{19.5}; std::cout << c.total() << '\n'; }
```

Expected result: 19.5

## Good habits

- Use abstract types to define a meaningful capability. Keep the contract small and give polymorphic base classes virtual destructors.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **Can an abstract class be instantiated directly?** No. It still has at least one unimplemented pure virtual function.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: plain report.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Define an abstract Notifier and a concrete ConsoleNotifier that implements it.

**Task:** Define an abstract Notifier and a concrete ConsoleNotifier that implements it. One complete solution is:

```cpp
#include <iostream>
class Notifier { public: virtual void notify() const = 0; virtual ~Notifier() = default; };
class ConsoleNotifier : public Notifier { public: void notify() const override { std::cout << "New message\n"; } };
int main() { ConsoleNotifier n; n.notify(); }
```

Expected result: New message

| Previous: [Chapter 105 - Dispatch Overrides at Runtime](105-dispatch-overrides-at-runtime.md) | [All chapters](../README.md) | Next: [Chapter 107 - Give a User Type Natural Operators](107-give-a-user-type-natural-operators.md) |
| --- | --- | --- |

## References

- [Abstract classes](https://en.cppreference.com/w/cpp/language/abstract_class)
