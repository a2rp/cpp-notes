# Chapter 132 - Choose Practical Standard Library Tools

| Previous: [Chapter 131 - Keep Names Organized with Namespaces](131-keep-names-organized-with-namespaces.md) | [All chapters](../README.md) | Next: [Chapter 133 - Combine Containers in a Small Program](133-combine-containers-in-a-small-program.md) |
| --- | --- | --- |

## Core idea

The Standard Library provides ready-made tools for common jobs: strings for text, vectors for growable sequences, maps for key-value lookup, algorithms for range operations, and streams for input and output. Good choices reduce custom code and rely on tested behavior.

## Example 1

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>
int main() { std::vector<std::string> names{"Zoe", "Ari", "Mina"}; std::sort(names.begin(), names.end()); for (const auto& name : names) std::cout << name << ' '; }
```

Expected result: Ari Mina Zoe

## Example 2

```cpp
#include <iostream>
#include <map>
#include <string>
int main() { std::map<std::string, int> inventory{{"mug", 4}}; inventory.insert_or_assign("mug", 6); std::cout << inventory.at("mug") << '\n'; }
```

Expected result: 6

## Good habits

- Start with the standard library before building a custom container. Learn the operation and guarantees needed, then choose a tool that matches them.
- Include the header that declares each standard library feature you use.
- Check ordering, membership, empty-state, and mutation behavior before relying on it.

## Solved review questions

1. **What question helps choose a container?** Which operations, ordering rules, and access patterns does the program need?
2. **What should you check in an API declaration?** The parameter and return types, side effects, and relevant guarantees.
3. **Why test an edge case?** It can show where your assumptions about data or container behavior fail.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: Ari Mina Zoe.
2. **Exercise: Name one useful check.** Check empty input, duplicate data, ordering, or the relevant operation's return value.

## Solved coding challenge: Use a standard container and algorithm to print only the unique sorted values from a list.

**Task:** Use a standard container and algorithm to print only the unique sorted values from a list. One complete solution is:

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
int main() { std::vector<int> values{4, 2, 4, 1, 2}; std::sort(values.begin(), values.end()); auto last = std::unique(values.begin(), values.end()); values.erase(last, values.end()); for (int n : values) std::cout << n << ' '; }
```

Expected result: 1 2 4

| Previous: [Chapter 131 - Keep Names Organized with Namespaces](131-keep-names-organized-with-namespaces.md) | [All chapters](../README.md) | Next: [Chapter 133 - Combine Containers in a Small Program](133-combine-containers-in-a-small-program.md) |
| --- | --- | --- |

## References

- [C++ standard library](https://en.cppreference.com/w/cpp/standard_library)
