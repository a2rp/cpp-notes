# Chapter 133 - Combine Containers in a Small Program

| Previous: [Chapter 132 - Choose Practical Standard Library Tools](132-choose-practical-standard-library-tools.md) | [All chapters](../README.md) | Next: [Chapter 134 - Read Standard Library Declarations with Confidence](134-read-standard-library-declarations-with-confidence.md) |
| --- | --- | --- |

## Core idea

A practical program often combines containers and algorithms: a vector stores input order, a set deduplicates values, a map counts categories, and algorithms sort or search ranges. Each choice should reflect the way the data is used.

## Example 1

```cpp
#include <iostream>
#include <map>
#include <string>
int main() { std::string words[] = {"red", "blue", "red"}; std::map<std::string, int> counts; for (const auto& word : words) ++counts[word]; for (const auto& item : counts) std::cout << item.first << ':' << item.second << ' '; }
```

Expected result: blue:1 red:2

## Example 2

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
int main() { std::vector<int> marks{66, 91, 74, 88}; std::sort(marks.begin(), marks.end()); std::cout << marks.front() << ' ' << marks.back() << '\n'; }
```

Expected result: 66 91

## Good habits

- Keep a small example focused on one goal. State which container preserves order, which enforces uniqueness, and which associates keys with values.
- Include the header that declares each standard library feature you use.
- Check ordering, membership, empty-state, and mutation behavior before relying on it.

## Solved review questions

1. **Why might a program use both a vector and a map?** A vector can preserve a sequence of values while a map associates keys with counts or other values.
2. **What should you check in an API declaration?** The parameter and return types, side effects, and relevant guarantees.
3. **Why test an edge case?** It can show where your assumptions about data or container behavior fail.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: blue:1 red:2.
2. **Exercise: Name one useful check.** Check empty input, duplicate data, ordering, or the relevant operation's return value.

## Solved coding challenge: Count each category in a short list, then print the sorted category totals.

**Task:** Count each category in a short list, then print the sorted category totals. One complete solution is:

```cpp
#include <iostream>
#include <map>
#include <string>
int main() { std::string items[] = {"book", "pen", "book", "bag"}; std::map<std::string, int> counts; for (const auto& item : items) ++counts[item]; for (const auto& entry : counts) std::cout << entry.first << ' ' << entry.second << '\n'; }
```

Expected result: bag 1; book 2; pen 1

| Previous: [Chapter 132 - Choose Practical Standard Library Tools](132-choose-practical-standard-library-tools.md) | [All chapters](../README.md) | Next: [Chapter 134 - Read Standard Library Declarations with Confidence](134-read-standard-library-declarations-with-confidence.md) |
| --- | --- | --- |

## References

- [Containers library](https://en.cppreference.com/w/cpp/container)
