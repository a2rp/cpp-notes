# Chapter 127 - Look Up Values with an unordered_map

| Previous: [Chapter 126 - Map Labels to Values](126-map-labels-to-values.md) | [All chapters](../README.md) | Next: [Chapter 128 - Track Membership with an unordered_set](128-track-membership-with-an-unordered-set.md) |
| --- | --- | --- |

## Core idea

`std::unordered_map<Key, Value>` stores unique keys using hashing. It offers average constant-time lookup, insertion, and removal, but iteration order is unspecified and worst-case operations can be linear. Key types need compatible hashing and equality.

## Example 1

```cpp
#include <iostream>
#include <string>
#include <unordered_map>
int main() { std::unordered_map<std::string, int> visits; visits["home"]++; visits["docs"] += 2; std::cout << visits.at("docs") << '\n'; }
```

Expected result: 2

## Example 2

```cpp
#include <iostream>
#include <unordered_map>
int main() { std::unordered_map<int, std::string> codes{{404, "missing"}}; auto it = codes.find(404); if (it != codes.end()) std::cout << it->second << '\n'; }
```

Expected result: missing

## Good habits

- Do not write tests that depend on unordered iteration order. Use `find` for lookup without insertion and `operator[]` when insertion is intended.
- Include the header that declares each standard library feature you use.
- Check ordering, membership, empty-state, and mutation behavior before relying on it.

## Solved review questions

1. **Does unordered_map guarantee sorted iteration order?** No. Its iteration order is unspecified and may change as the table changes.
2. **What should you check in an API declaration?** The parameter and return types, side effects, and relevant guarantees.
3. **Why test an edge case?** It can show where your assumptions about data or container behavior fail.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 2.
2. **Exercise: Name one useful check.** Check empty input, duplicate data, ordering, or the relevant operation's return value.

## Solved coding challenge: Count repeated product IDs in an unordered map and print the count for one known ID.

**Task:** Count repeated product IDs in an unordered map and print the count for one known ID. One complete solution is:

```cpp
#include <iostream>
#include <unordered_map>
int main() { int ids[] = {7, 4, 7, 9, 7}; std::unordered_map<int, int> counts; for (int id : ids) ++counts[id]; std::cout << counts.at(7) << '\n'; }
```

Expected result: 3

| Previous: [Chapter 126 - Map Labels to Values](126-map-labels-to-values.md) | [All chapters](../README.md) | Next: [Chapter 128 - Track Membership with an unordered_set](128-track-membership-with-an-unordered-set.md) |
| --- | --- | --- |

## References

- [std::unordered_map](https://en.cppreference.com/w/cpp/container/unordered_map)
