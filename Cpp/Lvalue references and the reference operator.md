# Lvalue references and the reference operator

An **lvalue reference** (`T&`) is an alias — another name for an already-existing object in memory. Working through an lvalue reference reads and writes the original object directly, with no copy made.

![[lvalue_reference_memory.svg]]

---

## 1. Lvalues vs. Rvalues (Quick Refresher)

Before binding a reference, it helps to separate the two value categories (introduced in [[Assignment operators]]):

- **Lvalue (locator value):** An expression that identifies an object with a persistent location in memory (you can take its address with `&`). Examples: a named variable `x`, an array/vector element `scores[0]`, or a dereferenced pointer `*ptr`.
  - *Modifiable lvalue:* `int x{10};` — can appear on the left side of `=`.
  - *Non-modifiable (`const`) lvalue:* `const int maxScore{100};` — still lives in memory and has an address, even though `=` cannot overwrite it.
- **Rvalue:** A temporary value without a persistent addressable identity — it usually disappears at the end of the full expression. Examples: literals like `5`, arithmetic results like `a + b`, or a function call returning a value by copy (`getScore()`).

---

## 2. What `&` Means: Reference Declarator vs. Address-of Operator

People often say "the reference operator" for `&`, which causes confusion because **`&` does two completely different jobs** depending on whether it appears in a **declaration** or an **expression** (plus a third job as bitwise AND in [[Operators]]):

| Context                     | Syntax         | Official Role                   | What it does                                                     |
| --------------------------- | -------------- | ------------------------------- | ---------------------------------------------------------------- |
| **Type / declaration**      | `int& ref{x};` | **Lvalue reference declarator** | Declares `ref` as an alias for an existing `int` (`x`).          |
| **Unary in an expression**  | `&x`           | **Address-of operator**         | Returns a pointer (`int*`) containing the memory address of `x`. |
| **Binary in an expression** | `a & b`        | **Bitwise AND operator**        | Performs bit-by-bit AND on two integer values.                   |

**Quick test:** Look at where `&` sits.
- Attached to a **type** in a variable or parameter declaration (`int& r`, `const std::string& s`) $\rightarrow$ **lvalue reference**.
- Placed in front of a **variable/expression** (`&x`, `std::cout << &x`) $\rightarrow$ **address-of operator** (see [[Pointers and references]]).

```cpp
int x{10};
int& ref{x};   // & is in a declaration -> ref is an lvalue reference (alias) to x
int* ptr{&x};  // & is in an expression -> &x evaluates to the address of x
```

Taking the address of `ref` gives the exact same address as `x`: `&ref == &x` is `true`.

### What if `&` is "on the right"?

Depending on what you mean by "to the right", three different things happen in C++:

1. **On the right side of `=` (e.g., `int* ptr = &x;`):**
   Here `&` is in an expression, so it is the **address-of operator** — it produces a pointer (`int*`) holding `x`'s memory address, **not** an lvalue reference.
   ```cpp
   int x{10};
   int* ptr = &x; // OK: &x is an address (type int*)
   // int y = &x; // compile error: cannot store an int* address in an int
   ```

2. **To the right of the space, next to the variable name (`int &ref = x;` vs. `int& ref = x;`):**
   C++ ignores whitespace around `&`, so `int& ref{x};`, `int &ref{x};`, and `int & ref{x};` all mean the **exact same thing** — `ref` is an lvalue reference to `x`.
   - Writing `int& ref` emphasizes that `ref`'s type is "reference to `int`".
   - Writing `int &ref` matches C++'s actual grammar (the `&` binds to `ref`, not `int`), which makes `int &a = x, &b = y;` harder to misread than `int& a = x, b = y;`.

3. **After a variable name in an expression (`x&`):**
   There is **no postfix `&` operator** on variables in C++. Writing `x&;` is a syntax error (unless followed by a second operand like `x & y`, which is binary bitwise AND).
   - *(Advanced exception in class methods: `void update() &;` puts `&` at the far right of a member function declaration. That is an **lvalue ref-qualifier**, meaning `update()` can only be called on an lvalue object, not a temporary.)*

---

## 3. Core Rules of Lvalue References

1. **Must be initialized when declared:**
   A reference cannot exist without an object to alias (see [[Initialization]]).
   ```cpp
   int x{10};
   int& goodRef{x}; // OK
   int& badRef;     // compile error: reference must be initialized
   ```

2. **Cannot be rebound to another object:**
   Once `ref` aliases `x`, it aliases `x` for its entire lifetime. Assigning to `ref` modifies `x` — it does **not** switch `ref` to another variable.
   ```cpp
   int x{10};
   int y{25};
   int& ref{x};

   ref = y; // copies y's value into x (x becomes 25, ref still aliases x)
   ```

3. **Non-`const` lvalue references (`T&`) bind only to modifiable lvalues:**
   If you could bind `int&` to a literal like `5`, changing the reference would try to mutate a temporary literal.
   ```cpp
   int x{10};
   const int c{20};

   int& r1{x};     // OK: x is a modifiable lvalue
   int& r2{5};     // compile error: 5 is an rvalue
   int& r3{x + 1}; // compile error: x + 1 is a temporary rvalue
   int& r4{c};     // compile error: c is const (would allow mutating a const)
   ```

