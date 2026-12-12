# Chapter 075 - Allocate an Object with new Carefully

| Previous: [Chapter 074 - Understand the Lifetime of Dynamic Objects](074-understand-the-lifetime-of-dynamic-objects.md) | [All chapters](../README.md) | Next: [Chapter 076 - Manage Ownership with Smart Pointers](076-manage-ownership-with-smart-pointers.md) |
| --- | --- | --- |

## Core idea

The new expression requests storage and constructs an object whose lifetime continues until it is explicitly destroyed. A scalar object created with new must be released with delete. An array created with new[] must be released with delete[]. Pairing the wrong forms or forgetting cleanup causes bugs. In modern C++, prefer an owning smart pointer so cleanup happens automatically.

## Example 1: Allocate and release one object

```cpp
#include <iostream>
int main() {
    int* score = new int(90);
    std::cout << *score << std::endl;
    delete score;
    score = nullptr;
}
```

Expected result: 90. delete ends the object lifetime, and assigning nullptr prevents this pointer from appearing to hold a live object.

## Example 2: Allocate an array

```cpp
#include <iostream>
int main() {
    int* scores = new int[3]{80, 90, 100};
    int total = scores[0] + scores[1] + scores[2];
    std::cout << total << std::endl;
    delete[] scores;
    scores = nullptr;
}
```

Expected result: 270. Arrays allocated with new[] require delete[].

## Prefer automatic ownership

Raw new is useful to understand, but manually tracking ownership is error-prone. For a single object, std::make_unique<int>(90) gives a unique_ptr that releases its object automatically. For a dynamic collection, prefer std::vector<int> when its size can vary.

## Solved review questions

1. **Which release expression pairs with new int?** delete.
2. **Which release expression pairs with new int[3]?** delete[].
3. **Why prefer smart pointers or containers?** They tie cleanup to object lifetime and reduce leaks and mismatched deallocation.

## Solved exercises

1. **Exercise: What does Example 1 print?** 90.
2. **Exercise: What is the total in Example 2?** 80 + 90 + 100 = 270.

## Solved coding challenge: Store a small score list

Allocate three scores, calculate their average, print it, and release the array correctly.

```cpp
#include <iostream>
int main() {
    int* scores = new int[3]{70, 80, 90};
    double average = (scores[0] + scores[1] + scores[2]) / 3.0;
    std::cout << average << std::endl;
    delete[] scores;
}
```

The result is 80. The matching delete[] releases the complete array.

| Previous: [Chapter 074 - Understand the Lifetime of Dynamic Objects](074-understand-the-lifetime-of-dynamic-objects.md) | [All chapters](../README.md) | Next: [Chapter 076 - Manage Ownership with Smart Pointers](076-manage-ownership-with-smart-pointers.md) |
| --- | --- | --- |

## References

- [new-expression](https://en.cppreference.com/w/cpp/language/new)
