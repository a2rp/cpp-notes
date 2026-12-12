# Chapter 102 - Combine More Than One Base Interface

| Previous: [Chapter 101 - Build an Inheritance Chain](101-build-an-inheritance-chain.md) | [All chapters](../README.md) | Next: [Chapter 103 - Choose Inheritance Visibility](103-choose-inheritance-visibility.md) |
| --- | --- | --- |

## Core idea

Multiple inheritance lets a class have more than one direct base. It can combine independent interfaces, but duplicate member names and diamond-shaped hierarchies can create ambiguity. Virtual inheritance can share a common base in a diamond, but adds complexity.

## Example 1

```cpp
#include <iostream>
class Printable { public: void print() const { std::cout << "printable\n"; } };
class Saveable { public: void save() const { std::cout << "saved\n"; } };
class Report : public Printable, public Saveable {};
int main() { Report r; r.print(); r.save(); }
```

Expected result: printable; saved

## Example 2

```cpp
#include <iostream>
class Camera { public: void capture() const { std::cout << "photo\n"; } };
class Phone { public: void call() const { std::cout << "call\n"; } };
class CameraPhone : public Camera, public Phone {};
int main() { CameraPhone device; device.capture(); device.call(); }
```

Expected result: photo; call

## Good habits

- Use multiple inheritance deliberately, often for small capability interfaces. Prefer composition when inherited state or conflicting behavior would be confusing.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **What problem can a diamond hierarchy create?** The derived class may contain multiple copies of a shared base, making member lookup or state ambiguous.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: printable; saved.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Combine a Scan interface and a Print interface into a MultiFunctionMachine.

**Task:** Combine a Scan interface and a Print interface into a MultiFunctionMachine. One complete solution is:

```cpp
#include <iostream>
class Scanner { public: void scan() const { std::cout << "scan\n"; } };
class Printer { public: void print() const { std::cout << "print\n"; } };
class Machine : public Scanner, public Printer {};
int main() { Machine m; m.scan(); m.print(); }
```

Expected result: scan; print

| Previous: [Chapter 101 - Build an Inheritance Chain](101-build-an-inheritance-chain.md) | [All chapters](../README.md) | Next: [Chapter 103 - Choose Inheritance Visibility](103-choose-inheritance-visibility.md) |
| --- | --- | --- |

## References

- [Multiple inheritance](https://en.cppreference.com/w/cpp/language/derived_class)
