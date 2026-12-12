# Expected Value

In probability, **$E$** (also written $\mathbb{E}$) is the **expected value** (or **expectation**) operator—it gives the probability-weighted average (mean) of a random variable.

In the example:

$$
Z \sim N(0,1), \qquad E Z = \frac{1}{\sqrt{2\pi}}\int_{-\infty}^{\infty} z\, e^{-z^2/2}\,dz
$$

$E Z$ is the expected value (mean) of the standard normal random variable $Z$. Because $z\,e^{-z^2/2}$ is an odd function (see [[Even and odd functions]]) and the integral converges absolutely, the positive and negative halves cancel, giving $E Z = 0$.

## Visual intuition (Normal PDF and moment integrands)

The graph below plots:
- **Blue:** the standard normal PDF $\phi(x) = \frac{1}{\sqrt{2\pi}}e^{-x^2/2}$ (even, total area $= 1$)
- **Orange:** $x\,\phi(x)$, the integrand of $E Z$ (odd, net area $= 0$)
- **Green:** $x^2\,\phi(x)$, the integrand of $E(Z^2)$ (even, nonnegative, net area $= 1$)

```desmos-graph
left=-4; right=4;
top=0.45; bottom=-0.3;
---
y=\frac{1}{\sqrt{2\pi}}e^{-\frac{x^2}{2}}|BLUE|
y=x\cdot\frac{1}{\sqrt{2\pi}}e^{-\frac{x^2}{2}}|ORANGE|
y=x^2\cdot\frac{1}{\sqrt{2\pi}}e^{-\frac{x^2}{2}}|GREEN|
```

## Definition

### Discrete random variable
For a discrete random variable $X$ with [[Probability Mass Function (PMF)|PMF]] $P(X = x)$ (such as in [[Binomial probability]]):

$$
E[X] = \sum_{x} x \, P(X = x)
$$

### Continuous random variable
For a continuous random variable $X$ with [[Probability Density Function (PDF)|probability density function]] $f_X(x)$:

$$
E[X] = \int_{-\infty}^{\infty} x \, f_X(x)\,dx
$$

For $Z \sim N(0,1)$, $f_Z(z) = \frac{1}{\sqrt{2\pi}}e^{-z^2/2}$, which directly gives $E Z = \frac{1}{\sqrt{2\pi}}\int_{-\infty}^{\infty} z\,e^{-z^2/2}\,dz = 0$.

## Notation guide (be careful here!)

Probability books and lectures mix several notations for expectation—here is how to read them without getting tripped up:

1. **$E Z$, $E(Z)$, $E[Z]$, and $\mathbb{E}[Z]$ all mean the same thing.**
   - Many textbooks (and Stat 110) omit brackets for a single random variable ($E Z$), just like writing $\sin x$ instead of $\sin(x)$, and use parentheses or brackets for compound expressions like $E(Z^2)$ or $\mathbb{E}[X]$.

2. **Uppercase $E$ vs. lowercase $e$:**
   - **$E$ (or $\mathbb{E}$)** is the **expectation operator** acting on a random variable.
   - **$e$** is **Euler's number** ($\approx 2.71828$), the base of the exponential $e^{-z^2/2}$ inside the Gaussian PDF. Both appear in the same formula, so keep their cases distinct.

3. **$E(Z^2)$ vs. $(EZ)^2$ — never drop parentheses on powers!**
   - $E(Z^2)$ means: *first* square $Z$, *then* take the expected value. For $Z \sim N(0,1)$, $E(Z^2) = 1$.
   - $(EZ)^2$ means: *first* compute the number $E Z$, *then* square that number. For $Z \sim N(0,1)$, $(EZ)^2 = 0^2 = 0$.
   - Together, they give the variance shortcut:
     $$
     \operatorname{Var}(Z) = E(Z^2) - (EZ)^2 = 1 - 0^2 = 1
     $$
   - Writing $EZ^2$ without parentheses is ambiguous—always write $E(Z^2)$ or $(EZ)^2$.

