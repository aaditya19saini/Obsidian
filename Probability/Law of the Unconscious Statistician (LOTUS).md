# Law of the Unconscious Statistician (LOTUS)

The **Law of the Unconscious Statistician (LOTUS)** lets you compute $E[g(X)]$ directly from $X$'s own distribution—without first finding the [[Probability Mass Function (PMF)|PMF]] or [[Probability Density Function (PDF)|PDF]] of $Y = g(X)$.

![[lotus_two_paths.svg]]

## 1. Toy example & core intuition

Suppose you roll a fair $4$-sided die ($X \in \{1, 2, 3, 4\}$, each with probability $\frac{1}{4}$) and win $₹g(X) = ₹X^2$:

| Face $x$ | $1$ | $2$ | $3$ | $4$ |
| :--- | :---: | :---: | :---: | :---: |
| Probability $P(X=x)$ | $1/4$ | $1/4$ | $1/4$ | $1/4$ |
| Payout $g(x) = x^2$ | $₹1$ | $₹4$ | $₹9$ | $₹16$ |

You don't need to build a brand-new table for $Y = X^2$. Just multiply each payout $g(x)$ by $X$'s probability:

$$
E[X^2] = 1\cdot\frac{1}{4} + 4\cdot\frac{1}{4} + 9\cdot\frac{1}{4} + 16\cdot\frac{1}{4} = \frac{30}{4} = ₹7.5
$$

### Why the funny name?
By strict definition, $E[Y] = \sum_y y\,P(Y=y)$ uses **$Y$'s** distribution. People write $\sum_x g(x)\,P(X=x)$ "unconsciously" as if it were the definition—when really it is a **theorem** because each $x$ simply carries its probability weight into its $y$-group.

---

## 2. Formulas

- **Discrete:**
  $$
  \boxed{E[g(X)] = \sum_{x} g(x)\,P(X = x)}
  $$
- **Continuous:**
  $$
  \boxed{E[g(X)] = \int_{-\infty}^{\infty} g(x)\,f_X(x)\,dx}
  $$
- **Joint (two variables):** $E[g(X, Y)] = \iint g(x, y)\,f_{X,Y}(x, y)\,dx\,dy$ (or double sum), which is how $E[X+Y]$ and $E[XY]$ work in [[Variance and Covariance]].

*(Valid whenever the sum/integral converges absolutely: $\sum |g(x)|P(X=x) < \infty$ or $\int |g(x)|f_X(x)\,dx < \infty$.)*

```desmos-graph
left=-3.5; right=3.5;
top=2.5; bottom=-0.2;
---
y=\frac{1}{\sqrt{2\pi}}e^{-\frac{x^2}{2}}|BLUE|
y=x^2|ORANGE|dashed
y=x^2\cdot\frac{1}{\sqrt{2\pi}}e^{-\frac{x^2}{2}}|GREEN|
(0,0)|RED|
(0,1)|PURPLE|
```

For $Z \sim \mathcal{N}(0, 1)$, the **green** area equals $E[Z^2] = 1$ (purple dot), while $(E[Z])^2 = 0^2 = 0$ (red dot)—showing why $E[g(Z)] \neq g(E[Z])$.

---

## 3. Canonical continuous example: $U \sim \operatorname{Uniform}(-1, 1)$

Let $f_U(u) = \frac{1}{2}$ on $[-1, 1]$ (and $0$ elsewhere). Compute $E[U^2]$ directly via LOTUS:

$$
\begin{aligned}
E[U^2] &= \int_{-1}^{1} u^2 \cdot \frac{1}{2}\,du \\
&= \frac{1}{2}\left[\frac{u^3}{3}\right]_{-1}^{1} \\
&= \boxed{\frac{1}{3}}
\end{aligned}
$$

Without LOTUS, you would have to use a 2-to-1 [[Jacobian transformation]] to find $f_Y(y) = \frac{1}{2\sqrt{y}}$ on $(0, 1)$ before integrating $\int_0^1 y\,f_Y(y)\,dy$.

> [!proof]- Why LOTUS works (discrete proof & continuous Jacobian link)
> **Key strategic move:** Group all $x$ values that produce the same $y = g(x)$:
> $$
> E[Y] = \sum_{y} y\,P(Y = y)
> = \sum_{y} y \sum_{x:\,g(x)=y} P(X = x)
> = \sum_{y}\sum_{x:\,g(x)=y} g(x)\,P(X = x)
> = \sum_{x} g(x)\,P(X = x)
> $$
> In the continuous case, the 1D [[Jacobian transformation]] says $f_Y(y)\,dy = f_X(x)\,dx$ (conservation of probability mass), so $\int y\,f_Y(y)\,dy = \int g(x)\,f_X(x)\,dx$.

> [!example]- Additional example: non-monotonic discrete function
> Roll a fair 6-sided die ($P(X=x)=\frac{1}{6}$) and let $Y = (X - 3)^2$:
> - Grouping $Y$ gives $P(Y=0)=\frac{1}{6}$, $P(Y=1)=\frac{2}{6}$, $P(Y=4)=\frac{2}{6}$, $P(Y=9)=\frac{1}{6} \implies E[Y] = \frac{19}{6}$.
> - LOTUS directly: $E[(X-3)^2] = \frac{4+1+0+1+4+9}{6} = \frac{19}{6}$.

---

## 4. Common mistakes

- **Pulling $g$ outside ($E[g(X)] = g(E[X])$):** False for nonlinear $g$—e.g., $E[Z^2] = 1 \neq 0 = (EZ)^2$, and in the [[St. Petersburg Paradox]], $E[2^X] = \infty \neq 2^{E[X]} = 4$.
- **Putting $g(x)$ inside $f_X(\cdot)$:** Write $\int g(x)\,f_X(x)\,dx$, **not** $\int x\,f_X(g(x))\,dx$.
- **Using LOTUS to get $f_Y(y)$:** LOTUS only computes the *average* $E[g(X)]$; to find the full PDF of $Y$, you still need a [[Jacobian transformation]].
- **Ignoring support bounds or divergence:** Always integrate only where $f_X(x) > 0$, and verify $\int |g(x)|f_X(x)\,dx < \infty$.

## Related notes

- [[Expected value]] — defines $E[X]$ and highlights the $E(Z^2)$ vs $(EZ)^2$ distinction.
- [[Probability Mass Function (PMF)]] — supplies $P(X=x)$ for discrete LOTUS sums.
- [[Probability Density Function (PDF)]] — supplies $f_X(x)$ for continuous LOTUS integrals.
- [[Jacobian transformation]] — derives the full PDF $f_Y(y)$ when you need more than the mean.
- [[Variance and Covariance]] — computes $\operatorname{Var}(X) = E[X^2] - (E[X])^2$ and $E[XY]$ using LOTUS.
- [[St. Petersburg Paradox]] — dramatic example where $E[2^X] = \infty$ while $E[\ln(2^X)] = \ln 4$.
- [[Delta method]] — approximates $E[g(X)]$ and $\operatorname{Var}(g(X))$ via a tangent line when LOTUS integrals are intractable.
