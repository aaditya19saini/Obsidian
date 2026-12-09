# Jacobian Transformation

A Jacobian transformation (change of variables) tells you how a continuous [[Probability Density Function (PDF)|probability density function (PDF)]] changes when you transform random variables into new coordinates. Unlike discrete distributions such as [[Binomial probability]] (described by a [[Probability Mass Function (PMF)|PMF]])—where probabilities of individual outcomes simply carry over when relabeled—continuous probability measures density per unit length, area, or volume, so stretching or compressing space changes the density.

## Why the Jacobian is needed

For a continuous random variable $X$, probability is the area (or volume) under the density curve: $P(X \in dx) = f_X(x)\,dx$. If $Y = g(X)$ is a smooth, invertible transformation with inverse $X = g^{-1}(Y)$, probability mass must be conserved in each small region:

$$
f_Y(y)\,dy = f_X(x)\,dx
$$

When $g$ stretches a small region by a factor $c$, the density $f_Y$ must shrink by $\frac{1}{c}$ so that the total integral over all outcomes stays $1$. Locally, $g$ behaves like its first-order linear approximation (see [[Taylor series]]):

$$
g(x + \Delta x) \approx g(x) + J_g(x)\,\Delta x
$$

The determinant $|\det J_g(x)|$ measures that local volume scaling factor.

![[jacobian_gaussian_scaling.svg]]

## General formula

### 1D monotonic transformation

If $Y = g(X)$ is differentiable and strictly monotonic with inverse $x = g^{-1}(y)$:

$$
f_Y(y) = f_X\!\left(g^{-1}(y)\right)\left|\frac{dx}{dy}\right| = \frac{f_X(x)}{\left|g'(x)\right|} \Bigg|_{x = g^{-1}(y)}
$$

### Multivariate ($n$-dimensional) transformation

If $X \in \mathbb{R}^n$ has joint PDF $f_X(x)$ and $Y = g(X)$ is a smooth bijection with inverse $x = g^{-1}(y)$:

$$
f_Y(y) = f_X\!\left(g^{-1}(y)\right)\left|\det J_{g^{-1}}(y)\right|
$$

where $J_{g^{-1}}(y)$ is the $n \times n$ Jacobian matrix of the inverse map:

$$
\left(J_{g^{-1}}(y)\right)_{ij} = \frac{\partial (g^{-1})_i(y)}{\partial y_j}
$$

Equivalently, by the inverse function theorem, $\left|\det J_{g^{-1}}(y)\right| = \frac{1}{\left|\det J_g(x)\right|}$ evaluated at $x = g^{-1}(y)$.

## Applications to the Normal (Gaussian) distribution

### 1. 1D affine scaling: $\mathcal{N}(0,1) \to \mathcal{N}(\mu, \sigma^2)$

Start with a standard normal $Z \sim \mathcal{N}(0,1)$, which has PDF:

$$
f_Z(z) = \frac{1}{\sqrt{2\pi}}e^{-z^2/2}
$$

Define $X = g(Z) = \mu + \sigma Z$ with $\sigma > 0$. The inverse is $z = g^{-1}(x) = \frac{x - \mu}{\sigma}$, so the 1D Jacobian factor is:

$$
\left|\frac{dz}{dx}\right| = \frac{1}{\sigma}
$$

Applying the change-of-variables formula gives the general Normal PDF:

$$
f_X(x) = f_Z\!\left(\frac{x-\mu}{\sigma}\right)\cdot\frac{1}{\sigma} = \frac{1}{\sqrt{2\pi}\,\sigma}\exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right)
$$

The $\frac{1}{\sigma}$ factor in front of the Gaussian PDF is directly the Jacobian of stretching standard normal space by $\sigma$.

### 2. Multivariate Normal: $\mathcal{N}(0, I_n) \to \mathcal{N}(\mu, \Sigma)$

Let $Z = (Z_1, \dots, Z_n)^\top$ consist of $n$ independent standard normal variables (see [[Independence]]). Because their joint density factors into the product of marginals:

$$
f_Z(z) = \prod_{i=1}^{n} \frac{1}{\sqrt{2\pi}}e^{-z_i^2/2} = (2\pi)^{-n/2}\exp\!\left(-\frac{1}{2}z^\top z\right)
$$

Now transform via $X = \mu + AZ$ where $A$ is an invertible $n \times n$ matrix, producing covariance $\Sigma = AA^\top$. The inverse map is $z = A^{-1}(x - \mu)$, whose Jacobian matrix is constant: $J_{x \mapsto z} = A^{-1}$. Its determinant magnitude is:

$$
\left|\det(A^{-1})\right| = \frac{1}{|\det A|} = \frac{1}{\sqrt{\det(AA^\top)}} = (\det \Sigma)^{-1/2}
$$

