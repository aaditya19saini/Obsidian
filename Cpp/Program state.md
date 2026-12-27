# Program state

When a program reads input, it often stores information so it can use it later.
**State** is the information a program currently has that matters to what it will do next.

Imagine a program keeping a running total in rupees.

```cpp
int total{100};
total += 50;
```

| Moment | Value of `total` |
| --- | --- |
| Before the addition | 100 |
| After the addition | 150 |

The value of `total` is one part of the program's state. Updating it changes that state.

## What counts as state?

State can include values stored in variables and objects, such as a running total, a list of purchases, or whether the program is finished.
More broadly, the current execution position and other information needed to describe execution can also be part of program state.

## State and data structures

A **data structure** organizes data, such as a `std::vector` holding purchases.
The purchases currently in the vector are part of the program's **state**.
The excerpt uses the terms loosely to describe the data the program keeps while working.

## Common mistakes

- Assuming state means only the latest input. Earlier stored values can still affect the next result.
- Assuming every data structure is the entire state. A flag or counter can also matter.

## Related notes

- [[Variables and types]] — variables hold many of the values that make up state.
- [[Operators]] — assignments and updates can change stored state.
- [[Strings and collections]] — collections organize values that a program can retain.
