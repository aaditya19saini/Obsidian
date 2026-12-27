# constexpr

`constexpr` marks a variable whose value can be used in a constant expression.
This lets the compiler evaluate computations during compilation when the context requires a constant expression.

Suppose a program always has seven days per week.

```cpp
constexpr int daysPerWeek{7};
constexpr int daysInFourWeeks{daysPerWeek * 4}; // 28
```

Both values are known at compile time.
A `constexpr` variable must be initialized with a suitable constant expression and is implicitly `const`.

## constexpr and const

```cpp
int input{};
std::cin >> input;
const int limit{input};       // fixed after initialization
constexpr int days{7};        // known at compile time
// constexpr int x{input};   // error: input is only known at runtime
```

Use `const` when the value should stay fixed after initialization.
Use `constexpr` for a value that must be available as a constant expression.
Some `const` variables, such as `const int days{7};`, can also be used in constant expressions.

## constexpr functions

```cpp
constexpr int square(int n) {
    return n * n;
}

constexpr int nine{square(3)}; // evaluated at compile time
int input{};
std::cin >> input;
int result{square(input)};     // can run at runtime
```

A `constexpr` function can be evaluated at compile time when its arguments and operations allow it.
Calls using runtime input can still work normally. The input examples require `<iostream>`.

## Common mistakes

- Expecting a `constexpr` variable to accept a value read from `std::cin`.
- Assuming every call to a `constexpr` function happens at compile time.

## Related notes

- [[Variables and types]] — introduces `const` for values that should not change.
- [[Initialization]] — explains how variables receive their initial values.
- [[Functions and scope]] — introduces the functions that `constexpr` can also qualify.
