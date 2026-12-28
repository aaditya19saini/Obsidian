# Operators

Operators perform actions on values or objects. For example, `a + b` adds two values, while `a = b` stores a value in `a`.

In the book, `lval` means an lvalue. On the left of assignment it must be modifiable, as in `score = 5`. The name `score` can also be read on the right, as in `total = score`.

## Assignment and updates

| Example | Name | Meaning |
| --- | --- | --- |
| `a = b` | Assignment | Store the value of `b` in `a` |
| `++a` | Pre-increment | Increase `a` by 1 and use the updated value |
| `--a` | Pre-decrement | Decrease `a` by 1 and use the updated value |
| `a += b` | Compound assignment | Add `b` to `a` and store the result |
| `a -= b` | Compound assignment | Subtract `b` from `a` |
| `a *= b` | Compound assignment | Multiply `a` by `b` |
| `a /= b` | Compound assignment | Divide `a` by `b` |
| `a %= b` | Compound assignment | Store the integer remainder |

For ordinary numbers, `a += b` behaves like `a = a + b` and evaluates the left operand only once.

```cpp
int a{3};
int b{++a}; // a is 4, b is 4
int c{a++}; // a is 5, c is 4
```

Post-increment `a++` and post-decrement `a--` use the old value as the expression's result.

## Arithmetic

| Example | Name |
| --- | --- |
| `-a` | Unary minus, negates a value |
| `a * b` | Multiply |
| `a / b` | Divide |
| `a % b` | Remainder for integer operands |
| `a + b` | Add |
| `a - b` | Subtract |

```cpp
int quotient{7 / 2};    // 3
int remainder{7 % 2};   // 1
double fraction{7.0 / 2}; // 3.5
```

Integer division truncates toward zero. Integer division and remainder require a nonzero divisor.

## Comparisons and logic

| Example | Name |
| --- | --- |
| `a < b` | Less than |
| `a <= b` | Less than or equal |
| `a > b` | Greater than |
| `a >= b` | Greater than or equal |
| `a == b` | Equal |
| `a != b` | Not equal |
| `a && b` | Logical AND |
| `a || b` | Logical OR |
| `!a` | Logical NOT |

These built-in operators produce a `bool`. For built-in `&&` and `||`, the right operand is evaluated only if needed.

```cpp
bool allowed{age >= 18 && hasTicket};
```

Use `=` to assign and `==` to compare.

## Input and output

| Example | Meaning |
| --- | --- |
| `out << b` | Write `b` to an output stream (`std::ostream`) |
| `in >> b` | Read from an input stream (`std::istream`) into `b` |

```cpp
int age{};
std::cin >> age;
std::cout << age;
```

Include `<iostream>` for `std::cin` and `std::cout`. With integer operands, `<<` and `>>` instead perform bit shifts.

## Calls and lambdas

| Example | Meaning |
| --- | --- |
| `f(a)` | Call `f` with argument `a` |
| `f<T>(a)` | Call a function template with explicit type argument `T` |
| `[](int a) { return a + 1; }` | Create a lambda that takes an `int` and returns the next value |

```cpp
template<typename T>
T twice(T a) { return a + a; }

auto next = [](int a) { return a + 1; };
int six{twice<int>(3)};
int four{next(3)};
```

The empty `[]` is the lambda's capture list. Here it captures nothing.

## Type conversion

`T(a)` uses function-style conversion to produce a value of type `T`.

```cpp
int a{3};
double b{double(a)}; // 3.0, a widening conversion here
```

This syntax can also perform conversions that lose information, such as `int(3.9)`. See [[Narrowing conversions]].

## Other operators to recognize

- `&` can mean address-of, bitwise AND, or an lvalue reference declarator. See [[Lvalue references and the reference operator]].
- `*` can mean multiplication or pointer dereference.
- `.` accesses a member, as in `person.name`.
- `?:` selects between two expressions, as in `ready ? 1 : 0`. See [[Colon in C++]] for other uses of `:`.

## Related notes

- [[Assignment operators]] — focuses on assignment and updating values.
- [[Functions and scope]] — explains parameters and return values used in calls.
- [[Input and output]] — shows how stream extraction and insertion work in programs.
