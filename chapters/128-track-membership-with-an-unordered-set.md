# Chapter 128 - Track Membership with an unordered_set

| Previous: [Chapter 127 - Look Up Values with an unordered_map](127-look-up-values-with-an-unordered-map.md) | [All chapters](../README.md) | Next: [Chapter 129 - Move Through a Container with Iterators](129-move-through-a-container-with-iterators.md) |
| --- | --- | --- |

## Core idea

`std::unordered_set<T>` stores unique values using hashing. It answers membership questions without maintaining sorted order, usually with average constant-time lookup. Insertion of a duplicate does not create another entry.

## Example 1

```cpp
#include <iostream>
#include <string>
#include <unordered_set>
int main() { std::unordered_set<std::string> allowed{"read", "write"}; std::cout << std::boolalpha << (allowed.find("write") != allowed.end()) << '\n'; }
```

Expected result: true

## Example 2

```cpp
#include <iostream>
#include <unordered_set>
int main() { std::unordered_set<int> seen; seen.insert(4); seen.insert(4); seen.insert(9); std::cout << seen.size() << '\n'; }
```

Expected result: 2

## Good habits

- Use an ordered set when sorted traversal is required. For unordered containers, key equality and hashing must agree.
- Include the header that declares each standard library feature you use.
- Check ordering, membership, empty-state, and mutation behavior before relying on it.

## Solved review questions

1. **What property does unordered_set share with set?** Both store unique values and support membership lookup; unordered_set does not keep sorted order.
2. **What should you check in an API declaration?** The parameter and return types, side effects, and relevant guarantees.
3. **Why test an edge case?** It can show where your assumptions about data or container behavior fail.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: true.
2. **Exercise: Name one useful check.** Check empty input, duplicate data, ordering, or the relevant operation's return value.

## Solved coding challenge: Remove duplicate badge numbers and report whether a selected badge was scanned.

**Task:** Remove duplicate badge numbers and report whether a selected badge was scanned. One complete solution is:

```cpp
#include <iostream>
#include <unordered_set>
int main() { std::unordered_set<int> scanned{12, 17, 12, 20}; int badge = 17; std::cout << scanned.size() << ' ' << std::boolalpha << (scanned.find(badge) != scanned.end()) << '\n'; }
```

Expected result: 3 true

| Previous: [Chapter 127 - Look Up Values with an unordered_map](127-look-up-values-with-an-unordered-map.md) | [All chapters](../README.md) | Next: [Chapter 129 - Move Through a Container with Iterators](129-move-through-a-container-with-iterators.md) |
| --- | --- | --- |

## References

- [std::unordered_set](https://en.cppreference.com/w/cpp/container/unordered_set)
