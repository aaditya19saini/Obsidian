# Law of the Unconscious Statistician (LOTUS)

The **Law of the Unconscious Statistician (LOTUS)** says that to compute the [[Expected value|expected value]] of a transformed random variable $Y = g(X)$, you **do not** need to find the distribution ([[Probability Mass Function (PMF)|PMF]] or [[Probability Density Function (PDF)|PDF]]) of $Y$ first. You can compute $E[g(X)]$ directly by weighting $g(x)$ with $X$'s own probabilities or density.

![[lotus_two_paths.svg]]

## Why it has such a strange name

When computing $E[X^2]$, almost everyone instinctively writes $\int_{-\infty}^{\infty} x^2 f_X(x)\,dx$ or $\sum_x x^2 P(X=x)$.

Strictly speaking, however, **definitionally**, the expectation of a random variable $Y = g(X)$ uses $Y$'s own distribution:

$$
E[Y] = \sum_y y\,P(Y = y) \qquad \text{or} \qquad E[Y] = \int_{-\infty}^{\infty} y\,f_Y(y)\,dy
$$

Replacing $y\,f_Y(y)\,dy$ with $g(x)\,f_X(x)\,dx$ without first deriving $f_Y(y)$ is **not** a definition—it is a theorem. The name "Law of the Unconscious Statistician" is a lighthearted jab at using this shortcut "unconsciously" as if it were the definition itself.

---

## Formulas

### 1. Discrete random variable

If $X$ is discrete with PMF $P(X = x)$ and $g$ is any real-valued function:

$$
E[g(X)] = \sum_{x} g(x)\,P(X = x)
$$

*(provided the sum converges absolutely: $\sum_{x} |g(x)|\,P(X = x) < \infty$).*

### 2. Continuous random variable

If $X$ is continuous with PDF $f_X(x)$:

$$
E[g(X)] = \int_{-\infty}^{\infty} g(x)\,f_X(x)\,dx
$$

*(provided the integral converges absolutely: $\int_{-\infty}^{\infty} |g(x)|\,f_X(x)\,dx < \infty$).*

### 3. Multivariate (joint) version

For two random variables $(X, Y)$ with joint PMF $P(X=x, Y=y)$ or joint PDF $f_{X,Y}(x, y)$:

$$
E[g(X, Y)] = \sum_{x}\sum_{y} g(x, y)\,P(X = x, Y = y)
\qquad \text{or} \qquad
E[g(X, Y)] = \int_{-\infty}^{\infty}\int_{-\infty}^{\infty} g(x, y)\,f_{X,Y}(x, y)\,dx\,dy
$$

The same pattern extends to any $n$-dimensional random vector $X = (X_1, \dots, X_n)$. This multivariate form is why you can compute $E[X + Y]$ and $E[XY]$ (used in [[Variance and Covariance]]) directly from the joint distribution without ever finding the distribution of $X + Y$ or $XY$.

---

## Visual intuition

Consider $Z \sim \mathcal{N}(0, 1)$ and the transformation $g(z) = z^2$:
- **Blue:** the original density $f_Z(z) = \frac{1}{\sqrt{2\pi}}e^{-z^2/2}$
- **Orange (dashed):** the function $g(z) = z^2$
- **Green:** the LOTUS integrand $g(z)\,f_Z(z) = z^2 \frac{1}{\sqrt{2\pi}}e^{-z^2/2}$, whose total area equals $E[Z^2] = 1$
- **Red vs. Purple points:** $g(E[Z]) = 0^2 = 0$ (red) vs. $E[g(Z)] = E[Z^2] = 1$ (purple)—showing why $E[g(Z)] \neq g(E[Z])$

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

---

## Why LOTUS works

### Discrete proof (regrouping the sum)

Let $Y = g(X)$. Multiple $x$ values can map to the same $y$, so the event $\{Y = y\}$ is simply the union of all $\{X = x\}$ such that $g(x) = y$:

$$
P(Y = y) = \sum_{x:\, g(x) = y} P(X = x)
$$

Plug this into the definition of $E[Y]$:

$$
\begin{aligned}
E[Y] &= \sum_{y} y\,P(Y = y) \\
&= \sum_{y} y \sum_{x:\, g(x) = y} P(X = x) \\
&= \sum_{y} \sum_{x:\, g(x) = y} g(x)\,P(X = x) && \text{(since } y = g(x) \text{ on each term)} \\
&= \sum_{x} g(x)\,P(X = x) && \text{(every } x \text{ belongs to exactly one } y \text{-group)}
\end{aligned}
$$

