# Switch statements

A `switch` picks one branch by comparing **one value** against a list of fixed options.

It's a cleaner replacement for a long `if / else if` chain that keeps asking "is `x` equal to this? to that?".

## Toy example: a tea stall menu

The customer types a number, and we print the item and its price.

```cpp
int choice{};
std::cin >> choice;

switch (choice) {
case 1:
    std::cout << "Chai: ₹15\n";
    break;
case 2:
    std::cout << "Coffee: ₹25\n";
    break;
case 3:
    std::cout << "Samosa: ₹12\n";
    break;
default:
    std::cout << "Not on the menu\n";
}
```

| Input | Output |
| --- | --- |
| `2` | `Coffee: ₹25` |
| `3` | `Samosa: ₹12` |
| `9` | `Not on the menu` |

The same logic with `if` would be `if (choice == 1) ... else if (choice == 2) ...`. The `switch` says the intent directly: **one value, many exact matches**.

## The general shape

```cpp
switch (expression) {
case constant1:
    statements;
    break;
case constant2:
    statements;
    break;
default:
    statements;
}
```

- `expression`: evaluated **once**. It must be an integer-like type: `int`, `char`, `long long`, `bool`, or an `enum`.
- `case constant:`: a label, not a block. The value must be known at compile time (a literal, `const`/`constexpr` value, or enum member).
- `break;`: leaves the `switch`. Without it, execution keeps going into the next case.
- `default:`: runs when no case matches. Optional, but usually worth having.

**The core trick:** `switch` jumps to the matching label, then runs downward until it hits `break` or the closing brace.

## Fallthrough: no `break` means keep going

Because cases are just labels, you can stack several on one branch on purpose:

```cpp
switch (grade) {
case 'A':
case 'B':
    std::cout << "Good\n";
    break;
case 'C':
    std::cout << "Pass\n";
    break;
default:
    std::cout << "Retry\n";
}
```

`'A'` lands on its label, finds no statements, and falls into `'B'`'s code. That's **intended fallthrough**.

When a case *with code* should fall into the next one, mark it with `[[fallthrough]];` (C++17). This tells the reader and the compiler it isn't a missing `break`.

```cpp
case 1:
    std::cout << "Setup\n";
    [[fallthrough]];
case 2:
    std::cout << "Run\n";
    break;
```

> [!example]- Additional example: switching on an `enum class`
> ```cpp
> enum class Light { red, yellow, green };
>
> void react(Light light) {
>     switch (light) {
>     case Light::red:    std::cout << "Stop\n";  break;
>     case Light::yellow: std::cout << "Slow\n";  break;
>     case Light::green:  std::cout << "Go\n";    break;
>     }
> }
> ```
> With no `default`, compilers (with `-Wall`) warn if you add `Light::blue` later and forget a case. That warning is a free safety net, so leave out `default` when every enum member is handled.

## Declaring variables inside a case

A variable declared under one label is still in scope for the labels below it. Jumping past its initialization is a compile error.

```cpp
case 1: {
    int total{price * quantity};
    std::cout << total << '\n';
    break;
}
```

**Wrap the case in braces** when it declares a variable. That gives the variable its own scope.

## `switch` or `if`?

| Use `switch` when | Use `if` when |
| --- | --- |
| comparing one value for exact equality | testing ranges like `x > 30` |
| options are compile-time constants | comparing strings or floating-point values |
| handling every member of an `enum` | conditions involve several variables |

## Common mistakes

- **Forgetting `break`.** Case 1 then also runs case 2's code. Compile with `-Wimplicit-fallthrough` to catch it.
- **Switching on a `std::string`.** Not allowed; strings aren't integer-like. Use `if` / `else if`, or map strings to an `enum` first.
- **Using a range or variable as a label.** `case x > 10:` and `case n:` (non-constant `n`) don't compile. Labels must be constant values.
- **Expecting `break` to exit a loop.** Inside a `switch` inside a loop, `break` exits only the `switch`. Use `continue`, a flag, or `return` to affect the loop.

> [!question]- Quick sanity check
> `x` is `2`. Case `2` prints `"two"` with no `break`, case `3` prints `"three"` and breaks. What's printed?
>
> **Answer:** `two` then `three`. Execution falls from case 2 into case 3 and stops at its `break`.

## Related notes

- [[Conditions and loops]]: `switch` is the multi-way sibling of `if / else if`, and its `break` interacts with loop `break`/`continue`.
- [[Operators]]: a `switch` is shorthand for a chain of `==` comparisons on one value.
- [[Variables and types]]: only integer-like types and enums can be switched on.
- [[Integer types and long long]]: `char`, `int`, and `long long` are all valid switch values because they're integral types.
- [[Functions and scope]]: the braces-per-case rule is a scope rule; a `return` inside a case exits the whole function.
