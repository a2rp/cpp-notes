# Chapter 119 - Choose a Container for the Job

| Previous: [Chapter 118 - Build a Small C++ Project from Parts](118-build-a-small-cpp-project-from-parts.md) | [All chapters](../README.md) | Next: [Chapter 120 - Store a Growable Sequence with vector](120-store-a-growable-sequence-with-vector.md) |
| --- | --- | --- |

## Core idea

The Standard Library offers containers with different guarantees. A vector stores values contiguously and grows at the end; a list supports insertion through an iterator; stack and queue adapt a container to LIFO or FIFO access; map and set keep sorted keys; unordered variants use hashing.

## Example 1

```cpp
#include <iostream>
#include <vector>
#include <set>
int main() { std::vector<int> scores{7, 9, 8}; std::set<int> uniqueScores(scores.begin(), scores.end()); std::cout << scores.size() << ' ' << uniqueScores.size() << '\n'; }
```

Expected result: 3 3

## Example 2

```cpp
#include <iostream>
#include <queue>
#include <stack>
int main() { std::queue<int> line; line.push(4); std::stack<int> undo; undo.push(4); std::cout << line.front() << ' ' << undo.top() << '\n'; }
```

Expected result: 4 4

## Good habits

- Choose based on the operations you need, not on a vague idea that one container is always faster. Include the header for each container.
- Include the header that declares each container you use.
- Check empty-state and duplicate behavior when the container's rules make them relevant.

## Solved review questions

1. **Why does the Standard Library provide several containers?** Different containers make different access patterns convenient and carry different performance and ordering guarantees.
2. **What should you predict before running an example?** The order, membership, or value each operation will expose.
3. **Why check the container's contract?** It tells you which operations are available and what guarantees they provide.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea; expected result: 3 3.
2. **Exercise: Name one useful edge case.** Check an empty container, a repeated key, or the boundary behavior that applies here.

## Solved coding challenge: Store three unique sorted course IDs and display them in order.

**Task:** Store three unique sorted course IDs and display them in order. One complete solution is:

```cpp
#include <iostream>
#include <set>
int main() { std::set<int> ids{203, 101, 203, 150}; for (int id : ids) std::cout << id << ' '; }
```

Expected result: 101 150 203

| Previous: [Chapter 118 - Build a Small C++ Project from Parts](118-build-a-small-cpp-project-from-parts.md) | [All chapters](../README.md) | Next: [Chapter 120 - Store a Growable Sequence with vector](120-store-a-growable-sequence-with-vector.md) |
| --- | --- | --- |

## References

- [Containers library](https://en.cppreference.com/w/cpp/container)
