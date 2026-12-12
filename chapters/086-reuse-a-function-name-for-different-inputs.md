# Chapter 086 - Reuse a Function Name for Different Inputs

| Previous: [Chapter 085 - Compose Functions into a Practical Workflow](085-compose-functions-into-a-practical-workflow.md) | [All chapters](../README.md) | Next: [Chapter 087 - Understand Local and Global Scope](087-understand-local-and-global-scope.md) |
| --- | --- | --- |

## Core idea

Function overloading lets functions share a name when their parameter lists differ. The compiler selects a matching overload from the argument count and types. A return type alone cannot distinguish overloads, and ambiguous conversions can make a call fail.

## Example 1

```cpp
#include <iostream>
int area(int side) { return side * side; }
int area(int width, int height) { return width * height; }
int main() { std::cout << area(5) << ' ' << area(5, 3) << '\n'; }
```

Expected result: 25 15

## Example 2

```cpp
#include <iostream>
#include <string>
void show(int value) { std::cout << "Number " << value << '\n'; }
void show(const std::string& value) { std::cout << "Text " << value << '\n'; }
int main() { show(8); show(std::string("eight")); }
```

Expected result: Number 8; Text eight

## Good habits

- Make overloads perform the same conceptual job. Avoid surprising behavior when implicit conversions make selection unclear.
- Trace values and control flow before running a program.
- Test an ordinary input and one boundary case that matters to this topic.

## Solved review questions

1. **Can overloads differ only by return type?** No. The compiler uses the parameter list to choose a function call, not the expected result type.
2. **What should you predict before running an example?** Its output and the values each operation uses.
3. **Why test a boundary case?** It can reveal an assumption hidden by an ordinary example.

## Solved exercises

1. **Exercise: What does Example 1 demonstrate?** It demonstrates this chapter's idea; expected result: 25 15.
2. **Exercise: State one helpful check.** Check the relevant input, type, lifetime, or boundary condition before using the value.

## Solved coding challenge: Overload a function named convert for kilometers-to-meters and Celsius-to-Fahrenheit using distinct parameter types.

**Task:** Overload a function named convert for kilometers-to-meters and Celsius-to-Fahrenheit using distinct parameter types. One complete solution is:

```cpp
#include <iostream>
double convert(double kilometers) { return kilometers * 1000.0; }
int convert(int celsius) { return celsius * 9 / 5 + 32; }
int main() { std::cout << convert(2.5) << ' ' << convert(20) << '\n'; }
```

Expected result: 2000 68

| Previous: [Chapter 085 - Compose Functions into a Practical Workflow](085-compose-functions-into-a-practical-workflow.md) | [All chapters](../README.md) | Next: [Chapter 087 - Understand Local and Global Scope](087-understand-local-and-global-scope.md) |
| --- | --- | --- |

## References

- [Function overloading](https://en.cppreference.com/w/cpp/language/overload_resolution)
