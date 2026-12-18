---
tags: [differential]
---

# Taylor Series Convergence and Remainder

A **Taylor polynomial** $P_n(x)$ always exists when $f$ has $n$ derivatives at $a$, but the infinite **[[Taylor series]]** does not always converge to $f(x)$ everywhere. Two tools tell you *where* it works and *how accurate* a finite truncation is: the **radius of convergence** and the **Lagrange remainder**.

---

## 1. Radius of convergence (concrete failure: $\ln(1+x)$)

Expanding $\ln(1+x)$ around $a = 0$ gives:

$$
\ln(1 + x) = x - \frac{x^2}{2} + \frac{x^3}{3} - \frac{x^4}{4} + \cdots
$$

Compare plugging in $x = 0.5$ versus $x = 2$:
- At **$x = 0.5$**: partial sums settle smoothly toward $\ln(1.5) \approx 0.40547$.
- At **$x = 2$**: terms $\frac{2^n}{n}$ grow without bound, so partial sums swing wildly ($2, 0, 2.67, -1.33, 5.07, -5.6, \dots$) even though $\ln 3 \approx 1.0986$ is perfectly finite!

```desmos-graph
left=-1.5; right=3;
top=3; bottom=-3;
---
y=\ln(1+x)|BLUE
y=x-\frac{x^2}{2}+\frac{x^3}{3}-\frac{x^4}{4}|GREEN|dashed
y=x-\frac{x^2}{2}+\frac{x^3}{3}-\frac{x^4}{4}+\frac{x^5}{5}-\frac{x^6}{6}+\frac{x^7}{7}-\frac{x^8}{8}|PURPLE|dashed
x=1|GRAY|dotted
```

Because $\ln(1+x)$ blows up at $x = -1$ (distance $1$ from $a = 0$), the series only converges for $-1 < x \le 1$ (radius of convergence $R = 1$). By contrast, $e^x$, $\sin x$, and $\cos x$ converge for **all** $x$ because $n!$ in the denominator beats any $x^n$.

---

## 2. Bounding the error: Lagrange remainder

If you stop at degree $n$, the error $R_n(x) = f(x) - P_n(x)$ equals:

$$
\boxed{R_n(x) = \frac{f^{(n+1)}(c)}{(n+1)!}(x - a)^{n+1}} \qquad \text{for some } c \text{ between } a \text{ and } x
$$

| Symbol | Meaning |
| :--- | :--- |
| $R_n(x)$ | exact truncation error $f(x) - P_n(x)$ |
| $f^{(n+1)}(c)$ | $(n+1)$-th derivative at an unknown point $c$ between $a$ and $x$ |
| $\frac{(x-a)^{n+1}}{(n+1)!}$ | the size of the "next neglected term" |

**Intuition:** You don't know $c$ exactly, so you replace $|f^{(n+1)}(c)|$ with its **worst-case upper bound** on the interval between $a$ and $x$.

---

## 3. Worked example: error bound for $e^{0.1}$

Using $P_3(x) = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!}$ at $x = 0.1$ around $a = 0$:
1. The $(n+1) = 4$-th derivative of $e^x$ is $e^c$ for some $0 < c < 0.1$.
2. On $(0, 0.1)$, we know $e^c < e^{0.1} < 1.11$.
3. Plug into the remainder formula:
   $$
   |R_3(0.1)| = \frac{e^c}{4!}(0.1)^4 < \frac{1.11}{24}(0.0001) \approx 4.6 \times 10^{-6}
   $$
   *(Actual error is $4.25 \times 10^{-6}$, safely inside the bound.)*

> [!example]- Additional check: how many terms for $e^1$ within $10^{-6}$?
> For $x = 1$ ($0 < c < 1$, so $e^c < 3$), $|R_n(1)| < \frac{3}{(n+1)!}$.
> At $n = 8$: $\frac{3}{9!} \approx 8.3 \times 10^{-6}$; at $n = 9$: $\frac{3}{10!} \approx 8.3 \times 10^{-7} < 10^{-6}$. Ten terms ($n=0,\dots,9$) suffice.

---

## 4. Common mistakes

- **Plugging $x = 2$ into $\ln(1+x)$'s series:** A Taylor series cannot cross the nearest singularity ($x = -1$ puts distance $1$ as the limit).
- **Evaluating $f^{(n+1)}$ at $a$ inside $R_n(x)$:** The remainder uses an unknown intermediate point $c$ between $a$ and $x$, so you must bound $f^{(n+1)}(c)$ over the whole interval.

## Related notes

- [[Taylor series]] — derives the Taylor polynomial $P_n(x)$ and Maclaurin expansions.
- [[Geometric series]] — $\frac{1}{1-x} = \sum x^n$ diverges for $|x| \ge 1$ for the exact same radius-of-convergence reason.
- [[Fundamental theorem of calculus]] — repeatedly applying $f(x) = f(a) + \int_a^x f'(t)\,dt$ is how Taylor's theorem and its remainder are derived.
