# Probability Density Function (PDF)

A **Probability Density Function (PDF)** describes the probability distribution of a **continuous** random variable $X$—a random variable that can take any real value in an interval (like height, time, or temperature). Instead of assigning probability to individual points, a PDF specifies **probability per unit length**, and probabilities come from **integrating** (taking the area under the curve) over intervals.

![[pmf_vs_pdf.svg]]

## Intuition: density, not probability

Think of a thin metal rod of total mass $1\text{ kg}$:
- If you ask "how much mass is at the exact mathematical point $x = 2.5000\dots$?" the answer is **$0\text{ kg}$**, because a single point has zero width.
- Instead, you measure the **linear density** $f_X(x)$ in $\text{kg per meter}$, and find the mass of a piece $[a, b]$ by integrating density over length: $\int_a^b f_X(x)\,dx$.

A PDF works identically:
- **$f_X(x)$ is NOT a probability**—it is a **density** (probability per unit of $x$).
- For a tiny interval $[x, x + dx]$, the probability is approximately:
  $$
  P(x \le X \le x + dx) \approx f_X(x)\,dx
  $$
- Because $f_X(x)$ is density per unit length, **$f_X(x)$ can be larger than $1$** if the distribution is squeezed into a narrow region—only the **total area** has to equal $1$.

### Visual intuition: narrow PDFs can exceed $1$

Compare two Normal PDFs below (both have total area $= 1$):
- **Blue:** $Z \sim \mathcal{N}(0, 1)$ with PDF $\frac{1}{\sqrt{2\pi}}e^{-x^2/2}$ (peak $\approx 0.399$)
- **Orange:** $W \sim \mathcal{N}(0, 0.25^2)$ with PDF $\frac{1}{0.25\sqrt{2\pi}}e^{-\frac{x^2}{2(0.25)^2}}$ (peak $\approx 1.596 > 1$!)

```desmos-graph
left=-3; right=3;
top=1.8; bottom=-0.15;
---
y=\frac{1}{\sqrt{2\pi}}e^{-\frac{x^2}{2}}|BLUE|
y=\frac{1}{0.25\sqrt{2\pi}}e^{-\frac{x^2}{2\cdot 0.25^2}}|ORANGE|
y=1|GRAY|dashed
```

---

## Definition and valid PDF conditions

A function $f_X : \mathbb{R} \to [0, \infty)$ is the PDF of a continuous random variable $X$ if for every interval $[a, b]$:

$$
P(a \le X \le b) = \int_{a}^{b} f_X(x)\,dx
$$

Any function $f(x)$ is a valid PDF if and only if it satisfies two conditions:

1. **Non-negativity:**
   $$
   f_X(x) \ge 0 \qquad \text{for all } x \in \mathbb{R}
   $$
   *(There is **no** upper bound $f_X(x) \le 1$!)*
2. **Normalization (total area equals $1$):**
   $$
   \int_{-\infty}^{\infty} f_X(x)\,dx = 1
   $$

The set $\{x : f_X(x) > 0\}$ is the **support** of $X$.

---

## Why $P(X = c) = 0$ and endpoints do not matter

For any single number $c$:

$$
P(X = c) = \int_{c}^{c} f_X(x)\,dx = 0
$$

As a consequence, strict and inclusive inequalities give the **exact same probability** for continuous random variables:

$$
P(a < X < b) = P(a \le X < b) = P(a < X \le b) = P(a \le X \le b) = \int_{a}^{b} f_X(x)\,dx
$$

*(Compare with [[Probability Mass Function (PMF)|PMFs]], where endpoints can carry nonzero point mass and $P(X < k) \neq P(X \le k)$.)*

> **Important subtlety:** $P(X = c) = 0$ does **not** mean $X = c$ is impossible! When you spin an ideal spinner from $0$ to $1$, *some* exact angle $c$ must occur, even though every individual $c$ had probability $0$ beforehand.

---

## Connection to CDF, expectation, and transformations

