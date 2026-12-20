# `<cstdlib>`

`<cstdlib>` is a standard header full of **general-purpose utilities inherited from C**: exit codes, ending the program, absolute value, number parsing, random numbers, and memory allocation.

You'll mostly use it for `EXIT_SUCCESS`, `EXIT_FAILURE`, and `std::exit`. Most of its other tools have better modern C++ replacements.

## Toy example: exit with a clear status

A billing program refuses a negative amount and tells the operating system it failed.

```cpp
#include <cstdlib>   // EXIT_SUCCESS, EXIT_FAILURE
#include <iostream>

int main() {
    int amount{};
    std::cin >> amount;

    if (amount < 0) {
        std::cerr << "Amount can't be negative\n";
        return EXIT_FAILURE;
    }

    std::cout << "Charging ₹" << amount << '\n';
    return EXIT_SUCCESS;
}
```

| Input | Output | Exit status |
| --- | --- | --- |
| `250` | `Charging ₹250` | success (`0`) |
| `-40` | `Amount can't be negative` | failure (nonzero, usually `1`) |

`EXIT_SUCCESS` and `EXIT_FAILURE` are named versions of the `return 0;` / `return 1;` convention from [[Hello world]] and [[Errors and debugging]]. **They make the intent readable.**

## Why the name starts with `c`

C has a header called `<stdlib.h>`. C++ wraps each C header in a `c`-prefixed version with no `.h`:

| C header | C++ header | Example |
| --- | --- | --- |
| `<stdlib.h>` | `<cstdlib>` | `std::exit` |
| `<math.h>` | `<cmath>` | `std::sqrt` |
| `<assert.h>` | `<cassert>` | `assert` |

**In C++, include the `c` version** and write `std::` in front of the names.

## What's inside, and what to use today

| `<cstdlib>` tool | What it does | Modern choice |
| --- | --- | --- |
| `EXIT_SUCCESS`, `EXIT_FAILURE` | portable exit codes | still the standard |
| `std::exit(code)` | ends the program from anywhere, after normal cleanup | prefer `return` from `main` |
| `std::abort()` | ends the program **immediately**, without cleanup | used by [[Assertions\|`assert`]] on failure |
| `std::abs(int)` | absolute value of an integer | fine; `<cmath>` covers floating-point |
| `std::atoi`, `std::strtol` | text → number | `std::stoi` from `<string>` |
| `std::rand`, `std::srand` | random numbers | `<random>` (better quality and control) |
| `std::malloc`, `std::free` | raw C memory | [[Vectors\|`std::vector`]], or `new`/smart pointers |
| `std::getenv("PATH")` | reads an environment variable | still the standard |

> [!example]- Additional example: `std::exit` from inside a function
> ```cpp
> #include <cstdlib>
> #include <iostream>
>
> void requirePositive(int value) {
>     if (value <= 0) {
>         std::cerr << "Need a positive value\n";
>         std::exit(EXIT_FAILURE);  // stops the whole program, not just this function
>     }
> }
> ```
> `std::exit` skips the rest of the call chain, so local objects in the calling functions are **not** destroyed properly. Returning an error to `main` is cleaner once programs grow.

## Common mistakes

- **Spelling it `csdlib` or `cstdlib.h`.** The header is exactly `<cstdlib>`: c + std + lib.
- **Relying on another header to include it.** Code using `std::exit` may compile because `<iostream>` happened to pull it in. That isn't guaranteed, so include `<cstdlib>` yourself.
- **Using `std::rand() % n` for real randomness.** It's low-quality and slightly biased. Use `<random>` for anything that matters.
- **Mixing `std::abs` headers.** `std::abs(-2.5)` needs `<cmath>`. With only `<cstdlib>`, you may end up with an integer version and lose the fraction.

> [!question]- Quick sanity check
> What's the difference between `std::exit(EXIT_FAILURE)` and `std::abort()`?
>
> **Answer:** `std::exit` runs normal shutdown (flushes output, destroys static objects). `std::abort` stops immediately with no cleanup; it's what a failed `assert` calls.

## Related notes

- [[Hello world]]: `return 0;` from `main` is the same signal as `return EXIT_SUCCESS;`.
- [[Errors and debugging]]: returning `EXIT_FAILURE` is the readable way to report a failure to the operating system.
- [[Assertions]]: a failed `assert` ends the program with `std::abort` from this header.
- [[Input and output]]: parsing text into numbers is where `std::stoi` replaces the old `std::atoi`.
- [[Vectors]]: `std::vector` replaces manual `std::malloc`/`std::free` memory handling.
