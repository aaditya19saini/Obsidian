---
tags: [differential, integral]
---

# Even and Odd Functions

Even and odd functions describe two kinds of symmetry in a function's graph and formula. In calculus and probability, spotting symmetry lets you simplify integrals, compute expectations by inspection, and predict which terms appear in a [[Taylor series]].

*(Throughout, we assume the domain is symmetric around $0$: whenever $x$ is in the domain, $-x$ is too.)*

![[even_odd_functions.svg]]

## Even functions

A function $f$ is **even** if flipping the sign of the input leaves the output unchanged:

$$
f(-x) = f(x)
$$

- **Graph symmetry:** Symmetric across the $y$-axis (mirror reflection left-to-right).
- **Examples:**
  - Even powers: $f(x) = x^2,\ x^4,\ x^0 = 1$
  - Trigonometry: $\cos x$
  - Absolute value: $|x|$
  - Standard Normal PDF: $\phi(z) = \frac{1}{\sqrt{2\pi}}e^{-z^2/2}$, since $(-z)^2 = z^2$

## Odd functions

A function $f$ is **odd** if flipping the sign of the input flips the sign of the output:

$$
f(-x) = -f(x)
$$

- **Graph symmetry:** Symmetric under a $180^\circ$ rotation around the origin $(0,0)$.
- **Origin property:** If $0$ is in the domain of an odd function, then $f(-0) = -f(0) \implies f(0) = 0$.
- **Examples:**
  - Odd powers: $f(x) = x,\ x^3,\ x^5$
  - Trigonometry: $\sin x,\ \tan x$
  - Odd polynomials without constant or even-power terms: $x^3 - 4x$

## Neither even nor odd (and decomposition)

Most functions are **neither** even nor odd—for example, $f(x) = e^x$ or $f(x) = x^2 + x$.

However, any function $f$ on a symmetric domain can be written uniquely as the sum of an even part and an odd part:

$$
f(x) = \underbrace{\frac{f(x) + f(-x)}{2}}_{\text{even}} + \underbrace{\frac{f(x) - f(-x)}{2}}_{\text{odd}}
$$

For example, $e^x = \cosh x + \sinh x$, where $\cosh x = \frac{e^x + e^{-x}}{2}$ is even and $\sinh x = \frac{e^x - e^{-x}}{2}$ is odd.

## Key algebraic and calculus properties

### Arithmetic combinations (mirroring signs $+1$ and $-1$)
- $\text{Even} \times \text{Even} = \text{Even}$
- $\text{Odd} \times \text{Odd} = \text{Even}$
- $\text{Even} \times \text{Odd} = \text{Odd}$
- Sums of even functions are even; sums of odd functions are odd.

### Derivatives and [[Taylor series]]
- Differentiating an even function gives an odd function, and differentiating an odd function gives an even function.
- In a Maclaurin series (a [[Taylor series]] around $a = 0$), an **even** function has only **even** powers of $x$ (such as $\cos x = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \cdots$), while an **odd** function has only **odd** powers of $x$ (such as $\sin x = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \cdots$).

### Symmetric integrals (and probability)
When integrating over a symmetric interval $[-a, a]$ (assuming the integral exists):

$$
\int_{-a}^{a} f(x)\,dx =
\begin{cases}
2\int_{0}^{a} f(x)\,dx & \text{if } f \text{ is even} \\
0 & \text{if } f \text{ is odd}
\end{cases}
$$

> [!proof]- Proof: flip the left half with $u = -x$
> Split at $0$ and substitute $x = -u$, $dx = -du$ in the left piece ([[u-substitution]]):
>
> $$
> \int_{-a}^{0} f(x)\,dx = \int_{a}^{0} f(-u)\,(-du) = \int_{0}^{a} f(-u)\,du
> $$
>
> So the full integral is
>
> $$
> \int_{-a}^{a} f(x)\,dx = \int_{0}^{a} \big[f(-u) + f(u)\big]\,du
> $$
>
> - Even: $f(-u) + f(u) = 2f(u)$, giving $2\int_0^a f$.
> - Odd: $f(-u) + f(u) = 0$, giving $0$.

**Why this matters in probability:**
- For $Z \sim \mathcal{N}(0,1)$, the PDF $f_Z(z) = \frac{1}{\sqrt{2\pi}}e^{-z^2/2}$ is **even**, while $z$ is **odd**. Their product $z\,f_Z(z)$ is **odd** (and integrable), so the [[Expected value|expected value]] is:
  $$
  E[Z] = \int_{-\infty}^{\infty} z\,f_Z(z)\,dz = 0
  $$
  By the same reasoning, every odd moment $E[Z^{2k+1}]$ equals $0$.
- In a [[Jacobian transformation]] like $Y = Z^2$, the transformation $g(z) = z^2$ is **even** (two-to-one on $z \neq 0$), so both preimages $+\sqrt{y}$ and $-\sqrt{y}$ contribute equally when finding the density $f_Y(y)$.

## Common mistakes

- **Assuming every function is either even or odd:** Most functions (like $x + 1$ or $e^x$) are neither.
- **Forgetting what constants do:** Adding a nonzero constant $c$ preserves evenness ($x^2 + c$ is still even), but breaks oddness ($x^3 + 1$ is neither even nor odd because $f(0) = 1 \neq 0$).
- **Applying the odd-integral shortcut to divergent integrals:** $\int_{-\infty}^{\infty} f(x)\,dx = 0$ for an odd function only holds when the integral converges absolutely ($\int_{-\infty}^{\infty} |f(x)|\,dx < \infty$). For example, the Cauchy distribution has PDF $\frac{1}{\pi(1+x^2)}$, and $\int_{-\infty}^{\infty} \frac{x}{\pi(1+x^2)}\,dx$ does not exist even though the integrand is odd.

## Related notes

- [[Taylor series]] — Maclaurin series of even/odd functions contain only even/odd powers of $x$.
- [[u-substitution]] — the substitution $u = -x$ is what proves the symmetric-integral shortcut.
- [[Gaussian integral]] — evenness of $e^{-x^2}$ halves $\sqrt{\pi}$ to get the half-line value.
- [[Jacobian transformation]] — non-monotonic even transformations like $Y = Z^2$ map $\pm\sqrt{y}$ to the same $y$, and Gaussian symmetry simplifies expectations.