4. **Uppercase $Z$ (random variable) vs. lowercase $z$ (dummy variable):**
   - $Z$ inside $E Z$ is the **random variable** itself.
   - $z$ inside $\int_{-\infty}^{\infty} z\,e^{-z^2/2}\,dz$ is a **dummy integration variable** (a real number ranging over $(-\infty, \infty)$).
   - After taking expectation, $E Z$ is a **constant number** (not random), so $E(E Z) = E Z$.

5. **$N(0,1)$ parameter convention:**
   - Standard convention here is $N(\mu, \sigma^2)$ (mean $\mu = 0$, variance $\sigma^2 = 1$). Some courses write $N(\mu, \sigma)$ instead; for $(0,1)$ both mean $\sigma = \sigma^2 = 1$, and $\operatorname{Var}(Z) = 1$ matches the second parameter.

## Expected value of a function (LOTUS)

Notice that $\operatorname{Var}(Z) = E(Z^2) - (EZ)^2$ uses $E(Z^2)$. By the **[[Law of the Unconscious Statistician (LOTUS)]]**, you can compute $E[g(Z)]$ directly using $Z$'s PDF without first finding the PDF of $Y = g(Z)$ via a [[Jacobian transformation]]:

$$
E[g(Z)] = \int_{-\infty}^{\infty} g(z)\,f_Z(z)\,dz
$$

For $g(z) = z^2$ and $Z \sim N(0,1)$:

$$
E(Z^2) = \frac{1}{\sqrt{2\pi}}\int_{-\infty}^{\infty} z^2 e^{-z^2/2}\,dz = 1
$$

## Key properties

- **Linearity of expectation:** For any constants $a, b$ and random variables $X, Y$ (even if they are **not** independent—compare [[Independence]]):
  $$
  E[aX + bY + c] = a\,E[X] + b\,E[Y] + c
  $$
- **Multiplication rule (requires independence):** If $X$ and $Y$ are independent (see [[Independence]]), then:
  $$
  E[XY] = E[X]\,E[Y]
  $$
  (If they are dependent, this usually fails; the gap $E[XY] - E[X]E[Y]$ is $\operatorname{Cov}(X,Y)$ — see [[Variance and Covariance]].)

## Common mistakes

- **Confusing $E(Z^2)$ with $(EZ)^2$:** Unless $\operatorname{Var}(Z) = 0$ (meaning $Z$ is constant), $E(Z^2) > (EZ)^2$.
- **Thinking $E[X]$ must be a possible value of $X$:** For a fair die, $E[X] = 3.5$, which you never actually roll; $E[X]$ is the center of mass (long-run average).
- **Assuming $E[g(X)] = g(E[X])$:** Usually false for nonlinear $g$ (for instance, $E[Z^2] = 1 \neq 0 = (EZ)^2$).
- **Multiplying expectations without [[Independence]]:** $E[XY] = E[X]E[Y]$ does not hold in general for dependent variables.

## Related notes

- [[Probability Mass Function (PMF)]] — defines $P(X=x)$ for discrete variables.
- [[Probability Density Function (PDF)]] — defines $f_X(x)$ for continuous variables.
- [[General normal distribution PDF]] — derives the Gaussian density used in the standard-normal examples above.
- [[Even and odd functions]] — explains why $E Z = 0$ immediately from odd-function symmetry of $z\,e^{-z^2/2}$.
- [[Law of the Unconscious Statistician (LOTUS)]] — full proof, discrete and continuous examples, and common mistakes when computing $E[g(X)]$.
- [[Jacobian transformation]] — finds the full PDF of $Y = g(Z)$, whereas [[Law of the Unconscious Statistician (LOTUS)|LOTUS]] computes $E[g(Z)]$ directly.
- [[Independence]] — needed for $E[XY] = E[X]E[Y]$, though not for linearity $E[X+Y] = E[X]+E[Y]$.
- [[Binomial probability]] — discrete example where $\mathbb{E}[X] = np$.
- [[Conditional probability]] — conditioning updates probabilities, leading to conditional expectation $E[X \mid A]$.
- [[Taylor series]] — the $e^x$ series shows why Poisson probabilities sum to $1$ and gives $E[X]=\lambda$.
- [[St. Petersburg Paradox]] — a geometric-waiting-time game with $E[2^N] = \infty$ even though $93.75\%$ of plays pay $\le ₹16$.
