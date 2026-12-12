# Chapter 130 - Solve Common Tasks with Standard Algorithms

| Previous: [Chapter 129 - Move Through a Container with Iterators](129-move-through-a-container-with-iterators.md) | [All chapters](../README.md) | Next: [Chapter 131 - Keep Names Organized with Namespaces](131-keep-names-organized-with-namespaces.md) |
| --- | --- | --- |

## Core idea

The `<algorithm>` library provides reusable operations such as `sort`, `find`, `count`, and `remove_if`. Algorithms usually take an iterator range `[first, last)`, where first is included and last is excluded. Some algorithms rearrange elements; `remove_if` compacts but does not itself shrink a container.

## Example 1

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
int main() { std::vector<int> values{5, 1, 4}; std::sort(values.begin(), values.end()); for (int n : values) std::cout << n << ' '; }
```

Expected result: 1 4 5

## Example 2

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
int main() { std::vector<int> values{2, 5, 8, 9}; int even = std::count_if(values.begin(), values.end(), [](int n) { return n % 2 == 0; }); std::cout << even << '\n'; }
```

Expected result: 2

## Good habits

- Prefer standard algorithms over hand-written loops when they clearly express the operation. Check whether an algorithm modifies its range and what its return value means.
- Include the header that declares each standard library feature you use.
- Check ordering, membership, empty-state, and mutation behavior before relying on it.

## Solved review questions

1. **What does the half-open range [first, last) mean?** It includes the element at first and excludes the position at last.
2. **What should you check in an API declaration?** The parameter and return types, side effects, and relevant guarantees.
3. **Why test an edge case?** It can show where your assumptions about data or container behavior fail.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 1 4 5.
2. **Exercise: Name one useful check.** Check empty input, duplicate data, ordering, or the relevant operation's return value.

## Solved coding challenge: Remove all negative numbers from a vector with erase-remove and print the remaining items.

**Task:** Remove all negative numbers from a vector with erase-remove and print the remaining items. One complete solution is:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
int main() { std::vector<int> values{-2, 5, -1, 8}; values.erase(std::remove_if(values.begin(), values.end(), [](int n) { return n < 0; }), values.end()); for (int n : values) std::cout << n << ' '; }
```

Expected result: 5 8

| Previous: [Chapter 129 - Move Through a Container with Iterators](129-move-through-a-container-with-iterators.md) | [All chapters](../README.md) | Next: [Chapter 131 - Keep Names Organized with Namespaces](131-keep-names-organized-with-namespaces.md) |
| --- | --- | --- |

## References

- [Algorithms library](https://en.cppreference.com/w/cpp/algorithm)
