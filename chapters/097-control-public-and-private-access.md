# Chapter 097 - Control Public and Private Access

| Previous: [Chapter 096 - Create a Small Lambda Function](089-create-a-small-lambda-function.md) | [All chapters](../README.md) | Next: [Chapter 098 - Protect State Behind a Safe Interface](098-protect-state-behind-a-safe-interface.md) |
| --- | --- | --- |

## Core idea

Access specifiers decide which code can use class members. Public members form the interface, private members are available only to the class and its friends, and protected members are available to the class and derived classes. A class defaults to private access.

## Example 1

```cpp
#include <iostream>
class Thermostat { private: int target = 20; public: int readTarget() const { return target; } };
int main() { Thermostat t; std::cout << t.readTarget() << '\n'; }
```

Expected result: 20

## Example 2

```cpp
#include <iostream>
class Account { int cents = 0; public: void deposit(int amount) { if (amount > 0) cents += amount; } int balance() const { return cents; } };
int main() { Account a; a.deposit(250); std::cout << a.balance() << '\n'; }
```

Expected result: 250

## Good habits

- Expose only what callers need. Keep implementation details private and provide validated operations rather than direct mutable fields.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **Can code outside a class directly read a private member?** No. It must use an accessible public member function or another explicitly authorized mechanism.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 20.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Keep a password length private and expose only a method that reports whether it meets a minimum.

**Task:** Keep a password length private and expose only a method that reports whether it meets a minimum. One complete solution is:

```cpp
#include <iostream>
class Password { int length; public: explicit Password(int n) : length(n) {} bool isLongEnough() const { return length >= 12; } };
int main() { Password p{14}; std::cout << std::boolalpha << p.isLongEnough() << '\n'; }
```

Expected result: true

| Previous: [Chapter 096 - Create a Small Lambda Function](089-create-a-small-lambda-function.md) | [All chapters](../README.md) | Next: [Chapter 098 - Protect State Behind a Safe Interface](098-protect-state-behind-a-safe-interface.md) |
| --- | --- | --- |

## References

- [Access specifiers](https://en.cppreference.com/w/cpp/language/access)
