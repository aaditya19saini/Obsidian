# Delta Method

The **Delta Method** approximates the [[Expected value|mean]] and [[Variance and Covariance|variance]] of a smooth function $g(X)$ when $X$ is tightly clustered around its mean $\mu = E[X]$. Instead of computing an ugly integral or [[Jacobian transformation]], it replaces the curved function $g(x)$ with its **tangent line** at $\mu$.

---

## 1. Concrete toy example

Suppose a measurement $X$ has mean $\mu = 4$ and small variance $\operatorname{Var}(X) = 0.01$ (so standard deviation $\sigma = 0.1$). What is $\operatorname{Var}(\sqrt{X})$?

1. Near $x = 4$, the curve $g(x) = \sqrt{x}$ has slope $g'(4) = \frac{1}{2\sqrt{4}} = \frac{1}{4}$.
2. Locally, $g(X)$ behaves like a line of slope $\frac{1}{4}$:
   $$
   \sqrt{X} \approx \sqrt{4} + \frac{1}{4}(X - 4)
   $$
3. Shifting by a constant doesn't change variance, and scaling by $a$ scales variance by $a^2$:
   $$
   \operatorname{Var}(\sqrt{X}) \approx \left(\frac{1}{4}\right)^2 \operatorname{Var}(X) = \frac{1}{16}(0.01) = 0.000625
   $$

---

## 2. General formula

If $X$ has mean $\mu = E[X]$, small variance $\operatorname{Var}(X)$, and $g$ is differentiable at $\mu$ with $g'(\mu) \neq 0$:

$$
\boxed{E[g(X)] \approx g(\mu)} \qquad \text{and} \qquad \boxed{\operatorname{Var}\bigl(g(X)\bigr) \approx \bigl(g'(\mu)\bigr)^2 \operatorname{Var}(X)}
$$

| Symbol | Meaning |
| :--- | :--- |
| $\mu = E[X]$ | center point where the tangent line is built |
| $g'(\mu)$ | slope of $g$ at $\mu$ (stretches or shrinks deviations $X - \mu$) |
| $\bigl(g'(\mu)\bigr)^2$ | squared slope, because $\operatorname{Var}(aX + b) = a^2\operatorname{Var}(X)$ |

> [!proof]- Derivation (1st-order Taylor expansion)
> **Key strategic move:** Expand $g(X)$ around $\mu$ with a first-order [[Taylor series]]:
> $$
> g(X) \approx g(\mu) + g'(\mu)(X - \mu)
> $$
> Take expectation (using $E[X - \mu] = 0$):
> $$
> E[g(X)] \approx g(\mu)
> $$
> Take variance (using $\operatorname{Var}(c + aX) = a^2\operatorname{Var}(X)$):
> $$
> \operatorname{Var}\bigl(g(X)\bigr) \approx \operatorname{Var}\bigl(g(\mu) + g'(\mu)(X - \mu)\bigr) = \bigl(g'(\mu)\bigr)^2\operatorname{Var}(X)
> $$

*(In statistics, the same idea gives the asymptotic distribution of $g(\hat{\theta}_n)$: if $\sqrt{n}(\hat{\theta}_n - \theta) \xrightarrow{d} \mathcal{N}(0, \sigma^2)$, then $\sqrt{n}\bigl(g(\hat{\theta}_n) - g(\theta)\bigr) \xrightarrow{d} \mathcal{N}\bigl(0,\, [g'(\theta)]^2\sigma^2\bigr)$.)*

---

## 3. Common mistakes

- **Using the Delta Method when $\operatorname{Var}(X)$ is large:** A tangent line only matches $g(x)$ close to $\mu$; if $X$ spreads far into curved regions, the approximation breaks down.
- **Forgetting to square $g'(\mu)$:** Standard deviation scales by $|g'(\mu)|$, while **variance** scales by $\bigl(g'(\mu)\bigr)^2$.
- **Applying first-order Delta Method when $g'(\mu) = 0$:** For example, $g(x) = x^2$ at $\mu = 0$ gives $g'(0) = 0$, predicting $\operatorname{Var}(X^2) \approx 0$ even though $\operatorname{Var}(X^2) > 0$.

## Related notes

- [[Taylor series]] — provides the linear approximation $g(x) \approx g(\mu) + g'(\mu)(x - \mu)$.
- [[Variance and Covariance]] — supplies $\operatorname{Var}(aX + b) = a^2\operatorname{Var}(X)$ used in the derivation.
- [[Law of the Unconscious Statistician (LOTUS)]] — computes exact $E[g(X)]$ and $\operatorname{Var}(g(X))$ via integrals/sums when a local approximation isn't accurate enough.
