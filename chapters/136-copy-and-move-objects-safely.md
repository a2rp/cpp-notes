# Chapter 136 - Copy and Move Objects Safely

| Previous: [Chapter 135 - Split Programs into Headers and Source Files](135-split-programs-into-headers-and-source-files.md) | [All chapters](../README.md) | Next: [Chapter 137 - Choose Useful Standard Library Types](137-choose-useful-standard-library-types.md) |
| --- | --- | --- |

## Core idea

C++ objects can be initialized from and assigned to other objects. A copy creates an independent value according to the type's copy operations. A move lets a type transfer or efficiently reuse resources from an object that is no longer needed. The special member functions are the copy constructor, copy assignment operator, move constructor, move assignment operator, and destructor.

`std::move` does not move anything by itself. It converts an expression into an rvalue so a matching move operation can be selected. After moving from an object, the object remains valid, but its value is generally unspecified. Use it again only in ways supported by its type, such as assigning a new value or destroying it.

## Example 1: Copy a value

`std::string` manages its own memory. A normal copy gives the new string its own value:

```cpp
#include <iostream>
#include <string>

int main() {
    std::string original = "orchid";
    std::string duplicate = original;
    duplicate += " house";

    std::cout << original << '\n';
    std::cout << duplicate << '\n';
}
```

Expected result: `orchid`, then `orchid house`.

## Example 2: Move a resource-owning value

A vector can transfer its internal allocation to a new vector. The original remains valid, but do not depend on its old contents after the move:

```cpp
#include <iostream>
#include <utility>
#include <vector>

int main() {
    std::vector<int> source{4, 8, 12};
    std::vector<int> destination = std::move(source);

    std::cout << destination.size() << ' ' << destination.at(1) << '\n';
}
```

Expected result: `3 8`.

## Prefer the Rule of Zero

If a class stores standard resource-managing members such as `std::string`, `std::vector`, and smart pointers, let those members manage copying, moving, and cleanup. The class often needs no custom copy, move, or destructor code. This is the Rule of Zero.

```cpp
#include <memory>
#include <string>

struct Profile {
    std::string name;
    std::unique_ptr<int> badgeNumber;
};
```

This `Profile` can be moved because `unique_ptr` is movable. It cannot be copied because `unique_ptr` deliberately does not allow two owners of the same object. If you declare one copy, move, or destructor operation yourself, consider the whole set and explicitly default or delete the other operations as appropriate.

## Rule of Three and Rule of Five

Older code that directly owns a resource such as a raw allocated buffer may need a destructor, copy constructor, and copy assignment operator. This is often called the Rule of Three. Modern code may also need a move constructor and move assignment operator, forming the Rule of Five. Writing these correctly requires handling self-assignment, allocation failure, and ownership transfer, so prefer a standard library owner instead.

Do not copy a raw owning pointer by copying only its address. That can cause two objects to release the same memory. Replace the pointer with a container or smart pointer whenever possible.

## Good habits

- Prefer the Rule of Zero: compose classes from members that already manage their own resources.
- Use `std::move` only when you no longer need the source value in its old state.
- Do not promise a specific moved-from value unless the type explicitly documents one.
- Distinguish move construction from move assignment. One creates a new object; the other replaces the state of an existing object.
- Avoid writing copy and move operations for raw ownership until you understand the Rule of Five and its exception-safety requirements.

## Solved review questions

1. **Does `std::move(x)` itself transfer a resource?** No. It casts `x` to an rvalue category so a move operation can be selected.
2. **What does Rule of Zero recommend?** Use members that manage their resources so the class does not need custom special member functions.
3. **Can a program rely on the old contents of a moved-from vector?** No. The vector is valid, but its contents are unspecified.

## Solved exercises

1. **Exercise: After `std::string copy = original;`, which string can be changed independently?** Both strings have independent values, so changing `copy` does not change `original`.
2. **Exercise: Why is copying a raw owning pointer dangerous?** Both pointers would appear to own the same resource, which can lead to double deletion or a dangling pointer.
3. **Exercise: Which is preferable for a class containing a `std::vector<int>`?** Usually the compiler-generated copy and move operations. The vector already implements safe ownership semantics.

## Solved coding challenge: Move a task list into an archive

**Task:** Start with a vector of pending task IDs, move it into an archive vector, and display the archived IDs. Do not depend on the moved-from vector's size or contents.

```cpp
#include <iostream>
#include <utility>
#include <vector>

int main() {
    std::vector<int> pending{21, 22, 23};
    std::vector<int> archive = std::move(pending);

    for (int id : archive) {
        std::cout << id << ' ';
    }
    std::cout << '\n';
}
```

Expected result: `21 22 23`.

| Previous: [Chapter 135 - Split Programs into Headers and Source Files](135-split-programs-into-headers-and-source-files.md) | [All chapters](../README.md) | Next: [Chapter 137 - Choose Useful Standard Library Types](137-choose-useful-standard-library-types.md) |
| --- | --- | --- |

## References

- [Copy constructors](https://en.cppreference.com/w/cpp/language/copy_constructor)
