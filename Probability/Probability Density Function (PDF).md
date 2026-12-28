# Probability Density Function (PDF)

A **Probability Density Function (PDF)** describes a **continuous** random variable $X$ (such as time, height, or weight). Instead of giving probabilities at single points, it gives **probability per unit length**, so probabilities come from **area under the curve**.

![[pmf_vs_pdf.svg]]

## 1. Toy example & intuition (why density can exceed $1$)

Suppose a bus arrives uniformly at any instant between $0$ and $0.25$ hours ($15$ minutes). The width of $[0, 0.25]$ is $\frac{1}{4}$.

For the total rectangle area ($\text{height} \times \text{width}$) to equal $1$, the constant height $f_X(x)$ on $[0, 0.25]$ must be **$4$**:

$$
\text{height} \times 0.25 = 1 \implies f_X(x) = 4 \quad \text{for } 0 \le x \le 0.25
$$

- **$f_X(x) = 4 > 1$ is completely valid**, because $f_X(x)$ is **density** (probability per hour), not a probability.
- Over a narrow slice $[x, x + dx]$, the actual probability is $P(x \le X \le x + dx) \approx f_X(x)\,dx$.

```desmos-graph
left=-3; right=3;
top=1.8; bottom=-0.15;
---
y=\frac{1}{\sqrt{2\pi}}e^{-\frac{x^2}{2}}|BLUE|
y=\frac{1}{0.25\sqrt{2\pi}}e^{-\frac{x^2}{2\cdot 0.25^2}}|ORANGE|
y=1|GRAY|dashed
```

*(Narrow $\mathcal{N}(0, 0.25^2)$ in orange peaks near $1.60 > 1$, yet its total area is still $1$, just like $\mathcal{N}(0, 1)$ in blue.)*

---

## 2. Definition & validity rules

A function $f_X : \mathbb{R} \to [0, \infty)$ is the PDF of $X$ if for every interval $[a, b]$:

$$
\boxed{P(a \le X \le b) = \int_{a}^{b} f_X(x)\,dx}
$$

A function $f_X$ is a valid PDF if and only if:
1. **Non-negativity:** $f_X(x) \ge 0$ for all $x \in \mathbb{R}$ *(no upper bound of $1$)*.
2. **Normalization:** $\int_{-\infty}^{\infty} f_X(x)\,dx = 1$.

### Why $P(X = c) = 0$
At a single point $c$, the interval has zero width: $P(X = c) = \int_c^c f_X(x)\,dx = 0$. Therefore endpoints don't matter ($P(a < X < b) = P(a \le X \le b)$), though $P(X = c) = 0$ does **not** mean $c$ is impossible.

---

## 3. Links to CDF, expectation, and transformations

- **CDF & derivative:** $F_X(x) = \int_{-\infty}^x f_X(t)\,dt$, and $f_X(x) = F_X'(x)$ where differentiable (the [[Fundamental theorem of calculus]]).
- **[[Expected value]] & [[Law of the Unconscious Statistician (LOTUS)|LOTUS]]:**
  $$
  E[X] = \int_{-\infty}^{\infty} x\,f_X(x)\,dx, \qquad E[g(X)] = \int_{-\infty}^{\infty} g(x)\,f_X(x)\,dx
  $$
- **Transforming $Y = g(X)$:** Because $f_X$ is density per unit length, coordinate changes require a [[Jacobian transformation]] ($f_Y(y) = f_X(g^{-1}(y))\left|\frac{dx}{dy}\right|$).
- **Joint & conditional PDFs:** $f_X(x) = \int f_{X,Y}(x, y)\,dy$, $f_{X\mid Y}(x\mid y) = \frac{f_{X,Y}(x, y)}{f_Y(y)}$, and [[Independence]] means $f_{X,Y}(x, y) = f_X(x)\,f_Y(y)$.

---

## 4. Canonical example: finding a normalizing constant

Suppose $f_X(x) = c\,e^{-2x}$ for $x \ge 0$ (and $0$ for $x < 0$). Find $c$ and $P(X > 1)$:

$$
\int_{0}^{\infty} c\,e^{-2x}\,dx = c\left[-\frac{e^{-2x}}{2}\right]_{0}^{\infty} = \frac{c}{2} = 1 \implies \boxed{c = 2}
$$

Then $P(X > 1) = \int_1^{\infty} 2e^{-2x}\,dx = \left[-e^{-2x}\right]_1^{\infty} = e^{-2} \approx 0.1353$.

> [!example]- Additional comparison: PMF vs. PDF
> | Feature | PMF $p_X(x)$ | PDF $f_X(x)$ |
> | :--- | :--- | :--- |
> | **Allowed range** | $0 \le p_X(x) \le 1$ | $f_X(x) \ge 0$ (can exceed $1$) |
> | **Total sum / area** | $\sum_x p_X(x) = 1$ | $\int_{-\infty}^{\infty} f_X(x)\,dx = 1$ |
> | **Point $P(X=c)$** | $p_X(c)$ (can be $> 0$) | Always $0$ |
> | **Change of variable** | Relabel / sum directly | Needs [[Jacobian transformation]] |

---

## 5. Common mistakes

- **Thinking $f_X(x) \le 1$:** Any narrow continuous distribution (width $< 1$) must exceed $1$ somewhere so total area stays $1$.
- **Treating $f_X(x)$ as $P(X = x)$:** Plugging a point into $f_X$ gives a density, not a probability; always integrate over an interval.
- **Transforming $Y = g(X)$ without a [[Jacobian transformation]]:** Writing $f_X(g^{-1}(y))$ without $\left|\frac{dx}{dy}\right|$ breaks normalization.
- **Forgetting support bounds:** Leaving out $x \ge 0$ when integrating $2e^{-2x}$ makes $\int_{-\infty}^{\infty} 2e^{-2x}\,dx$ diverge.

## Related notes

- [[Probability Mass Function (PMF)]] — discrete counterpart where point heights equal actual probabilities.
- [[Expected value]] — defines $E[X] = \int x\,f_X(x)\,dx$ using the PDF.
- [[Law of the Unconscious Statistician (LOTUS)]] — computes $E[g(X)]$ directly from $f_X(x)$ without transforming the PDF.
- [[Jacobian transformation]] — finds the new PDF $f_Y(y)$ when $Y = g(X)$ stretches or compresses space.
- [[Even and odd functions]] — parity shortcuts for symmetric PDFs like $\mathcal{N}(0, 1)$.
- [[Fundamental theorem of calculus]] — why the PDF is the derivative of the CDF and why $P(a \le X \le b) = F_X(b) - F_X(a)$.
- [[General normal distribution PDF]] — derives the normalizing constant and the general $\mathcal{N}(\mu,\sigma^2)$ density.
- [[Rayleigh distribution]] — shows how a radial density arises from a two-dimensional Gaussian and circular-ring area.
- [[Independence]] & [[Conditional probability]] — govern joint factorization and conditional PDFs.

- [[Exponential distribution]] — applies density and area to waiting times.
