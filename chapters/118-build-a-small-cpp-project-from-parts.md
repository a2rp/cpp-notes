# Chapter 118 - Build a Small C++ Project from Parts

| Previous: [Chapter 117 - Test Cases That Reveal Mistakes](117-test-cases-that-reveal-mistakes.md) | [All chapters](../README.md) | Next: [Chapter 119 - Choose a Container for the Job](119-choose-a-container-for-the-job.md) |
| --- | --- | --- |

## Core idea

A small project combines a clear requirement, focused functions or types, validated input, and tests. Split declarations and definitions into source/header files when the project grows, use a build command consistently, and document how to run it.

## Example 1

```cpp
#include <iostream>
#include <string>
struct Task { std::string title; bool done; };
void print(const Task& task) { std::cout << (task.done ? "[x] " : "[ ] ") << task.title << '\n'; }
int main() { print({"Read chapter", false}); }
```

Expected result: [ ] Read chapter

## Example 2

```cpp
#include <iostream>
int remaining(int total, int completed) { if (completed > total) return 0; return total - completed; }
int main() { std::cout << remaining(8, 3) << " tasks left\n"; }
```

Expected result: 5 tasks left

## Good habits

- Start with a working vertical slice, then add one feature at a time. Keep project files organized and ensure ownership and error paths are clear.
- Trace values and control flow before running a program.
- Test a normal case and a boundary or failure case that matters here.

## Solved review questions

1. **What makes a project easier to extend?** Small components with clear responsibilities, verified inputs, and repeatable tests.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: [ ] Read chapter.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or failure condition before relying on the result.

## Solved coding challenge: Build a tiny task summary that counts completed tasks and prints the remaining count.

**Task:** Build a tiny task summary that counts completed tasks and prints the remaining count. One complete solution is:

```cpp
#include <iostream>
struct Task { const char* title; bool done; };
int countDone(const Task tasks[], int size) { int count = 0; for (int i = 0; i < size; ++i) if (tasks[i].done) ++count; return count; }
int main() { Task tasks[] = {{"Read", true}, {"Practice", false}, {"Review", true}}; int done = countDone(tasks, 3); std::cout << done << " done, " << 3 - done << " remaining\n"; }
```

Expected result: 2 done, 1 remaining

| Previous: [Chapter 117 - Test Cases That Reveal Mistakes](117-test-cases-that-reveal-mistakes.md) | [All chapters](../README.md) | Next: [Chapter 119 - Choose a Container for the Job](119-choose-a-container-for-the-job.md) |
| --- | --- | --- |

## References

- [CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)
