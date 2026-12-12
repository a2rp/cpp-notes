# Chapter 126 - Map Labels to Values

| Previous: [Chapter 125 - Keep Unique Values in a Sorted Set](125-keep-unique-values-in-a-sorted-set.md) | [All chapters](../README.md) | Next: [Chapter 127 - Look Up Values with an unordered_map](127-look-up-values-with-an-unordered-map.md) |
| --- | --- | --- |

## Core idea

`std::map<Key, Value>` stores unique keys in sorted order, with an associated value for each key. Use `insert_or_assign` to add or replace a value, `at` to access an existing key with checking, and `find` when absence is a normal possibility. `operator[]` inserts a default value when the key is missing.

## Example 1

```cpp
#include <iostream>
#include <map>
#include <string>
int main() { std::map<std::string, int> stock{{"tea", 8}, {"coffee", 5}}; stock["tea"] += 2; for (const auto& item : stock) std::cout << item.first << ':' << item.second << ' '; }
```

Expected result: coffee:5 tea:10

## Example 2

```cpp
#include <iostream>
#include <map>
#include <string>
int main() { std::map<std::string, double> prices{{"pen", 1.5}}; auto found = prices.find("pen"); if (found != prices.end()) std::cout << found->second << '\n'; }
```

Expected result: 1.5

## Good habits

- Use a map when lookup by key matters. Do not use `operator[]` for read-only lookup if accidental insertion would be a bug.
- Include the header that declares each standard library feature you use.
- Check ordering, membership, empty-state, and mutation behavior before relying on it.

## Solved review questions

1. **What is the insertion side effect of map::operator[]?** If the key does not exist, it inserts that key with a default-initialized mapped value.
2. **What should you check in an API declaration?** The parameter and return types, side effects, and relevant guarantees.
3. **Why test an edge case?** It can show where your assumptions about data or container behavior fail.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: coffee:5 tea:10.
2. **Exercise: Name one useful check.** Check empty input, duplicate data, ordering, or the relevant operation's return value.

## Solved coding challenge: Count how many times each letter occurs in a short word using a map.

**Task:** Count how many times each letter occurs in a short word using a map. One complete solution is:

```cpp
#include <iostream>
#include <map>
#include <string>
int main() { std::string word = "banana"; std::map<char, int> counts; for (char letter : word) ++counts[letter]; for (const auto& entry : counts) std::cout << entry.first << ':' << entry.second << ' '; }
```

Expected result: a:3 b:1 n:2

| Previous: [Chapter 125 - Keep Unique Values in a Sorted Set](125-keep-unique-values-in-a-sorted-set.md) | [All chapters](../README.md) | Next: [Chapter 127 - Look Up Values with an unordered_map](127-look-up-values-with-an-unordered-map.md) |
| --- | --- | --- |

## References

- [std::map](https://en.cppreference.com/w/cpp/container/map)
