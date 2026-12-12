# Chapter 093 - Initialize Objects at Construction

| Previous: [Chapter 092 - Give a Class Useful Methods](092-give-a-class-useful-methods.md) | [All chapters](../README.md) | Next: [Chapter 094 - Offer Multiple Ways to Construct an Object](094-offer-multiple-ways-to-construct-an-object.md) |
| --- | --- | --- |

## Core idea

A constructor runs when an object is created and initializes its members. It has the class name and no return type. Member initializer lists initialize members directly and in declaration order, helping make object invariants clear.

## Example 1

```cpp
#include <iostream>
#include <string>
class Badge { public: std::string label; explicit Badge(std::string text) : label(text) {} };
int main() { Badge b{"Staff"}; std::cout << b.label << '\n'; }
```

Expected result: Staff

## Example 2

```cpp
#include <iostream>
class Rectangle { int width; int height; public: Rectangle(int w, int h) : width(w), height(h) {} int area() const { return width * height; } };
int main() { Rectangle r{6, 4}; std::cout << r.area() << '\n'; }
```

Expected result: 24

## Good habits

- Initialize every member. Prefer a member initializer list over assigning members in the constructor body, especially for const or reference members.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **Does a constructor have a return type?** No. Its name matches the class and it initializes a newly created object.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: Staff.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Construct a Temperature object with a Celsius value and return the value through a const method.

**Task:** Construct a Temperature object with a Celsius value and return the value through a const method. One complete solution is:

```cpp
#include <iostream>
class Temperature { double celsius; public: explicit Temperature(double value) : celsius(value) {} double read() const { return celsius; } };
int main() { Temperature t{21.5}; std::cout << t.read() << '\n'; }
```

Expected result: 21.5

| Previous: [Chapter 092 - Give a Class Useful Methods](092-give-a-class-useful-methods.md) | [All chapters](../README.md) | Next: [Chapter 094 - Offer Multiple Ways to Construct an Object](094-offer-multiple-ways-to-construct-an-object.md) |
| --- | --- | --- |

## References

- [Constructors](https://en.cppreference.com/w/cpp/language/constructor)
