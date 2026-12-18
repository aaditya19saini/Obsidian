# Jacobian Transformation

A **Jacobian transformation** (change of variables) tells you how a continuous [[Probability Density Function (PDF)|probability density function (PDF)]] changes when you transform random variables into new coordinates.

## 1. Intuition: stretching space dilutes density

For a discrete [[Probability Mass Function (PMF)|PMF]], probabilities just move with the outcome ($P(Y = 2x) = P(X = x)$). For a continuous PDF, probability is **area** ($\text{height} \times \text{width}$).

If $Y = 2X$ stretches every interval to **twice its width**, the density height must **shrink by $\frac{1}{2}$** so total probability stays $1$:

$$
f_Y(y)\,dy = f_X(x)\,dx \implies f_Y(y) = f_X(x)\left|\frac{dx}{dy}\right|
$$

![[jacobian_gaussian_scaling.svg]]

---

## 2. General formulas

### 1D strictly monotonic transformation

If $Y = g(X)$ is differentiable and strictly monotonic with inverse $x = g^{-1}(y)$:

$$
\boxed{f_Y(y) = f_X\!\left(g^{-1}(y)\right)\left|\frac{dx}{dy}\right| = \frac{f_X(x)}{|g'(x)|}\Bigg|_{x=g^{-1}(y)}}
$$

### Multivariate ($n$-dimensional) transformation

If $X \in \mathbb{R}^n$ has joint PDF $f_X(x)$ and $Y = g(X)$ is a smooth bijection with inverse $x = g^{-1}(y)$:

$$
\boxed{f_Y(y) = f_X\!\left(g^{-1}(y)\right)\left|\det J_{g^{-1}}(y)\right|}
$$

| Symbol | Meaning |
| :--- | :--- |
| $g^{-1}(y)$ | maps new coordinate $y$ back to original $x$ |
| $J_{g^{-1}}(y)$ | $n \times n$ matrix of partial derivatives $\frac{\partial (g^{-1})_i}{\partial y_j}$ |
| $\lvert\det J_{g^{-1}}(y)\rvert$ | local volume ratio $\frac{dx}{dy}$ (equals $1 / |\det J_g(x)|$) |

---

## 3. Canonical example: $\mathcal{N}(0,1) \to \mathcal{N}(\mu, \sigma^2)$

Let $Z \sim \mathcal{N}(0, 1)$ with $f_Z(z) = \frac{1}{\sqrt{2\pi}}e^{-z^2/2}$, and define $X = \mu + \sigma Z$ ($\sigma > 0$).

1. Invert: $z = \frac{x - \mu}{\sigma}$.
2. Compute the 1D Jacobian: $\left|\frac{dz}{dx}\right| = \frac{1}{\sigma}$.
3. Multiply $f_Z(z)$ by the Jacobian:
   $$
   \boxed{f_X(x) = \frac{1}{\sqrt{2\pi}\,\sigma}\exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)}
   $$

The $\frac{1}{\sigma}$ in front of the Normal PDF is literally the Jacobian of stretching standard normal space by $\sigma$.

> [!example]- Additional examples: Multivariate Normal & Log-Normal
> **1. Multivariate Normal ($X = \mu + AZ$, $Z \sim \mathcal{N}(0, I_n)$, $\Sigma = AA^\top$):**
> Here $z = A^{-1}(x-\mu)$ and $|\det(A^{-1})| = \frac{1}{|\det A|} = (\det\Sigma)^{-1/2}$, yielding:
> $$
> f_X(x) = \frac{1}{(2\pi)^{n/2}(\det \Sigma)^{1/2}}\exp\!\left(-\frac{1}{2}(x-\mu)^\top\Sigma^{-1}(x-\mu)\right)
> $$
>
> **2. Log-Normal ($Y = e^X$, $X \sim \mathcal{N}(\mu, \sigma^2)$, $y > 0$):**
> Here $x = \ln y$ and $\left|\frac{dx}{dy}\right| = \frac{1}{y}$, yielding:
> $$
> f_Y(y) = \frac{1}{y\sigma\sqrt{2\pi}}\exp\!\left(-\frac{(\ln y - \mu)^2}{2\sigma^2}\right), \qquad y > 0
> $$

---

## 4. Common mistakes

- **Forgetting the absolute value:** Always use $|\det J|$, never a signed determinant (densities cannot be negative).
- **Inverting the Jacobian direction:** Writing $|\det J_g|$ instead of $|\det J_{g^{-1}}| = 1/|\det J_g|$. Sanity-check with $f_Y(y)\,dy = f_X(x)\,dx$.
- **Non-monotonic maps ($Y = Z^2$):** When multiple $x$ values map to one $y$ (e.g., $\pm\sqrt{y}$; see [[Even and odd functions]]), sum $\frac{f_X(x)}{|g'(x)|}$ over every preimage.
- **Dropping the new support:** Always track the valid range of $y$ (e.g., $y > 0$ for $Y = e^X$).

## Related notes

- [[Probability Density Function (PDF)]] — explains why PDFs measure density per unit length and require Jacobians under coordinate changes.
- [[General normal distribution PDF]] — applies the one-dimensional Jacobian rule to rescale a standard normal into $\mathcal{N}(\mu,\sigma^2)$.
- [[Box-Muller transform]] — 2D polar Jacobian example turning uniform random variables into independent Gaussians.
- [[Probability Mass Function (PMF)]] — discrete counterpart where point masses carry over without a Jacobian factor.
- [[Law of the Unconscious Statistician (LOTUS)]] — computes $E[g(X)]$ directly from $f_X(x)$ without finding the transformed PDF.
- [[Taylor series]] — the Jacobian matrix is the multivariate first-order linear approximation of a smooth map.
- [[u-substitution]] — the 1D rule $f_Y(y) = f_X(x)\left|\frac{dx}{dy}\right|$ is a substitution applied to a density.
- [[Change of variables in multiple integrals]] — the pure-calculus version: $|\det J|$ as an area-scaling factor in double integrals.
- [[Independence]] — joint densities of independent continuous variables factor into products.
