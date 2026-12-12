# Chapter 123 - Process Items in First-in-First-out Order

| Previous: [Chapter 122 - Manage Recent Actions with a Stack](122-manage-recent-actions-with-a-stack.md) | [All chapters](../README.md) | Next: [Chapter 124 - Use a deque at Both Ends](124-use-a-deque-at-both-ends.md) |
| --- | --- | --- |

## Core idea

`std::queue<T>` models a first-in, first-out line. `push` joins the back, `front` observes the next item, and `pop` removes it. The adaptor has no iterators and pop returns no value, so inspect front before removing it.

## Example 1

```cpp
#include <iostream>
#include <string>
#include <queue>
int main() { std::queue<std::string> jobs; jobs.push("report"); jobs.push("invoice"); std::cout << jobs.front() << '\n'; jobs.pop(); std::cout << jobs.front() << '\n'; }
```

Expected result: report; invoice

## Example 2

```cpp
#include <iostream>
#include <string>
#include <queue>
int main() { std::queue<int> line; line.push(12); line.push(18); while (!line.empty()) { std::cout << line.front() << ' '; line.pop(); } }
```

Expected result: 12 18

## Good habits

- Check `empty` before calling front or pop. A queue is useful for print jobs, service lines, and breadth-first processing.
- Include the header that declares each container you use.
- Check empty-state and duplicate behavior when the container's rules make them relevant.

## Solved review questions

1. **Which item does queue::front return?** The oldest item still waiting at the front of the queue.
2. **What should you predict before running an example?** The order, membership, or value each operation will expose.
3. **Why check the container's contract?** It tells you which operations are available and what guarantees they provide.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea; expected result: report; invoice.
2. **Exercise: Name one useful edge case.** Check an empty container, a repeated key, or the boundary behavior that applies here.

## Solved coding challenge: Process three customer IDs in arrival order and print them as they leave.

**Task:** Process three customer IDs in arrival order and print them as they leave. One complete solution is:

```cpp
#include <iostream>
#include <string>
#include <queue>
int main() { std::queue<int> customers; customers.push(31); customers.push(32); customers.push(33); while (!customers.empty()) { std::cout << customers.front() << ' '; customers.pop(); } }
```

Expected result: 31 32 33

| Previous: [Chapter 122 - Manage Recent Actions with a Stack](122-manage-recent-actions-with-a-stack.md) | [All chapters](../README.md) | Next: [Chapter 124 - Use a deque at Both Ends](124-use-a-deque-at-both-ends.md) |
| --- | --- | --- |

## References

- [std::queue](https://en.cppreference.com/w/cpp/container/queue)
