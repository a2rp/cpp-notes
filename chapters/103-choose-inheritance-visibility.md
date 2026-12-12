# Chapter 103 - Choose Inheritance Visibility

| Previous: [Chapter 102 - Combine More Than One Base Interface](102-combine-more-than-one-base-interface.md) | [All chapters](../README.md) | Next: [Chapter 104 - Use One Interface for Different Behaviors](104-use-one-interface-for-different-behaviors.md) |
| --- | --- | --- |

## Core idea

The inheritance access mode changes how base public and protected members are exposed through a derived type. Public inheritance preserves public base access and is the usual is-a relationship. Protected or private inheritance restricts that interface and is often an implementation technique.

## Example 1

```cpp
#include <iostream>
class Base { public: void act() const { std::cout << "base action\n"; } };
class PublicChild : public Base {};
int main() { PublicChild c; c.act(); }
```

Expected result: base action

## Example 2

```cpp
#include <iostream>
class Base { public: void act() const { std::cout << "internal action\n"; } };
class PrivateChild : private Base { public: void run() const { act(); } };
int main() { PrivateChild c; c.run(); }
```

Expected result: internal action

## Good habits

- Remember that private base members remain inaccessible to derived code regardless of inheritance mode. Choose the mode based on the intended public substitutability.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **Which inheritance mode keeps a base public method public on the derived object?** Public inheritance.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: base action.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Write a derived type that publicly inherits a base and can be passed to a function expecting a base reference.

**Task:** Write a derived type that publicly inherits a base and can be passed to a function expecting a base reference. One complete solution is:

```cpp
#include <iostream>
class Message { public: void show() const { std::cout << "hello\n"; } };
class Alert : public Message {};
void display(const Message& m) { m.show(); }
int main() { Alert a; display(a); }
```

Expected result: hello

| Previous: [Chapter 102 - Combine More Than One Base Interface](102-combine-more-than-one-base-interface.md) | [All chapters](../README.md) | Next: [Chapter 104 - Use One Interface for Different Behaviors](104-use-one-interface-for-different-behaviors.md) |
| --- | --- | --- |

## References

- [Base class access](https://en.cppreference.com/w/cpp/language/derived_class)
