# Initialization

Initialization means giving an object its first value. Initialize variables before using them so their values are predictable.

```cpp
int score{10};  // initialize with 10
int count{};    // value-initialize; for int this is 0
```

The braces are called list initialization. They reject many narrowing conversions, such as placing `4.9` into an `int`:

```cpp
int whole{4.9}; // compile-time error: would lose the fraction
```

Other forms you may see:

```cpp
int a = 5; // copy initialization
int b(6);  // direct initialization
int c{7};  // direct-list initialization
int d{};   // value initialization; zero for an int
```

For local variables, `int a;` does not give `a` a useful initial value. Reading it before assigning a value is a bug. Global and `static` variables have different initialization rules, but prefer initializing variables where they are declared.

A declaration like `int x();` declares a function named `x`; it does not create an integer. Use `int x{};` for a zero-initialized integer.

## Braces do not create an array (`int x{4}` vs. arrays)

Because `{...}` looks like a collection literal in other languages (or like an array initializer `{1, 2, 3}`), it is easy to assume `int x{4};` creates an array. It does not — the **type on the left (`int`)** decides what object is created, and `{4}` is just the syntax giving that single `int` its initial value `4`.

To create an array, the variable declaration needs **square brackets `[]`** (or a container type like `std::vector` / `std::array`):

| Declaration | What it actually creates | Elements / value |
| --- | --- | --- |
| `int x{4};` | One `int` | `4` |
| `int arr[4]{};` | Fixed-size array of **4** `int`s (zero-initialized) | `{0, 0, 0, 0}` |
| `int arr[]{4};` | Fixed-size array of **1** `int` (size deduced from `{4}`) | `{4}` |
| `int arr[4]{1, 2};` | Fixed-size array of **4** `int`s (rest zero-filled) | `{1, 2, 0, 0}` |
| `std::vector<int> v{4};` | Vector with **1** element | `{4}` |
| `std::vector<int> v(4);` | Vector with **4** zero-initialized elements | `{0, 0, 0, 0}` |

Notice the `std::vector` trap in the last two rows: `v{4}` uses braces (list of elements $\rightarrow$ 1 element equal to `4`), while `v(4)` uses parentheses (count constructor $\rightarrow$ 4 zeros). See [[Strings and collections]] and [[Vectors]].

One extra `auto` nuance (since C++17):
- `auto x{4};` deduces `int` (a single `int`, value `4`).
- `auto list = {4};` deduces `std::initializer_list<int>` (still not a raw array).

**Rule of thumb:** initialize variables when declaring them, and prefer braces when they fit the code.
