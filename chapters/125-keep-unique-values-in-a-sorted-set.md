# Chapter 125 - Keep Unique Values in a Sorted Set

| Previous: [Chapter 124 - Use a deque at Both Ends](124-use-a-deque-at-both-ends.md) | [All chapters](../README.md) | Next: [Chapter 126 - Map Labels to Values](126-map-labels-to-values.md) |
| --- | --- | --- |

## Core idea

`std::set<T>` stores unique keys in sorted order. Inserting a duplicate does not add another element. Search, insertion, and removal are logarithmic for the standard ordered set. Use `find` or the insert result to check membership.

## Example 1

```cpp
#include <iostream>
#include <string>
#include <set>
int main() { std::set<int> ids{8, 3, 8, 5}; for (int id : ids) std::cout << id << ' '; std::cout << "size=" << ids.size() << '\n'; }
```

Expected result: 3 5 8 size=3

## Example 2

```cpp
#include <iostream>
#include <string>
#include <set>
int main() { std::set<std::string> tags{"cpp", "stl"}; bool exists = tags.find("cpp") != tags.end(); std::cout << std::boolalpha << exists << '\n'; }
```

Expected result: true

## Good habits

- A set keeps its sort order according to its comparator. Elements act as keys, so modifying a stored key directly is not allowed.
- Include the header that declares each container you use.
- Check empty-state and duplicate behavior when the container's rules make them relevant.

## Solved review questions

1. **What happens when the same key is inserted twice into a set?** The set still contains only one copy of that key.
2. **What should you predict before running an example?** The order, membership, or value each operation will expose.
3. **Why check the container's contract?** It tells you which operations are available and what guarantees they provide.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea; expected result: 3 5 8 size=3.
2. **Exercise: Name one useful edge case.** Check an empty container, a repeated key, or the boundary behavior that applies here.

## Solved coding challenge: Read three duplicate-prone room numbers into a set and print the unique numbers in ascending order.

**Task:** Read three duplicate-prone room numbers into a set and print the unique numbers in ascending order. One complete solution is:

```cpp
#include <iostream>
#include <string>
#include <set>
int main() { std::set<int> rooms{204, 101, 204, 305, 101}; for (int room : rooms) std::cout << room << ' '; }
```

Expected result: 101 204 305

| Previous: [Chapter 124 - Use a deque at Both Ends](124-use-a-deque-at-both-ends.md) | [All chapters](../README.md) | Next: [Chapter 126 - Map Labels to Values](126-map-labels-to-values.md) |
| --- | --- | --- |

## References

- [std::set](https://en.cppreference.com/w/cpp/container/set)
