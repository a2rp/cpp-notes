# Chapter 124 - Use a deque at Both Ends

| Previous: [Chapter 123 - Process Items in First-in-First-out Order](123-process-items-in-first-in-first-out-order.md) | [All chapters](../README.md) | Next: [Chapter 125 - Keep Unique Values in a Sorted Set](125-keep-unique-values-in-a-sorted-set.md) |
| --- | --- | --- |

## Core idea

`std::deque<T>` is a double-ended sequence. It supports efficient insertion and removal at both front and back, indexed access, and iteration. Unlike vector, its storage need not be one contiguous block, so do not assume a data pointer spans all elements.

## Example 1

```cpp
#include <deque>
#include <iostream>
#include <string>
int main() { std::deque<int> tasks{3, 4}; tasks.push_front(2); tasks.push_back(5); std::cout << tasks.front() << ' ' << tasks.back() << '\n'; }
```

Expected result: 2 5

## Example 2

```cpp
#include <deque>
#include <iostream>
#include <string>
int main() { std::deque<std::string> history; history.push_back("today"); history.push_front("yesterday"); history.pop_back(); std::cout << history.front() << '\n'; }
```

Expected result: yesterday

## Good habits

- Choose deque when both ends change often. Use vector when contiguous storage and append-heavy access are more important.
- Include the header that declares each container you use.
- Check empty-state and duplicate behavior when the container's rules make them relevant.

## Solved review questions

1. **What does a deque support that a queue adaptor does not expose?** A deque exposes iteration and indexed access as well as operations at both ends.
2. **What should you predict before running an example?** The order, membership, or value each operation will expose.
3. **Why check the container's contract?** It tells you which operations are available and what guarantees they provide.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea; expected result: 2 5.
2. **Exercise: Name one useful edge case.** Check an empty container, a repeated key, or the boundary behavior that applies here.

## Solved coding challenge: Build a short rolling history by adding new items at the front and keeping only three.

**Task:** Build a short rolling history by adding new items at the front and keeping only three. One complete solution is:

```cpp
#include <deque>
#include <iostream>
#include <string>
int main() { std::deque<int> history; for (int n = 1; n <= 4; ++n) { history.push_front(n); if (history.size() > 3) history.pop_back(); } for (int n : history) std::cout << n << ' '; }
```

Expected result: 4 3 2

| Previous: [Chapter 123 - Process Items in First-in-First-out Order](123-process-items-in-first-in-first-out-order.md) | [All chapters](../README.md) | Next: [Chapter 125 - Keep Unique Values in a Sorted Set](125-keep-unique-values-in-a-sorted-set.md) |
| --- | --- | --- |

## References

- [std::deque](https://en.cppreference.com/w/cpp/container/deque)
