# Chapter 101 - Build an Inheritance Chain

| Previous: [Chapter 100 - Reuse and Extend a Base Class](100-reuse-and-extend-a-base-class.md) | [All chapters](../README.md) | Next: [Chapter 102 - Combine More Than One Base Interface](102-combine-more-than-one-base-interface.md) |
| --- | --- | --- |

## Core idea

Multilevel inheritance forms a chain where one derived class becomes the base of another. The final type receives accessible members through each public inheritance step. Long chains can make behavior difficult to locate, so keep the hierarchy shallow and meaningful.

## Example 1

```cpp
#include <iostream>
class Device { public: void powerOn() const { std::cout << "on\n"; } };
class Phone : public Device { public: void call() const { std::cout << "calling\n"; } };
class SmartPhone : public Phone { public: void browse() const { std::cout << "browsing\n"; } };
int main() { SmartPhone p; p.powerOn(); p.call(); p.browse(); }
```

Expected result: on; calling; browsing

## Example 2

```cpp
#include <iostream>
class LivingThing { public: int years = 0; };
class Tree : public LivingThing { public: int height = 1; };
class Oak : public Tree { public: bool evergreen = false; };
int main() { Oak oak; oak.years = 12; oak.height = 4; std::cout << oak.years << ' ' << oak.height << ' ' << oak.evergreen << '\n'; }
```

Expected result: 12 4 0

## Good habits

- Trace which class declares each member. Prefer a simpler hierarchy when a chain only exists to share a few functions.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **What is multilevel inheritance?** A chain in which a derived class is itself used as a base for another class.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: on; calling; browsing.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Model Appliance, Washer, and SmartWasher so the last type can use behavior from both ancestors.

**Task:** Model Appliance, Washer, and SmartWasher so the last type can use behavior from both ancestors. One complete solution is:

```cpp
#include <iostream>
class Appliance { public: void plugIn() const { std::cout << "powered\n"; } };
class Washer : public Appliance { public: void wash() const { std::cout << "washing\n"; } };
class SmartWasher : public Washer { public: void schedule() const { std::cout << "scheduled\n"; } };
int main() { SmartWasher w; w.plugIn(); w.wash(); w.schedule(); }
```

Expected result: powered; washing; scheduled

| Previous: [Chapter 100 - Reuse and Extend a Base Class](100-reuse-and-extend-a-base-class.md) | [All chapters](../README.md) | Next: [Chapter 102 - Combine More Than One Base Interface](102-combine-more-than-one-base-interface.md) |
| --- | --- | --- |

## References

- [Derived classes](https://en.cppreference.com/w/cpp/language/derived_class)
