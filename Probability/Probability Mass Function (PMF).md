# Probability Mass Function (PMF)

A **Probability Mass Function (PMF)** gives the exact probability ("mass") sitting at each isolated value of a **discrete** random variable $X$ (such as counts $0, 1, 2, \dots$).

![[pmf_vs_pdf.svg]]

## 1. Toy example & intuition

Think of placing weights on specific ticks of a number line whose total weight is $1$:
- Suppose a biased coin pays $₹1$ with probability $0.3$ and $₹5$ with probability $0.7$.
- The PMF is simply $p_X(1) = 0.3$, $p_X(5) = 0.7$, and $0$ everywhere else.
- Notice each height is an **actual probability** ($0.3$ and $0.7$), unlike a [[Probability Density Function (PDF)|PDF]], where probability comes from area rather than height.

---

## 2. Definition & validity rules

For a discrete random variable $X$, its PMF is:

$$
\boxed{p_X(x) = P(X = x)}
$$

| Term | Meaning |
| :--- | :--- |
| $p_X(x)$ | probability that $X$ equals the exact number $x$ |
| $\operatorname{supp}(X)$ | **support** $\{x : p_X(x) > 0\}$ (finite or countably infinite list) |

A function $p_X$ is a valid PMF if and only if:
1. **Bounded non-negativity:** $0 \le p_X(x) \le 1$ for all $x \in \mathbb{R}$.
2. **Total mass equals $1$:** $\sum_{x \in \operatorname{supp}(X)} p_X(x) = 1$.

---

## 3. Probabilities, CDF, and expectation

- **Event probability:** $P(X \in A) = \sum_{x \in A} p_X(x)$.
- **Cumulative Distribution Function (CDF):** $F_X(x) = P(X \le x) = \sum_{t \le x} p_X(t)$, a staircase function jumping up by $p_X(x_i)$ at each support point.
- **[[Expected value]] & [[Law of the Unconscious Statistician (LOTUS)|LOTUS]]:**
  $$
  E[X] = \sum_{x} x\,p_X(x), \qquad E[g(X)] = \sum_{x} g(x)\,p_X(x)
  $$
- **Joint & conditional PMFs:** For two variables, $p_{X,Y}(x, y) = P(X=x, Y=y)$, marginalizing sums out the other variable ($p_X(x) = \sum_y p_{X,Y}(x, y)$), and [[Independence]] means $p_{X,Y}(x, y) = p_X(x)\,p_Y(y)$.

---

## 4. Canonical example: [[Binomial probability]]

Flip a fair coin $4$ times and count heads: $X \sim \operatorname{Binomial}(4, 0.5)$ on $\{0, 1, 2, 3, 4\}$ has PMF:

$$
p_X(k) = \binom{4}{k}(0.5)^4 = \frac{\binom{4}{k}}{16}
$$

- **Masses:** $\frac{1}{16}, \frac{4}{16}, \frac{6}{16}, \frac{4}{16}, \frac{1}{16}$ (summing to $\frac{16}{16} = 1$).
- **Event probability:** $P(X \ge 2) = p_X(2) + p_X(3) + p_X(4) = \frac{6 + 4 + 1}{16} = \frac{11}{16}$.

> [!example]- Additional examples: Geometric PMF & finding a normalizing constant
> **1. Countably infinite support (Geometric):** If $p_X(k) = (1-p)^{k-1}p$ for $k = 1, 2, \dots$, the [[Geometric series]] gives $\sum_{k=1}^{\infty} (1-p)^{k-1}p = \frac{p}{1-(1-p)} = 1$.
>
> **2. Normalizing constant:** If $p_X(k) = c\,k$ for $k \in \{1, 2, 3, 4\}$ ($0$ otherwise), then $c(1+2+3+4) = 1 \implies c = \frac{1}{10}$.

---

## 5. Common mistakes

- **Ignoring strict vs. inclusive inequalities:** In discrete distributions, $P(X < k)$ and $P(X \le k)$ differ by $p_X(k)$.
- **Letting $p_X(x) > 1$:** A PMF outputs an actual probability, so values outside $[0, 1]$ are invalid (unlike a [[Probability Density Function (PDF)|PDF]]).
- **Omitting the support:** Always specify which $x$ values the formula applies to (and that $p_X(x) = 0$ elsewhere).

## Related notes

- [[Probability Density Function (PDF)]] — continuous counterpart where probability is area under a density curve.
- [[Binomial probability]] — classic finite-support PMF for counting successes.
- [[Geometric series]] — proves normalization for geometric PMFs and powers the [[St. Petersburg Paradox]].
- [[Taylor series]] — proves normalization ($\sum \lambda^k/k! = e^\lambda$) for Poisson PMFs.
- [[Expected value]] — computes $E[X] = \sum x\,p_X(x)$ directly from the PMF.
- [[Law of the Unconscious Statistician (LOTUS)]] — computes $E[g(X)] = \sum g(x)\,p_X(x)$ without finding $Y$'s PMF.
- [[Conditional probability]] & [[Independence]] — govern conditional PMFs $p_{X\mid Y}(x\mid y)$ and joint factorization.
