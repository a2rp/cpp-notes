# Chapter 113 - Handle Exceptional Conditions with Exceptions

| Previous: [Chapter 112 - Trace a Bug with a Debugging Routine](112-trace-a-bug-with-a-debugging-routine.md) | [All chapters](../README.md) | Next: [Chapter 114 - Reject Invalid Input Before Use](114-reject-invalid-input-before-use.md) |
| --- | --- | --- |

## Core idea

Exceptions report failures that prevent an operation from producing its normal result. Throw an exception, catch a specific type where the program can respond, and use RAII so resources are released during stack unwinding. Catch by const reference for polymorphic standard exception types.

## Example 1

```cpp
#include <iostream>
#include <stdexcept>
double divide(double a, double b) { if (b == 0) throw std::invalid_argument("divisor cannot be zero"); return a / b; }
int main() { try { std::cout << divide(8, 2) << '\n'; } catch (const std::invalid_argument& error) { std::cerr << error.what() << '\n'; } }
```

Expected result: 4

## Example 2

```cpp
#include <iostream>
#include <stdexcept>
int main() { try { throw std::runtime_error("connection failed"); } catch (const std::exception& error) { std::cout << error.what() << '\n'; } }
```

Expected result: connection failed

## Good habits

- Do not use exceptions for ordinary branching. Avoid empty catch blocks that hide a failure, and do not let destructors throw.
- Trace values and control flow before running a program.
- Test a normal case and a boundary or failure case that matters here.

## Solved review questions

1. **Why catch a standard exception by const reference?** It avoids copying and preserves the exception's dynamic type when handling polymorphic exception objects.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 4.
2. **Exercise: Name one useful check.** Check the relevant input, type, lifetime, or failure condition before relying on the result.

## Solved coding challenge: Reject a negative ticket count by throwing and catch the error at the boundary.

**Task:** Reject a negative ticket count by throwing and catch the error at the boundary. One complete solution is:

```cpp
#include <iostream>
#include <stdexcept>
int checkedTickets(int count) { if (count < 0) throw std::invalid_argument("ticket count cannot be negative"); return count; }
int main() { try { std::cout << checkedTickets(3) << '\n'; } catch (const std::invalid_argument& e) { std::cout << e.what() << '\n'; } }
```

Expected result: 3

| Previous: [Chapter 112 - Trace a Bug with a Debugging Routine](112-trace-a-bug-with-a-debugging-routine.md) | [All chapters](../README.md) | Next: [Chapter 114 - Reject Invalid Input Before Use](114-reject-invalid-input-before-use.md) |
| --- | --- | --- |

## References

- [Exceptions](https://en.cppreference.com/w/cpp/language/exceptions)
