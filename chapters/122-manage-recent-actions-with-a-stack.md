# Chapter 122 - Manage Recent Actions with a Stack

| Previous: [Chapter 121 - Use list When Iterator Insertion Matters](121-use-list-when-iterator-insertion-matters.md) | [All chapters](../README.md) | Next: [Chapter 123 - Process Items in First-in-First-out Order](123-process-items-in-first-in-first-out-order.md) |
| --- | --- | --- |

## Core idea

`std::stack<T>` is a container adaptor with last-in, first-out behavior. `push` adds to the top, `top` observes the newest item, and `pop` removes it. Check `empty` before reading or removing the top; pop does not return the removed value.

## Example 1

```cpp
#include <iostream>
#include <stack>
int main() { std::stack<std::string> undo; undo.push("type A"); undo.push("type B"); std::cout << undo.top() << '\n'; undo.pop(); std::cout << undo.top() << '\n'; }
```

Expected result: type B; type A

## Example 2

```cpp
#include <iostream>
#include <stack>
int main() { std::stack<int> pages; pages.push(1); pages.push(2); while (!pages.empty()) { std::cout << pages.top() << ' '; pages.pop(); } }
```

Expected result: 2 1

## Good habits

- Use a stack for undo history, nested work, or any process that should reverse insertion order. The adaptor intentionally does not expose iterators.
- Include the header that declares each container you use.
- Check empty-state and duplicate behavior when the container's rules make them relevant.

## Solved review questions

1. **Does stack::pop return the removed value?** No. Read top first if needed, then call pop to remove it.
2. **What should you predict before running an example?** The order, membership, or value each operation will expose.
3. **Why check the container's contract?** It tells you which operations are available and what guarantees they provide.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates the chapter idea; expected result: type B; type A.
2. **Exercise: Name one useful edge case.** Check an empty container, a repeated key, or the boundary behavior that applies here.

## Solved coding challenge: Simulate undoing three editor actions and print the action removed each time.

**Task:** Simulate undoing three editor actions and print the action removed each time. One complete solution is:

```cpp
#include <iostream>
#include <stack>
#include <string>
int main() { std::stack<std::string> actions; actions.push("title"); actions.push("paragraph"); actions.push("link"); while (!actions.empty()) { std::cout << "undo " << actions.top() << '\n'; actions.pop(); } }
```

Expected result: undo link; undo paragraph; undo title

| Previous: [Chapter 121 - Use list When Iterator Insertion Matters](121-use-list-when-iterator-insertion-matters.md) | [All chapters](../README.md) | Next: [Chapter 123 - Process Items in First-in-First-out Order](123-process-items-in-first-in-first-out-order.md) |
| --- | --- | --- |

## References

- [std::stack](https://en.cppreference.com/w/cpp/container/stack)