4. **`const` lvalue references (`const T&`) can bind to anything:**
   A `const T&` promises not to mutate the target, so C++ allows it to bind to modifiable lvalues, `const` lvalues, **and** rvalues. When bound to a temporary rvalue, C++ extends that temporary's lifetime to match the reference's scope.
   ```cpp
   const int& cr1{x};     // OK: read-only view of x
   const int& cr2{c};     // OK: read-only view of const c
   const int& cr3{5};     // OK: temporary int{5} lives as long as cr3
   const int& cr4{x + 1}; // OK: temporary result lives as long as cr4
   ```

5. **Cannot be null:**
   Unlike pointers (`nullptr`), an lvalue reference must always refer to a valid object.

---

## 4. Worked Examples

### Example 1: Proving aliasing and modifying in place

```cpp
#include <iostream>

int main() {
    int score{10};
    int& alias{score};

    alias += 5; // modifies score directly

    std::cout << score << '\n';            // 15
    std::cout << (&alias == &score) << '\n'; // 1 (true: identical memory address)
}
```

### Example 2: Function parameters (avoiding copies and mutating caller state)

From [[Functions and scope]]:
- Use **`T&`** when the function needs to modify the caller's object (e.g., `swap`, incrementing a counter).
- Use **`const T&`** when the function only reads a potentially expensive object like `std::string` or `std::vector` (no copy, and works with temporaries/literals too).
- Use **pass by value (`T`)** for small cheap types like `int` or `double` when you don't want to modify the caller's variable.

```cpp
#include <iostream>
#include <string>

void addBonus(int& points, int bonus) {
    points += bonus; // updates caller's variable
}

void printGreeting(const std::string& name) {
    std::cout << "Hello, " << name << '\n'; // no copy, accepts "Ada" too
}

int main() {
    int score{40};
    addBonus(score, 10); // score is now 50

    std::string user{"Aaditya"};
    printGreeting(user);   // binds to lvalue std::string
    printGreeting("Ada");  // creates temporary std::string and binds const std::string&
}
```

### Example 3: Range-based `for` loops without copying

As shown in [[Strings and collections]] and [[Vectors]], using `&` in a range-based `for` loop accesses elements directly instead of copying each element:

```cpp
std::vector<int> scores{80, 95, 72};

for (int& s : scores) {
    s += 5; // modifies elements inside scores
}

for (const int& s : scores) {
    std::cout << s << '\n'; // reads without copying (especially useful for std::string)
}
```

---

## 5. Lvalue Reference (`T&`) vs. Pointer (`T*`)

| Property | Lvalue Reference (`T&`) | Pointer (`T*`) |
| --- | --- | --- |
| **Must be initialized?** | Yes | No (though uninitialized pointers are dangerous) |
| **Can be null?** | No | Yes (`nullptr`) |
| **Can be reassigned to another object?** | No (`ref = y` assigns value) | Yes (`ptr = &y` points elsewhere) |
| **Syntax to access object** | Direct (`ref`) | Dereference (`*ptr` or `ptr->member`) |
| **Requires `&` at call/init site?** | No (`int& r{x};`) | Yes, address-of (`int* p{&x};`) |

Rule of thumb: **prefer references when you always have an object; use pointers (or smart pointers) when "no object" (`nullptr`) or reseating is needed.** See [[Pointers and references]].

---

## 6. Common Mistakes & Pitfalls

1. **Declaring multiple references on one line:**
   The `&` attaches to the declarator name, not the base type for the whole line.
   ```cpp
   int x{1}, y{2};
   int& a{x}, b{y}; // a is int&, but b is a plain int copy!
   ```
   Declare one variable per line (`int& a{x};` then `int& b{y};`).

2. **Expecting `ref = other` to rebind:**
   `ref = other` overwrites the object `ref` already refers to with `other`'s value.

3. **Type mismatch creating a temporary (`const T&` trap):**
   ```cpp
   double d{3.5};
   // int& r{d};       // compile error: converting double -> int creates an rvalue
   const int& cr{d};   // compiles! cr binds to a temporary int{3}, NOT to d
   d = 9.8;            // cr is STILL 3
   ```

4. **Dangling references (lifetime bugs):**
   Never return a reference to a local variable, and be careful holding references to `std::vector` elements if `push_back` later reallocates the vector's memory:
   ```cpp
   int& broken() {
       int local{42};
       return local; // BUG: local is destroyed when broken() returns!
   }
   ```

---

## Summary

- An **lvalue reference** (`T&`) is a permanent, non-null alias to an existing lvalue in memory.
- In C++, **`&` has different meanings by context**: a **reference declarator** in a type (`int& ref{x}`), the **address-of operator** when unary in an expression (`&x`), and **bitwise AND** when binary (`a & b`).
- Prefer **`const T&`** for read-only parameters of non-trivial types, **`T&`** when a function or loop must mutate the caller's object, and never let a reference outlive the object it aliases.

## Related Notes

- [[Pointers and references]]
- [[Assignment operators]]
- [[Operators]]
- [[Functions and scope]]
- [[Initialization]]
- [[Variables and types]]
- [[Strings and collections]]
- [[Vectors]]
