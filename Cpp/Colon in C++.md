# Colon in C++

The meaning of `:` depends on where it appears in C++.
For example, `condition ? 1 : 0` chooses a value, while `for (int x : numbers)` visits each element.

## Conditional operator

```cpp
int score{75};
const char* result{score >= 50 ? "pass" : "fail"};
```

The operator is `?:` as a pair. If the condition is true, the expression after `?` is selected. Otherwise, the expression after `:` is selected.

## Range-based for

```cpp
int numbers[]{2, 4, 6};
for (int x : numbers) {
    std::cout << x << '\n';
}
```

Read this as “for each `x` in `numbers`.” See [[Conditions and loops]].

For `for (double x : temps)`, each iteration copies the next temperature into `x` as a `double`.
Changing `x` does not change the original element. Use `double& x` to modify a `double` element in place, or `const double& x` for read-only access without copying.

## Labels and access

- In `case 1:` and `default:`, the colon ends a [[Switch statements|switch label]].
- In a class, `public:` and `private:` introduce access sections. See [[Classes and structs]].

## Other uses

- In `Counter(int n) : value{n} {}`, the colon starts the constructor's member initializer list.
- In `std::cout`, the double colon `::` is the scope resolution operator. It identifies `cout` in namespace `std`.

## Common mistakes

- Using `:` alone for a conditional expression. The full operator is `?:`.
- Confusing `:` with `::`. They have different roles.

## Related notes

- [[Operators]] — introduces the conditional operator.
- [[Conditions and loops]] — shows range-based iteration.
