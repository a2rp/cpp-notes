# Chapter 105 - Dispatch Overrides at Runtime

| Previous: [Chapter 104 - Use One Interface for Different Behaviors](104-use-one-interface-for-different-behaviors.md) | [All chapters](../README.md) | Next: [Chapter 106 - Define a Contract with Abstract Classes](106-define-a-contract-with-abstract-classes.md) |
| --- | --- | --- |

## Core idea

A virtual member function allows a call through a base reference or pointer to dispatch to the derived override at runtime. Mark derived implementations `override`. If a class is used polymorphically, its base destructor should usually be virtual so deleting through a base pointer is safe.

## Example 1

```cpp
#include <iostream>
class Speaker { public: virtual void speak() const { std::cout << "sound\n"; } virtual ~Speaker() = default; };
class Bell : public Speaker { public: void speak() const override { std::cout << "ding\n"; } };
int main() { Bell b; Speaker* s = &b; s->speak(); }
```

Expected result: ding

## Example 2

```cpp
#include <iostream>
class Shape { public: virtual double area() const { return 0; } virtual ~Shape() = default; };
class Square : public Shape { double side; public: explicit Square(double n) : side(n) {} double area() const override { return side * side; } };
int main() { Square s{4}; Shape& shape = s; std::cout << shape.area() << '\n'; }
```

Expected result: 16

## Good habits

- Do not confuse overriding with overloading. A signature mismatch can create a new function instead, which `override` catches at compile time.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **Why make a polymorphic base destructor virtual?** So destruction through a base pointer correctly runs the derived destructor as well.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: ding.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Demonstrate one virtual method selected through a base pointer.

**Task:** Demonstrate one virtual method selected through a base pointer. One complete solution is:

```cpp
#include <iostream>
class Payment { public: virtual void pay() const { std::cout << "default\n"; } virtual ~Payment() = default; };
class CardPayment : public Payment { public: void pay() const override { std::cout << "card\n"; } };
int main() { CardPayment card; Payment* p = &card; p->pay(); }
```

Expected result: card

| Previous: [Chapter 104 - Use One Interface for Different Behaviors](104-use-one-interface-for-different-behaviors.md) | [All chapters](../README.md) | Next: [Chapter 106 - Define a Contract with Abstract Classes](106-define-a-contract-with-abstract-classes.md) |
| --- | --- | --- |

## References

- [Virtual functions](https://en.cppreference.com/w/cpp/language/virtual)
