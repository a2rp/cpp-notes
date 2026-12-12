# Chapter 084 - Share Records with Function Interfaces

| Previous: [Chapter 083 - Pass Array Data into a Function](083-pass-array-data-into-a-function.md) | [All chapters](../README.md) | Next: [Chapter 085 - Create a Lambda Function](089-create-a-small-lambda-function.md) |
| --- | --- | --- |

## Core idea

A function can accept or return a struct so related fields travel together. Pass a small record by value when copying is simple; use const reference for larger read-only records and non-const reference for intentional updates.

## Example 1

```cpp
#include <iostream>
#include <string>
struct Book { std::string title; int pages; };
void printBook(const Book& book) { std::cout << book.title << " has " << book.pages << " pages\n"; }
int main() { printBook({"River Maps", 240}); }
```

Expected result: River Maps has 240 pages

## Example 2

```cpp
#include <iostream>
struct Point { double x; double y; };
Point shifted(Point point, double dx, double dy) { return {point.x + dx, point.y + dy}; }
int main() { Point p = shifted({2, 3}, 1, -1); std::cout << p.x << ' ' << p.y << '\n'; }
```

Expected result: 3 2

## Good habits

- Name a struct for the concept it represents. A record parameter is often clearer than a long list of unrelated values.
- Trace values and control flow before running a program.
- Test an ordinary input and a boundary case that matters to this topic.

## Solved review questions

1. **When is const reference useful for a struct?** When the function only reads the record and copying its fields is unnecessary.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea, and its expected result is River Maps has 240 pages.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Return a discounted product record from a function.

**Task:** Return a discounted product record from a function. The complete solution is:

```cpp
#include <iostream>
#include <string>
struct Product { std::string name; double price; };
Product discounted(Product product, double percent) { product.price *= (100.0 - percent) / 100.0; return product; }
int main() { Product p = discounted({"Lamp", 50.0}, 20.0); std::cout << p.name << ' ' << p.price << '\n'; }
```

Expected result: Lamp 40

| Previous: [Chapter 083 - Pass Array Data into a Function](083-pass-array-data-into-a-function.md) | [All chapters](../README.md) | Next: [Chapter 085 - Create a Lambda Function](089-create-a-small-lambda-function.md) |
| --- | --- | --- |

## References

- [Classes and structs](https://en.cppreference.com/w/cpp/language/class)
