# Chapter 134 - Read Standard Library Declarations with Confidence

| Previous: [Chapter 133 - Combine Containers in a Small Program](133-combine-containers-in-a-small-program.md) | [All chapters](../README.md) | Next: [Chapter 135 - Split Programs into Headers and Source Files](135-split-programs-into-headers-and-source-files.md) |
| --- | --- | --- |

## Core idea

A library reference helps answer practical questions: which header declares a type, what template arguments it accepts, which member functions exist, what they return, and what complexity or invalidation rules apply. Read a declaration with a small example, then verify assumptions about edge cases.

## Example 1

```cpp
#include <iostream>
#include <string>
#include <vector>
int main() { std::vector<int> values; values.push_back(7); std::cout << values.size() << ' ' << values.capacity() << '\n'; }
```

Expected result: size is 1; capacity is at least 1

## Example 2

```cpp
#include <iostream>
#include <string>
#include <map>
int main() { std::map<int, int> values{{2, 20}}; auto result = values.insert({2, 99}); std::cout << result.second << ' ' << values.at(2) << '\n'; }
```

Expected result: 0 20

## Good habits

- Check the language standard for version-specific APIs. Distinguish a container's size from capacity, a function's return from its side effect, and average complexity from a guarantee for every input.
- Include the header that declares each standard library feature you use.
- Check ordering, membership, empty-state, and mutation behavior before relying on it.

## Solved review questions

1. **When reading a function declaration, what details should you check?** Its parameter types, return type, side effects, failure behavior, and any version or complexity notes.
2. **What should you check in an API declaration?** The parameter and return types, side effects, and relevant guarantees.
3. **Why test an edge case?** It can show where your assumptions about data or container behavior fail.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: size is 1; capacity is at least 1.
2. **Exercise: Name one useful check.** Check empty input, duplicate data, ordering, or the relevant operation's return value.

## Solved coding challenge: Use the return type of map::insert to determine whether a key was newly inserted.

**Task:** Use the return type of map::insert to determine whether a key was newly inserted. One complete solution is:

```cpp
#include <iostream>
#include <string>
#include <map>
int main() { std::map<int, std::string> labels; auto first = labels.insert({5, "five"}); auto duplicate = labels.insert({5, "cinco"}); std::cout << first.second << ' ' << duplicate.second << ' ' << labels.at(5) << '\n'; }
```

Expected result: 1 0 five

| Previous: [Chapter 133 - Combine Containers in a Small Program](133-combine-containers-in-a-small-program.md) | [All chapters](../README.md) | Next: [Chapter 135 - Split Programs into Headers and Source Files](135-split-programs-into-headers-and-source-files.md) |
| --- | --- | --- |

## References

- [C++ standard library reference](https://en.cppreference.com/w/cpp/standard_library)