Substituting into the multivariate formula yields the multivariate Gaussian PDF:

$$
f_X(x) = \frac{1}{(2\pi)^{n/2}(\det \Sigma)^{1/2}}\exp\!\left(-\frac{1}{2}(x-\mu)^\top\Sigma^{-1}(x-\mu)\right)
$$

### 3. Polar coordinates and Box–Muller (2D non-linear example)

Let $X$ and $Y$ be independent $\mathcal{N}(0,1)$ random variables, so by [[Independence]]:

$$
f_{X,Y}(x,y) = \frac{1}{2\pi}\exp\!\left(-\frac{x^2+y^2}{2}\right)
$$

Transform to polar coordinates $(R, \Theta)$ via $x = r\cos\theta$, $y = r\sin\theta$ for $r > 0$ and $\theta \in [0, 2\pi)$. Computing the forward Jacobian from $(r, \theta)$ to $(x, y)$:

$$
\det J_{(r,\theta)\mapsto(x,y)} = \det\begin{pmatrix}
\frac{\partial x}{\partial r} & \frac{\partial x}{\partial \theta} \\
\frac{\partial y}{\partial r} & \frac{\partial y}{\partial \theta}
\end{pmatrix}
= \det\begin{pmatrix}
\cos\theta & -r\sin\theta \\
\sin\theta & r\cos\theta
\end{pmatrix}
= r(\cos^2\theta + \sin^2\theta) = r
$$

Since $f_{R,\Theta}(r,\theta) = f_{X,Y}(r\cos\theta, r\sin\theta)\left|\det J_{(r,\theta)\mapsto(x,y)}\right|$:

$$
f_{R,\Theta}(r,\theta) = \frac{1}{2\pi}\,r\,e^{-r^2/2}
$$

Because this joint density factors cleanly into $\frac{1}{2\pi}$ (on $[0,2\pi)$) times $re^{-r^2/2}$ (on $(0,\infty)$), $R$ and $\Theta$ are also independent: $\Theta \sim \operatorname{Uniform}(0, 2\pi)$ and $R$ has a Rayleigh distribution (equivalently $R^2 = X^2 + Y^2 \sim \operatorname{Exp}(1/2) = \chi_2^2$). Notice how the Jacobian factor $r$ is essential to get the right radial distribution.

### 4. Log-Normal distribution (1D non-linear example)

If $X \sim \mathcal{N}(\mu, \sigma^2)$ and $Y = e^X$ ($y > 0$), then $x = \ln y$ and $\left|\frac{dx}{dy}\right| = \frac{1}{y}$, giving:

$$
f_Y(y) = \frac{1}{y\sigma\sqrt{2\pi}}\exp\!\left(-\frac{(\ln y - \mu)^2}{2\sigma^2}\right),\qquad y > 0
$$

## Common mistakes

- **Forgetting the absolute value:** Density scaling uses $|\det J|$, never a signed determinant (densities cannot be negative).
- **Inverted direction:** Using $|\det J_g|$ instead of $|\det J_{g^{-1}}| = \frac{1}{|\det J_g|}$ when writing $f_Y(y) = f_X(g^{-1}(y))\left|\det J_{g^{-1}}(y)\right|$. Always double-check with $f_Y(y)\,dy = f_X(x)\,dx$.
- **Non-monotonic maps:** When $g$ is not one-to-one (for example $Y = Z^2$, an even function—see [[Even and odd functions]]—where both $+\sqrt{y}$ and $-\sqrt{y}$ map to $y$), you must sum contributions across all preimages: $f_Y(y) = \sum_{x \in g^{-1}(y)} \frac{f_X(x)}{|g'(x)|}$.
- **Ignoring support boundaries:** Always track the valid domain of $y$ (e.g., $y > 0$ for $Y = e^X$ or $r > 0$ in polar coordinates).

## Related notes

- [[Probability Density Function (PDF)]] — explains why PDFs measure density per unit length and require Jacobians under transformation.
- [[Probability Mass Function (PMF)]] — discrete counterpart where point masses carry over without a Jacobian factor.
- [[Independence]] — joint densities of independent continuous variables factor into products, as used in multivariate Gaussian and Box–Muller transforms.
- [[Conditional probability]] — conditioning continuous variables uses joint and marginal densities, which transform via Jacobians under reparameterization.
- [[Taylor series]] — the Jacobian matrix is the multivariate first-order linear term of a smooth map.
- [[Expected value]] — defines expectation and variance using moments like $E(Z^2)$.
- [[Law of the Unconscious Statistician (LOTUS)]] — computes $E[g(X)]$ directly from $f_X(x)$ without needing the Jacobian-transformed PDF.
- [[Binomial probability]] — discrete comparison where outcome probabilities map directly without a Jacobian volume factor.
