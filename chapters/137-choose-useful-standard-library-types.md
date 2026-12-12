# Chapter 137 - Choose Useful Standard Library Types

| Previous: [Chapter 136 - Copy and Move Objects Safely](136-copy-and-move-objects-safely.md) | [All chapters](../README.md) | Next: [Chapter 138 - Use Modern C++ Type and Compile-Time Tools](138-use-modern-cpp-type-and-compile-time-tools.md) |
| --- | --- | --- |

## Core idea

The Standard Library has useful types beyond the main sequence and associative containers. Choose a type that states the shape of your data: `std::array` for a fixed number of elements, `std::priority_queue` for highest-priority-first processing, `std::pair` or `std::tuple` for small grouped values, `std::optional` for a value that may be absent, `std::variant` for one of several alternatives, and `std::string_view` for a read-only view of existing text.

Most examples below use C++17. Each type has its own header. Check the compiler's selected language standard when an API is not recognized.

## Fixed-size data with `std::array`

`std::array<T, N>` stores exactly `N` values and knows its size. Unlike a built-in array, it can be copied and passed around as a regular value type.

```cpp
#include <array>
#include <iostream>

int main() {
    std::array<int, 4> scores{76, 88, 91, 85};
    int total = 0;
    for (int score : scores) total += score;
    std::cout << scores.size() << ' ' << total << '\n';
}
```

Expected result: `4 340`.

## Process the next highest priority

`std::priority_queue` exposes the largest value by default. Reading uses `top()`, and removing uses `pop()`. As with stack and queue, `pop()` does not return the removed value.

```cpp
#include <iostream>
#include <queue>

int main() {
    std::priority_queue<int> urgency;
    urgency.push(2);
    urgency.push(9);
    urgency.push(5);
    std::cout << urgency.top() << '\n';
    urgency.pop();
    std::cout << urgency.top() << '\n';
}
```

Expected result: `9`, then `5`. Check `empty()` before calling `top()` or `pop()`.

To make the smallest number appear first, supply a vector and `std::greater` comparator:

```cpp
#include <functional>
#include <iostream>
#include <queue>
#include <vector>

int main() {
    std::priority_queue<int, std::vector<int>, std::greater<int>> nextDeadline;
    nextDeadline.push(12);
    nextDeadline.push(4);
    nextDeadline.push(8);
    std::cout << nextDeadline.top() << '\n';
}
```

Expected result: `4`.

## Group a small number of values

`std::pair` groups two values. `std::tuple` can group more. C++17 structured bindings can give the parts local names:

```cpp
#include <iostream>
#include <string>
#include <tuple>

int main() {
    std::tuple<std::string, int, bool> item{"Map", 240, true};
    auto [title, pages, available] = item;
    std::cout << title << ' ' << pages << ' ' << std::boolalpha << available << '\n';
}
```

Expected result: `Map 240 true`.

Use a small named struct instead when the values form an important domain concept or need descriptive field names.

## Represent a value that may be absent

`std::optional<T>` contains either a value or no value. It makes absence explicit instead of using a special number such as `-1` that might also be valid data:

```cpp
#include <iostream>
#include <optional>

std::optional<int> findRoom(int requested) {
    if (requested == 204) return 18;
    return std::nullopt;
}

int main() {
    auto seats = findRoom(204);
    if (seats) std::cout << *seats << " seats\n";
}
```

Expected result: `18 seats`.

## Represent one of several alternatives

`std::variant<T...>` holds one value from a fixed set of types. Check the active type before accessing it:

```cpp
#include <iostream>
#include <string>
#include <variant>

int main() {
    std::variant<int, std::string> code = std::string("pending");
    if (const auto* text = std::get_if<std::string>(&code)) {
        std::cout << *text << '\n';
    }
}
```

Expected result: `pending`. `std::get<T>` throws `std::bad_variant_access` if the variant currently holds another type. `std::get_if<T>` returns a null pointer instead.

## Read text without owning it

`std::string_view` refers to characters owned somewhere else. It can avoid copying when a function only reads text, but it does not extend the lifetime of that text. Never keep a view after the underlying string or character array has been destroyed or changed in a way that invalidates the view.

```cpp
#include <iostream>
#include <string_view>

void printLabel(std::string_view label) {
    std::cout << '[' << label << "]\n";
}

int main() {
    printLabel("ready");
}
```

Expected result: `[ready]`.

## Solved review questions

1. **When is `std::array` useful?** When the number of elements is fixed and the size should travel with the object.
2. **What does `std::priority_queue::top()` return by default?** A reference to the largest stored value.
3. **How does `std::optional<int>` represent no result?** With an empty optional, commonly returned as `std::nullopt`.
4. **Does `std::string_view` own the characters?** No. It is a non-owning view, so the referenced text must stay alive.

## Solved exercises

1. **Exercise: Which type can store a fixed-size collection of seven days?** `std::array<Day, 7>` if `Day` is the chosen element type.
2. **Exercise: Which header declares `std::priority_queue`?** `<queue>`.
3. **Exercise: How can code safely check for an integer in an optional?** Test whether the optional has a value, then read it with `*value`, `value.value()`, or `value.value_or(fallback)`.
4. **Exercise: Why can a string view become invalid?** Its owner may be destroyed or an owning string may reallocate its character storage.

## Solved coding challenge: Keep the three smallest incoming scores

**Task:** Use a max-heap priority queue to keep only the three smallest scores seen so far. The largest of the retained values is the one to remove when a smaller score arrives.

```cpp
#include <iostream>
#include <queue>
#include <vector>

int main() {
    int scores[] = {8, 3, 9, 1, 6};
    std::priority_queue<int> smallestThree;

    for (int score : scores) {
        smallestThree.push(score);
        if (smallestThree.size() > 3) smallestThree.pop();
    }

    while (!smallestThree.empty()) {
        std::cout << smallestThree.top() << ' ';
        smallestThree.pop();
    }
}
```

Expected result: `6 3 1`. The priority queue prints retained scores from largest to smallest.

| Previous: [Chapter 136 - Copy and Move Objects Safely](136-copy-and-move-objects-safely.md) | [All chapters](../README.md) | Next: [Chapter 138 - Use Modern C++ Type and Compile-Time Tools](138-use-modern-cpp-type-and-compile-time-tools.md) |
| --- | --- | --- |

## References

- [C++ standard library](https://en.cppreference.com/w/cpp/standard_library)
