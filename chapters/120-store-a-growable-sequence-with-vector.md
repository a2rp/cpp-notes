# Chapter 120 - Store a Growable Sequence with vector

| Previous: [Chapter 119 - Choose a Container for the Job](119-choose-a-container-for-the-job.md) | [All chapters](../README.md) | Next: [Chapter 121 - Use list When Iterator Insertion Matters](121-use-list-when-iterator-insertion-matters.md) |
| --- | --- | --- |

## Core idea

`std::vector<T>` stores a sequence whose size can grow or shrink. Use `push_back` to append, `size` for the number of elements, `at` for checked indexed access, and range-based loops to visit all items. A vector is the natural default for many sequences.

## Example 1

```cpp
#include <iostream>
#include <vector>
int main() { std::vector<int> scores{72, 88}; scores.push_back(95); std::cout << scores.size() << ' ' << scores.at(2) << '\n'; }
```

Expected result: 3 95

## Example 2

```cpp
#include <iostream>
#include <vector>
int main() { std::vector<double> prices{2.5, 3.0, 4.5}; double sum = 0; for (double price : prices) sum += price; std::cout << sum << '\n'; }
```

Expected result: 10

## Good habits

- Do not index an empty vector or use an index equal to size. Prefer `at` when checked access helps, and reserve capacity when you know a large expected size.
- Include the header that declares each container you use.
- Check empty-state and duplicate behavior when the container's rules make them relevant.

## Solved review questions

1. **What does vector::size return?** The number of elements currently stored, not the vector's reserved capacity.
2. **What should you predict before running an example?** The order, membership, or value each operation will expose.
3. **Why check the container's contract?** It tells you which operations are available and what guarantees they provide.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea; expected result: 3 95.
2. **Exercise: Name one useful edge case.** Check an empty container, a repeated key, or the boundary behavior that applies here.

## Solved coding challenge: Collect four temperatures, calculate their average, and print it.

**Task:** Collect four temperatures, calculate their average, and print it. One complete solution is:

```cpp
#include <iostream>
#include <vector>
int main() { std::vector<int> temperatures{18, 20, 22, 24}; int total = 0; for (int t : temperatures) total += t; std::cout << total / static_cast<double>(temperatures.size()) << '\n'; }
```

Expected result: 21

| Previous: [Chapter 119 - Choose a Container for the Job](119-choose-a-container-for-the-job.md) | [All chapters](../README.md) | Next: [Chapter 121 - Use list When Iterator Insertion Matters](121-use-list-when-iterator-insertion-matters.md) |
| --- | --- | --- |

## References

- [std::vector](https://en.cppreference.com/w/cpp/container/vector)
