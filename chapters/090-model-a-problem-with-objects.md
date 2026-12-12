# Chapter 090 - Model a Problem with Objects

| Previous: [Chapter 089 - Create a Small Lambda Function](089-create-a-small-lambda-function.md) | [All chapters](../README.md) | Next: [Chapter 091 - Define a Class and Create Objects](091-define-a-class-and-create-objects.md) |
| --- | --- | --- |

## Core idea

Object-oriented programming groups state and operations into objects. A class describes the structure and behavior; each object is a concrete instance. Use objects when a concept has related data and operations, while keeping simple calculations as free functions when that is clearer.

## Example 1

```cpp
#include <iostream>
#include <string>
struct Plant { std::string name; int daysSinceWatering; };
int main() { Plant fern{"Fern", 2}; std::cout << fern.name << " " << fern.daysSinceWatering << '\n'; }
```

Expected result: Fern 2

## Example 2

```cpp
#include <iostream>
struct Counter { int value = 0; void increment() { ++value; } };
int main() { Counter visits; visits.increment(); visits.increment(); std::cout << visits.value << '\n'; }
```

Expected result: 2

## Good habits

- Give each type one clear responsibility. Create objects from real domain concepts rather than making a class for every small value.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **What does a class describe and what is an object?** A class describes a type; an object is one instance of that type with its own state.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: Fern 2.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Model a book with a title and page count, then create and display one object.

**Task:** Model a book with a title and page count, then create and display one object. One complete solution is:

```cpp
#include <iostream>
#include <string>
struct Book { std::string title; int pages; };
int main() { Book book{"Small C++ Guide", 180}; std::cout << book.title << ": " << book.pages << " pages\n"; }
```

Expected result: Small C++ Guide: 180 pages

| Previous: [Chapter 089 - Create a Small Lambda Function](089-create-a-small-lambda-function.md) | [All chapters](../README.md) | Next: [Chapter 091 - Define a Class and Create Objects](091-define-a-class-and-create-objects.md) |
| --- | --- | --- |

## References

- [Classes and structs](https://en.cppreference.com/w/cpp/language/class)
