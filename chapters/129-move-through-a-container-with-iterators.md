# Chapter 129 - Move Through a Container with Iterators

| Previous: [Chapter 128 - Track Membership with an unordered_set](128-track-membership-with-an-unordered-set.md) | [All chapters](../README.md) | Next: [Chapter 130 - Solve Common Tasks with Standard Algorithms](130-solve-common-tasks-with-standard-algorithms.md) |
| --- | --- | --- |

## Core idea

An iterator identifies a position in a container. `begin()` points to the first element and `end()` is the past-the-last position, which must not be dereferenced. Iterators let generic algorithms work with many containers. Some operations invalidate iterators, so follow each container's invalidation rules.

## Example 1

```cpp
#include <iostream>
#include <vector>
int main() { std::vector<int> values{5, 8, 11}; for (auto it = values.begin(); it != values.end(); ++it) std::cout << *it << ' '; }
```

Expected result: 5 8 11

## Example 2

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
int main() { std::vector<int> values{2, 4, 6}; auto it = std::find(values.begin(), values.end(), 4); if (it != values.end()) std::cout << *it << '\n'; }
```

Expected result: 4

## Good habits

- Use range-based for loops for simple traversal. Use iterators when an algorithm needs a range, a position, or safe erase behavior.
- Include the header that declares each standard library feature you use.
- Check ordering, membership, empty-state, and mutation behavior before relying on it.

## Solved review questions

1. **May an end iterator be dereferenced?** No. end is the past-the-last position and is used only as a boundary or comparison value.
2. **What should you check in an API declaration?** The parameter and return types, side effects, and relevant guarantees.
3. **Why test an edge case?** It can show where your assumptions about data or container behavior fail.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 5 8 11.
2. **Exercise: Name one useful check.** Check empty input, duplicate data, ordering, or the relevant operation's return value.

## Solved coding challenge: Use an iterator and std::find to locate a requested score and print a message if it is absent.

**Task:** Use an iterator and std::find to locate a requested score and print a message if it is absent. One complete solution is:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
int main() { std::vector<int> scores{61, 75, 88}; auto it = std::find(scores.begin(), scores.end(), 75); if (it == scores.end()) std::cout << "not found\n"; else std::cout << "found " << *it << '\n'; }
```

Expected result: found 75

| Previous: [Chapter 128 - Track Membership with an unordered_set](128-track-membership-with-an-unordered-set.md) | [All chapters](../README.md) | Next: [Chapter 130 - Solve Common Tasks with Standard Algorithms](130-solve-common-tasks-with-standard-algorithms.md) |
| --- | --- | --- |

## References

- [Iterators library](https://en.cppreference.com/w/cpp/iterator)