- **Cumulative Distribution Function (CDF):**
  $$
  F_X(x) = P(X \le x) = \int_{-\infty}^{x} f_X(t)\,dt
  $$
  By the Fundamental Theorem of Calculus, wherever $F_X$ is differentiable, the PDF is the **derivative** of the CDF:
  $$
  f_X(x) = F_X'(x)
  $$
- **[[Expected value|Expected value]] and [[Law of the Unconscious Statistician (LOTUS)|LOTUS]]:**
  $$
  E[X] = \int_{-\infty}^{\infty} x\,f_X(x)\,dx, \qquad E[g(X)] = \int_{-\infty}^{\infty} g(x)\,f_X(x)\,dx
  $$
- **[[Even and odd functions|Symmetry]] shortcuts:** If $f_X(x)$ is even (like $\mathcal{N}(0, 1)$), then $x\,f_X(x)$ is odd, immediately giving $E[X] = 0$ whenever the integral converges absolutely.
- **Transforming a PDF ([[Jacobian transformation]]):** If $Y = g(X)$ is smooth and invertible with $x = g^{-1}(y)$, probability mass in each tiny interval is conserved ($f_Y(y)\,dy = f_X(x)\,dx$), so:
  $$
  f_Y(y) = f_X\!\left(g^{-1}(y)\right)\left|\frac{dx}{dy}\right|
  $$
  Because $f_X(x)$ is density *per unit $x$*, stretching $x$ into $y$ dilutes the density by $\left|\frac{dx}{dy}\right|$.

---

## Joint, marginal, and conditional PDFs

For two continuous random variables $(X, Y)$:

- **Joint PDF:** $f_{X,Y}(x, y) \ge 0$ with $\int_{-\infty}^{\infty}\int_{-\infty}^{\infty} f_{X,Y}(x, y)\,dx\,dy = 1$, and:
  $$
  P\bigl((X, Y) \in R\bigr) = \iint_{R} f_{X,Y}(x, y)\,dx\,dy
  $$
- **Marginal PDFs (integrating out the other variable):**
  $$
  f_X(x) = \int_{-\infty}^{\infty} f_{X,Y}(x, y)\,dy, \qquad f_Y(y) = \int_{-\infty}^{\infty} f_{X,Y}(x, y)\,dx
  $$
- **Conditional PDF (see [[Conditional probability]]):** Wherever $f_Y(y) > 0$:
  $$
  f_{X \mid Y}(x \mid y) = \frac{f_{X,Y}(x, y)}{f_Y(y)}
  $$
- **[[Independence]]:** $X$ and $Y$ are independent if and only if the joint PDF factors into the product of the marginals:
  $$
  f_{X,Y}(x, y) = f_X(x)\,f_Y(y)
  $$

---

## Worked examples

### Example 1: Density greater than $1$ ($\operatorname{Uniform}(0, 0.25)$)

Let $X \sim \operatorname{Uniform}(0, 0.25)$, so its PDF is constant on $[0, 0.25]$ and $0$ outside:

$$
f_X(x) =
\begin{cases}
4 & 0 \le x \le 0.25 \\
0 & \text{otherwise}
\end{cases}
$$

- **Valid PDF check:** $f_X(x) \ge 0$ everywhere, and total area $= \int_0^{0.25} 4\,dx = 4 \times 0.25 = 1$. Even though $f_X(x) = 4 > 1$, this is completely valid!
- **Interval probability:** $P(0.1 \le X \le 0.2) = \int_{0.1}^{0.2} 4\,dx = 4(0.2 - 0.1) = 0.4$.

### Example 2: Finding a normalizing constant (Exponential PDF)

Suppose $f_X(x) = c\,e^{-2x}$ for $x \ge 0$ and $f_X(x) = 0$ for $x < 0$. Find $c$ and $P(X > 1)$.

1. Enforce $\int_{-\infty}^{\infty} f_X(x)\,dx = 1$:
   $$
   \int_{0}^{\infty} c\,e^{-2x}\,dx = c\left[-\frac{e^{-2x}}{2}\right]_{0}^{\infty} = \frac{c}{2} = 1 \implies c = 2
   $$