Each $x$ value carries its probability weight $P(X = x)$ along with it, so grouping terms by $y$ first or summing directly over $x$ gives the exact same total.

### Continuous intuition (connection to the [[Jacobian transformation]])

Suppose $Y = g(X)$ is smooth and strictly monotonic with inverse $x = g^{-1}(y)$. By the 1D [[Jacobian transformation]], probability mass in a small interval is conserved:

$$
f_Y(y)\,dy = f_X(x)\,dx
$$

Substituting $y = g(x)$ and $f_Y(y)\,dy = f_X(x)\,dx$ into the definition of $E[Y]$ cancels the Jacobian factor:

$$
E[Y] = \int y\,f_Y(y)\,dy = \int g(x)\,f_X(x)\,dx
$$

Even when $g$ is **not** one-to-one (such as $Y = X^2$, an [[Even and odd functions|even function]] where both $+\sqrt{y}$ and $-\sqrt{y}$ map to $y$), the PDF $f_Y(y)$ sums $\frac{f_X(x)}{|g'(x)|}$ over all preimages $x \in g^{-1}(y)$, and integrating over $y$ reassembles the full $x$-integral $\int g(x)\,f_X(x)\,dx$.

---

## Worked examples

### Example 1: Discrete non-monotonic function (fair die)

Roll a fair six-sided die, so $X \in \{1, 2, 3, 4, 5, 6\}$ with $P(X = x) = \frac{1}{6}$ for each face. Find $E[Y]$ where $Y = (X - 3)^2$.

- **Method A (By definition — find $Y$'s PMF first):**
  Map each face to $y = (x - 3)^2$:
  - $y = 0$: occurs only for $x = 3 \implies P(Y = 0) = \frac{1}{6}$
  - $y = 1$: occurs for $x \in \{2, 4\} \implies P(Y = 1) = \frac{2}{6}$
  - $y = 4$: occurs for $x \in \{1, 5\} \implies P(Y = 4) = \frac{2}{6}$
  - $y = 9$: occurs only for $x = 6 \implies P(Y = 9) = \frac{1}{6}$

  Then:
  $$
  E[Y] = 0\cdot\frac{1}{6} + 1\cdot\frac{2}{6} + 4\cdot\frac{2}{6} + 9\cdot\frac{1}{6} = \frac{19}{6}
  $$

- **Method B (Via LOTUS — direct):**
  $$
  E[(X - 3)^2] = \sum_{x=1}^{6} (x - 3)^2 \cdot \frac{1}{6} = \frac{4 + 1 + 0 + 1 + 4 + 9}{6} = \frac{19}{6}
  $$

Both give $\frac{19}{6}$, and LOTUS skips grouping the preimages.

### Example 2: Continuous non-monotonic function ($U \sim \operatorname{Uniform}(-1, 1)$)

Let $U \sim \operatorname{Uniform}(-1, 1)$, so $f_U(u) = \frac{1}{2}$ for $u \in [-1, 1]$ (and $0$ elsewhere). Find $E[U^2]$ and $\operatorname{Var}(U)$.

- **Via LOTUS (2 lines):**
  $$
  E[U^2] = \int_{-1}^{1} u^2 \cdot \frac{1}{2}\,du = \frac{1}{2}\left[\frac{u^3}{3}\right]_{-1}^{1} = \frac{1}{3}
  $$
  Since $E[U] = 0$ by [[Even and odd functions|odd symmetry]], $\operatorname{Var}(U) = E[U^2] - (E[U])^2 = \frac{1}{3}$.

- **Checking the hard way (via [[Jacobian transformation]]):**
  For $Y = U^2$ on $y \in (0, 1)$, there are two preimages $u = \pm\sqrt{y}$ with $|g'(u)| = 2|u| = 2\sqrt{y}$, so:
  $$
  f_Y(y) = \frac{f_U(\sqrt{y}) + f_U(-\sqrt{y})}{2\sqrt{y}} = \frac{\frac{1}{2} + \frac{1}{2}}{2\sqrt{y}} = \frac{1}{2\sqrt{y}}, \qquad 0 < y < 1
  $$
  Integrating $y\,f_Y(y)$ gives the same result with much more algebra:
  $$
  E[Y] = \int_{0}^{1} y \cdot \frac{1}{2\sqrt{y}}\,dy = \frac{1}{2}\int_{0}^{1} y^{1/2}\,dy = \frac{1}{2}\left[\frac{2}{3}y^{3/2}\right]_{0}^{1} = \frac{1}{3}
  $$

### Example 3: Everyday formulas powered by LOTUS

Almost every named summary of a distribution is an application of LOTUS:
- **Higher moments & variance:** $\operatorname{Var}(X) = E\bigl[(X - \mu)^2\bigr] = E[X^2] - (E[X])^2$ uses $g(x) = (x - \mu)^2$ and $g(x) = x^2$.
- **Moment generating function (MGF):** $M_X(t) = E[e^{tX}] = \int_{-\infty}^{\infty} e^{tx} f_X(x)\,dx$ uses $g(x) = e^{tx}$ (often expanded via a [[Taylor series]]).
- **Linearity of expectation:** $E[aX + bY] = \iint (ax + by)\,f_{X,Y}(x,y)\,dx\,dy = a\,E[X] + b\,E[Y]$ follows immediately from 2D LOTUS and integral/sum linearity—without requiring [[Independence]].

---

## Common mistakes

- **Confusing $E[g(X)]$ with $g(E[X])$:**
  LOTUS puts $g(x)$ **inside** the sum or integral; it does **not** let you pull $g$ outside $E[\cdot]$. For example, if $Z \sim \mathcal{N}(0,1)$, then $E[Z^2] = 1$ while $(E[Z])^2 = 0$. In general, $E[g(X)] = g(E[X])$ holds reliably only for linear/affine $g(x) = ax + b$.
- **Thinking LOTUS gives you the distribution of $g(X)$:**
  LOTUS gives only the **mean** $E[g(X)]$ (one number). If you need probabilities like $P(g(X) > 2)$ or the PDF $f_Y(y)$, you still need PMF grouping, the CDF method, or a [[Jacobian transformation]].
- **Putting $g(x)$ inside $f_X(\cdot)$:**
  Write $\int g(x)\,f_X(x)\,dx$, **not** $\int x\,f_X(g(x))\,dx$. You transform the *value* $x \mapsto g(x)$, while keeping the probability *weight* $f_X(x)\,dx$ of the original $x$.
- **Forgetting support limits or absolute convergence:**
  Always integrate or sum only over the support where $f_X(x) > 0$ or $P(X=x) > 0$ (e.g., $[-1, 1]$ for $\operatorname{Uniform}(-1, 1)$). And if $\int |g(x)|\,f_X(x)\,dx = \infty$, $E[g(X)]$ does not exist (as happens for $E[X]$ and $E[X^2]$ of a Cauchy distribution).

---

## Summary

- **What LOTUS says:** $E[g(X)] = \sum_x g(x)\,P(X=x)$ (discrete) and $E[g(X)] = \int_{-\infty}^{\infty} g(x)\,f_X(x)\,dx$ (continuous), provided the sum/integral converges absolutely.
- **Why it matters:** You can compute moments ($E[X^2]$, $\operatorname{Var}(X)$), MGFs ($E[e^{tX}]$), and covariances ($E[XY]$) straight from $X$'s distribution without deriving the distribution of $g(X)$.

---

## Related notes

- [[Probability Mass Function (PMF)]] — defines $P(X=x)$ used directly in discrete LOTUS sums.
- [[Probability Density Function (PDF)]] — defines $f_X(x)$ used directly in continuous LOTUS integrals.
- [[Expected value]] — definition of $E[X]$, notation guide, and linearity of expectation.
- [[Jacobian transformation]] — derives the full PDF $f_Y(y)$ of $Y = g(X)$ when you need more than just its mean.
- [[Variance and Covariance]] — uses $E[X^2]$ and $E[XY]$ via 1D and 2D LOTUS.
- [[Even and odd functions]] — symmetry shortcuts for LOTUS integrals like $\int_{-\infty}^{\infty} z^3 f_Z(z)\,dz = 0$.
- [[Independence]] — when $X$ and $Y$ are independent, 2D LOTUS factors $E[g(X)h(Y)] = E[g(X)]\,E[h(Y)]$.
- [[Binomial probability]] — discrete PMF where LOTUS computes $E[X^2]$ to get $\operatorname{Var}(X) = np(1-p)$.
- [[Taylor series]] — expanding $g(x)$ around $\mu$ inside LOTUS gives moment approximations (the delta method) and MGFs.
- [[St. Petersburg Paradox]] — dramatic example where LOTUS gives $E[2^N] = \infty \neq 2^{E[N]} = 4$, while $E[\ln(2^N)] = \ln 4$.
