# Chapter 098 - Protect State Behind a Safe Interface

| Previous: [Chapter 097 - Control Public and Private Access](097-control-public-and-private-access.md) | [All chapters](../README.md) | Next: [Chapter 099 - Grant a Function Specific Access](099-grant-a-function-specific-access.md) |
| --- | --- | --- |

## Core idea

Encapsulation bundles state with operations and protects the object's invariants. Private fields prevent callers from assigning invalid values directly; public methods validate changes and expose safe observations.

## Example 1

```cpp
#include <iostream>
class Thermostat { int celsius = 20; public: bool set(int value) { if (value < 5 || value > 35) return false; celsius = value; return true; } int read() const { return celsius; } };
int main() { Thermostat t; t.set(22); std::cout << t.read() << '\n'; }
```

Expected result: 22

## Example 2

```cpp
#include <iostream>
class Wallet { int cents = 0; public: void add(int amount) { if (amount > 0) cents += amount; } int balance() const { return cents; } };
int main() { Wallet w; w.add(-50); w.add(300); std::cout << w.balance() << '\n'; }
```

Expected result: 300

## Good habits

- A setter is not automatically good encapsulation. Validate meaningful constraints and prefer operations named after the domain action.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **What does an invariant protect?** A condition that must remain true for the object to be valid, such as a non-negative balance.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 22.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Build a class that stores a percentage only from 0 to 100 and rejects invalid updates.

**Task:** Build a class that stores a percentage only from 0 to 100 and rejects invalid updates. One complete solution is:

```cpp
#include <iostream>
class Progress { int percent = 0; public: bool set(int value) { if (value < 0 || value > 100) return false; percent = value; return true; } int read() const { return percent; } };
int main() { Progress p; p.set(75); bool accepted = p.set(120); std::cout << p.read() << ' ' << std::boolalpha << accepted << '\n'; }
```

Expected result: 75 false

| Previous: [Chapter 097 - Control Public and Private Access](097-control-public-and-private-access.md) | [All chapters](../README.md) | Next: [Chapter 099 - Grant a Function Specific Access](099-grant-a-function-specific-access.md) |
| --- | --- | --- |

## References

- [Access specifiers](https://en.cppreference.com/w/cpp/language/access)