2. Verify $f_X(x) = 2e^{-2x} \ge 0$ on $[0, \infty)$.
3. Compute $P(X > 1)$:
   $$
   P(X > 1) = \int_{1}^{\infty} 2e^{-2x}\,dx = \left[-e^{-2x}\right]_{1}^{\infty} = e^{-2} \approx 0.1353
   $$

### Example 3: Standard Normal ($Z \sim \mathcal{N}(0, 1)$)

The standard normal PDF is $f_Z(z) = \frac{1}{\sqrt{2\pi}}e^{-z^2/2}$ for $z \in (-\infty, \infty)$:
- At $z = 0$, $f_Z(0) = \frac{1}{\sqrt{2\pi}} \approx 0.3989$ is the **height (density)**, while $P(Z = 0) = 0$.
- The probability $P(-1 \le Z \le 1) = \int_{-1}^{1} \frac{1}{\sqrt{2\pi}}e^{-z^2/2}\,dz \approx 0.6827$ is the **area** under the curve between $-1$ and $1$.

---

## PMF vs. PDF at a glance

| Feature | PMF $p_X(x)$ | PDF $f_X(x)$ |
| :--- | :--- | :--- |
| **Variable type** | Discrete (countable values) | Continuous (intervals) |
| **Meaning of value** | Actual probability $P(X=x)$ | Density (probability per unit $x$) |
| **Allowed range** | $0 \le p_X(x) \le 1$ | $f_X(x) \ge 0$ (can exceed $1$) |
| **Normalization** | $\sum_x p_X(x) = 1$ | $\int_{-\infty}^{\infty} f_X(x)\,dx = 1$ |
| **Single point $P(X=c)$** | $p_X(c)$ (can be $> 0$) | Always $0$ |
| **Relation to CDF** | Jump size of $F_X$ at $x$ | Derivative $f_X(x) = F_X'(x)$ |
| **Change of variable** | Relabel / sum preimages directly | Needs [[Jacobian transformation]] factor |

---

## Common mistakes

- **Thinking $f_X(x) \le 1$:** False—any continuous distribution squeezed onto a width smaller than $1$ must have $f_X(x) > 1$ somewhere so the area stays $1$.
- **Plugging $x$ into $f_X(x)$ and calling it a probability:** $f_X(x)$ is density, not $P(X = x)$. Always integrate over an interval $[a, b]$.
- **Thinking $P(X = c) = 0$ means $X = c$ cannot happen:** Zero probability for a single point in a continuum means zero width, not impossibility.
- **Transforming $Y = g(X)$ without a [[Jacobian transformation]]:** Writing $f_Y(y) = f_X(g^{-1}(y))$ drops the stretching factor $\left|\frac{dx}{dy}\right|$ and breaks normalization ($\int f_Y(y)\,dy \neq 1$).
- **Forgetting indicator/support bounds:** Writing $f_X(x) = 2e^{-2x}$ without "$x \ge 0$ (and $0$ for $x < 0$)" leads to integrating from $-\infty$ to $\infty$, which blows up to $+\infty$.

---

## Summary

- A **PDF** $f_X(x)$ applies to **continuous** random variables and measures probability density (height $\times$ width $\approx$ probability).
- Valid PDFs require $f_X(x) \ge 0$ and $\int_{-\infty}^{\infty} f_X(x)\,dx = 1$.
- Probabilities and expectations are computed by **integrating** over intervals, and transforming continuous variables requires a [[Jacobian transformation]].

---

## Related notes

- [[Probability Mass Function (PMF)]] — the discrete counterpart where point values give actual probabilities.
- [[Expected value]] — defines $E[X] = \int x\,f_X(x)\,dx$ using the PDF.
- [[Law of the Unconscious Statistician (LOTUS)]] — computes $E[g(X)] = \int g(x)\,f_X(x)\,dx$ without finding $f_Y(y)$.
- [[Jacobian transformation]] — finds the transformed PDF $f_Y(y)$ for $Y = g(X)$.
- [[Even and odd functions]] — symmetry rules for integrating PDFs like $\mathcal{N}(0, 1)$.
- [[Independence]] & [[Conditional probability]] — govern joint, marginal, and conditional PDFs.
- [[Variance and Covariance]] — second-moment summaries computed from 1D and joint PDFs.
