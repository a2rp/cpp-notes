# Chapter 104 - Use One Interface for Different Behaviors

| Previous: [Chapter 103 - Choose Inheritance Visibility](103-choose-inheritance-visibility.md) | [All chapters](../README.md) | Next: [Chapter 105 - Dispatch Overrides at Runtime](105-dispatch-overrides-at-runtime.md) |
| --- | --- | --- |

## Core idea

Polymorphism lets code work through a shared interface while different object types provide their own behavior. Runtime polymorphism uses virtual functions and a base pointer or reference. Without virtual dispatch, a base call may select the base implementation instead.

## Example 1

```cpp
#include <iostream>
class Notification { public: virtual void send() const { std::cout << "generic\n"; } virtual ~Notification() = default; };
class Email : public Notification { public: void send() const override { std::cout << "email\n"; } };
int main() { Email e; Notification& n = e; n.send(); }
```

Expected result: email

## Example 2

```cpp
#include <iostream>
class Formatter { public: virtual int width() const { return 0; } virtual ~Formatter() = default; };
class Compact : public Formatter { public: int width() const override { return 24; } };
int main() { Compact c; Formatter* f = &c; std::cout << f->width() << '\n'; }
```

Expected result: 24

## Good habits

- Keep base interfaces small. Use `override` on derived methods so the compiler checks that the intended function really overrides a virtual base function.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **What enables runtime polymorphism in C++?** A virtual function called through a base-class pointer or reference.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: email.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Create a base Alert and a derived TextAlert that overrides a message function.

**Task:** Create a base Alert and a derived TextAlert that overrides a message function. One complete solution is:

```cpp
#include <iostream>
class Alert { public: virtual void announce() const { std::cout << "alert\n"; } virtual ~Alert() = default; };
class TextAlert : public Alert { public: void announce() const override { std::cout << "text alert\n"; } };
int main() { TextAlert a; Alert& ref = a; ref.announce(); }
```

Expected result: text alert

| Previous: [Chapter 103 - Choose Inheritance Visibility](103-choose-inheritance-visibility.md) | [All chapters](../README.md) | Next: [Chapter 105 - Dispatch Overrides at Runtime](105-dispatch-overrides-at-runtime.md) |
| --- | --- | --- |

## References

- [Virtual functions](https://en.cppreference.com/w/cpp/language/virtual)
