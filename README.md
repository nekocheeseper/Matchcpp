# Matchcpp

Matchcpp is a small header-only library that brings `match` / `case` / `default` to C++11. It reads like a `switch`, but works with any type that has an `operator==`.

```cpp
#include <iostream>
#include <string>
#include <match.hpp>

int main() {
    std::string cmd = "stop";

    match(cmd) {
        case("start") { std::cout << "starting\n"; break; }
        case("stop")  { std::cout << "stopping\n"; break; }
        default()     { std::cout << "unknown command: " << _ << "\n"; }
    }
}
```

## Installation

Copy the files in `include/` into your project, or add the repository with CMake (3.20 or later):

```cmake
add_subdirectory(Matchcpp)
target_link_libraries(your_target PRIVATE matchcpp)
```

## Usage

### `match(value)`

`match` evaluates `value` once and opens a new scope in which `_` refers to it. The value can be a variable or a temporary, such as the result of a function call. Use `break` to leave the `match` at any point.

### `case(value)`

Cases are checked from top to bottom, and every case that equals the matched value runs. End a case with `break` to stop at the first hit, which is the usual way to write a `match`:

```cpp
match(x) {
    case(1)     { std::cout << "one\n"; break; }
    case(foo()) { std::cout << "same as foo()\n"; break; }
}
```

Written this way, a `match` behaves like a `switch`, but without a jump table: each case is a plain `==` comparison.

A case's expression is evaluated only when the `match` reaches it, so take care with functions that have side effects. Here, `foo()` is not called when `x` is `1`.

### `default()`

`default()` runs when none of the cases above it matched, so it belongs at the end. Add an `else` to handle the opposite situation, where at least one case matched:

```cpp
match(x) {
    case(1)   { std::cout << "one\n"; }
    case(2)   { std::cout << "two\n"; }
    default() { std::cout << "no match\n"; }
    else      { std::cout << "matched something\n"; }
}
```

The cases above have no `break` because it would leave the `match` before reaching the `else`.

### `case(_)`

`_` also serves as a wildcard. `case(_)` compares the value with itself, so it matches anything:

```cpp
match(x) {
    case(1) { std::cout << "one\n"; break; }
    case(_) { std::cout << "anything else\n"; }
}
```

Unlike `case _:` in Python, it still runs after an earlier match if that case did not `break`. It also depends on the type's `operator==`: a value that is not equal to itself, such as `NaN`, will not match.

### `case` with `else`

An `else` after a `case` runs when that case does not match:

```cpp
match(x) {
    case(1) { std::cout << "one\n"; }
    else    { std::cout << "not one\n"; }
}
```

The `else` belongs to that one case and ignores the others, so avoid it in a `match` with several cases and use `default()` instead.

## Notes

**Changing the matched variable.** `_` is a reference, so if a case modifies the matched variable, later cases compare against the new value. This is intentional:

```cpp
int x = 1;
match(x) {
    case(1) { x = 2; }
    case(2) { std::cout << "now two\n"; }  // also runs
}
```

**Using `switch` in the same file.** `case` and `default` are macros only when followed by a parenthesis, so an ordinary `switch` still works. Just write `case 3:` rather than `case(3):`.

```cpp
switch (k) {
    case 3: std::cout << "three\n"; break;
    default: break;
}
```

**Known issue.** Inside a `match`, `continue` leaves the `match` instead of continuing the enclosing loop.

## License

Matchcpp is released under the [Boost Software License 1.0](LICENSE).
