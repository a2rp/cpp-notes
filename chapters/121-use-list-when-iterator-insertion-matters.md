# Chapter 121 - Use list When Iterator Insertion Matters

| Previous: [Chapter 120 - Store a Growable Sequence with vector](120-store-a-growable-sequence-with-vector.md) | [All chapters](../README.md) | Next: [Chapter 122 - Manage Recent Actions with a Stack](122-manage-recent-actions-with-a-stack.md) |
| --- | --- | --- |

## Core idea

`std::list<T>` is a doubly linked sequence. It supports efficient insertion and removal at known iterators and at either end, but does not provide constant-time random indexing. Finding a position still requires traversal, and each node has extra memory overhead.

## Example 1

```cpp
#include <iostream>
#include <list>
int main() { std::list<std::string> stops{"Park", "Museum"}; auto position = stops.begin(); ++position; stops.insert(position, "Cafe"); for (const auto& stop : stops) std::cout << stop << ' '; }
```

Expected result: Park Cafe Museum

## Example 2

```cpp
#include <iostream>
#include <list>
int main() { std::list<int> values{2, 4}; values.push_front(1); values.push_back(5); values.pop_front(); for (int n : values) std::cout << n << ' '; }
```

Expected result: 2 4 5

## Good habits

- Use a list when operations at iterators or ends fit the task. If you need frequent indexing or compact sequential traversal, vector is often a better fit.
- Include the header that declares each container you use.
- Check empty-state and duplicate behavior when the container's rules make them relevant.

## Solved review questions

1. **Can a std::list be accessed with values[2]?** No. A list has no random-access subscript operator; advance an iterator or choose a vector for indexed access.
2. **What should you predict before running an example?** The order, membership, or value each operation will expose.
3. **Why check the container's contract?** It tells you which operations are available and what guarantees they provide.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea; expected result: Park Cafe Museum.
2. **Exercise: Name one useful edge case.** Check an empty container, a repeated key, or the boundary behavior that applies here.

## Solved coding challenge: Insert a priority stop before the final stop in a list and print the route.

**Task:** Insert a priority stop before the final stop in a list and print the route. One complete solution is:

```cpp
#include <iostream>
#include <list>
#include <string>
int main() { std::list<std::string> route{"Home", "Office"}; auto last = route.end(); --last; route.insert(last, "Library"); for (const auto& place : route) std::cout << place << ' '; }
```

Expected result: Home Library Office

| Previous: [Chapter 120 - Store a Growable Sequence with vector](120-store-a-growable-sequence-with-vector.md) | [All chapters](../README.md) | Next: [Chapter 122 - Manage Recent Actions with a Stack](122-manage-recent-actions-with-a-stack.md) |
| --- | --- | --- |

## References

- [std::list](https://en.cppreference.com/w/cpp/container/list)
