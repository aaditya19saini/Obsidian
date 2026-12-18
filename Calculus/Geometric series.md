---
tags: [differential]
---

# Geometric Series

A **geometric series** adds up terms where each one is the previous term times a fixed **common ratio** $r$.

It is the one infinite series you can sum in closed form by hand, which is why it shows up everywhere: loan payments, waiting-time probabilities, and the simplest [[Taylor series]].

## 1. Toy example: halving your pocket money

You get ₹100 today, ₹50 tomorrow, ₹25 the day after, and so on, halving forever.

| Day | Payment | Running total |
| :---: | :---: | :---: |
| 1 | ₹100 | ₹100 |
| 2 | ₹50 | ₹150 |
| 3 | ₹25 | ₹175 |
| 4 | ₹12.50 | ₹187.50 |
| 5 | ₹6.25 | ₹193.75 |

Each day closes **half the remaining gap** to ₹200, so the total never passes ₹200 but gets arbitrarily close.

**Infinitely many payments, finite total: ₹200.**

---

## 2. General form

$$
a + ar + ar^2 + ar^3 + \cdots
$$

| Symbol | Meaning |
| :--- | :--- |
| $a$ | first term (₹100 above) |
| $r$ | common ratio: each term $\div$ the previous one ($\frac12$ above) |
| $n$ | number of terms, for a finite sum |

---

## 3. Finite sum

The sum of the first $n$ terms is

$$
\boxed{S_n = \frac{a(1-r^n)}{1-r}}, \qquad r \neq 1
$$

If $r = 1$, every term equals $a$, so $S_n = na$.

**Example:** $2 + 6 + 18 + 54 + 162$ has $a = 2$, $r = 3$, $n = 5$:

$$
S_5 = \frac{2(1-3^5)}{1-3} = \frac{2(1-243)}{-2} = \boxed{242}
$$

> [!proof]- Derivation: multiply by $r$ and subtract
> Write the sum and a copy shifted by one power of $r$:
>
> $$
> S_n = a + ar + ar^2 + \cdots + ar^{n-1}
> $$
>
> $$
> rS_n = \phantom{a +{}} ar + ar^2 + \cdots + ar^{n-1} + ar^n
> $$
>
> Subtract: every middle term cancels (telescoping), leaving only the ends:
>
> $$
> S_n - rS_n = a - ar^n
> $$
>
> Factor and divide by $1 - r$ (allowed since $r \neq 1$):
>
> $$
> S_n = \frac{a(1-r^n)}{1-r}
> $$

---

## 4. Infinite sum

Let $n \to \infty$ in the finite formula. Everything hinges on $r^n$:

- If $|r| < 1$, then $r^n \to 0$, so $S_n \to \dfrac{a}{1-r}$.
- If $|r| \ge 1$, then $r^n$ does not shrink, so the partial sums never settle.

$$
\boxed{S_\infty = \frac{a}{1-r}} \qquad \text{only when } |r| < 1
$$

**Check with the toy example:** $a = 100$, $r = \frac12$ gives $S_\infty = \frac{100}{1/2} = ₹200$. ✓

| Common ratio | Behaviour | Example |
| :--- | :--- | :--- |
| $\lvert r\rvert < 1$ | converges to $\frac{a}{1-r}$ | $1 + \frac12 + \frac14 + \cdots = 2$ |
| $r = 1$ | diverges (unless $a = 0$) | $1 + 1 + 1 + \cdots$ |
| $r > 1$ | diverges to $\infty$ | $1 + 2 + 4 + 8 + \cdots$ |
| $r = -1$ | partial sums oscillate $1, 0, 1, 0, \dots$ | $1 - 1 + 1 - 1 + \cdots$ |
| $r < -1$ | oscillates with growing size | $1 - 2 + 4 - 8 + \cdots$ |

```desmos-graph
left=-1.5; right=1.5;
top=8; bottom=-1;
---
y=\frac{1}{1-x}|BLUE
y=1+x+x^2+x^3|GREEN|dashed
y=1+x+x^2+x^3+x^4+x^5+x^6+x^7|PURPLE|dashed
x=1|GRAY|dotted
x=-1|GRAY|dotted
```

The partial sums hug $\frac{1}{1-x}$ inside $(-1, 1)$ and peel away outside it.

---

## 5. Geometric series as a power series

Set $a = 1$ and $r = x$:

$$
\boxed{\frac{1}{1-x} = 1 + x + x^2 + x^3 + \cdots = \sum_{n=0}^{\infty} x^n}, \qquad |x| < 1
$$

This is the **Maclaurin series** of $\frac{1}{1-x}$ (see [[Taylor series]]), and its radius of convergence is exactly $1$ because the function blows up at $x = 1$ (see [[Taylor series convergence and remainder]]).

Swapping $x \to -x$ gives $\frac{1}{1+x} = 1 - x + x^2 - x^3 + \cdots$.

> [!example]- Additional example: $\sum n x^n$ by differentiating
> Differentiate both sides of $\sum_{n=0}^{\infty} x^n = \frac{1}{1-x}$ term by term (legal inside $|x| < 1$):
>
> $$
> \sum_{n=1}^{\infty} n x^{n-1} = \frac{1}{(1-x)^2}
> $$
>
> Multiply by $x$:
>
> $$
> \boxed{\sum_{n=1}^{\infty} n x^n = \frac{x}{(1-x)^2}}
> $$
>
> At $x = \frac12$: $\sum \frac{n}{2^n} = \frac{1/2}{1/4} = 2$, the sum used in the [[St. Petersburg Paradox]] and for the mean of a geometric random variable.

> [!question]- Quick sanity check
> Does $\sum_{n=0}^{\infty} \left(\frac{3}{2}\right)^n$ equal $\frac{1}{1 - 3/2} = -2$?
>
> **No.** $|r| = 1.5 \ge 1$, so the series diverges to $\infty$. The formula $\frac{a}{1-r}$ only applies when $|r| < 1$; outside that it outputs a meaningless number.

---

## Common mistakes

- **Using $\frac{a}{1-r}$ when $|r| \ge 1$:** The formula happily returns a number, but the series diverges.
- **Off-by-one in $n$:** $S_n$ has $n$ terms, $a$ through $ar^{n-1}$. The last exponent is $n-1$, not $n$.
- **Wrong first term:** For $\sum_{k=1}^{\infty} (1-p)^{k-1}p$, the first term is $a = p$ (at $k = 1$), not $p(1-p)$.
- **Confusing ratio with difference:** $2, 5, 8, 11$ is arithmetic (add $3$), not geometric.

## Related notes

- [[Taylor series]] — $\frac{1}{1-x} = \sum x^n$ is the simplest Maclaurin series, and a template for building others by substitution.
- [[Taylor series convergence and remainder]] — the $|x| < 1$ condition is a radius of convergence, caused by the singularity at $x = 1$.
- [[Probability Mass Function (PMF)]] — the geometric series proves the geometric PMF sums to $1$.
- [[St. Petersburg Paradox]] — sits exactly on the divergence boundary $r = 1$, which is why its expected payout is infinite.
