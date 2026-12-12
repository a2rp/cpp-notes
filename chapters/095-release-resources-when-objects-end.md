# Chapter 095 - Release Resources When Objects End

| Previous: [Chapter 094 - Offer Multiple Ways to Construct an Object](094-offer-multiple-ways-to-construct-an-object.md) | [All chapters](../README.md) | Next: [Chapter 096 - Refer to the Current Object](096-refer-to-the-current-object.md) |
| --- | --- | --- |

## Core idea

A destructor runs when an object's lifetime ends. Its name is `~ClassName` and it has no parameters or return type. Local objects are destroyed automatically in reverse construction order. Prefer RAII types such as strings, vectors, and smart pointers over manual resource cleanup.

## Example 1

```cpp
#include <iostream>
class Session { public: Session() { std::cout << "open\n"; } ~Session() { std::cout << "close\n"; } };
int main() { Session s; std::cout << "work\n"; }
```

Expected result: open; work; close

## Example 2

```cpp
#include <iostream>
#include <memory>
int main() { auto data = std::make_unique<int>(42); std::cout << *data << '\n'; }
```

Expected result: 42, memory is released automatically

## Good habits

- Do not call a destructor directly for an ordinary object. Resource-owning classes need correct copy and move behavior, or should use standard RAII members.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **When is a local object's destructor called?** When its lifetime ends, typically as execution leaves its block.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: open; work; close.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Demonstrate that a local tracker announces its construction and destruction.

**Task:** Demonstrate that a local tracker announces its construction and destruction. One complete solution is:

```cpp
#include <iostream>
class Tracker { public: Tracker() { std::cout << "created\n"; } ~Tracker() { std::cout << "destroyed\n"; } };
int main() { Tracker item; std::cout << "using item\n"; }
```

Expected result: created; using item; destroyed

| Previous: [Chapter 094 - Offer Multiple Ways to Construct an Object](094-offer-multiple-ways-to-construct-an-object.md) | [All chapters](../README.md) | Next: [Chapter 096 - Refer to the Current Object](096-refer-to-the-current-object.md) |
| --- | --- | --- |

## References

- [Destructors](https://en.cppreference.com/w/cpp/language/destructor)
