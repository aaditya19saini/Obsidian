---
tags: [integral]
---

# u-Substitution

**u-substitution** is the chain rule run backwards.

If an integrand contains some inner function **and its derivative**, rename the inner function $u$ and the ugly integral collapses into a basic one.

## 1. Toy example: $\int 2x\,e^{x^2}\,dx$

Spot the pattern: $x^2$ sits inside $e^{(\cdot)}$, and its derivative $2x$ is sitting right outside.

1. **Name the inner function:** $u = x^2$.
2. **Differentiate:** $du = 2x\,dx$.
3. **Swap everything to $u$:**
   $$
   \int e^{x^2}\,\underbrace{2x\,dx}_{du} = \int e^u\,du = e^u + C
   $$
4. **Swap back:** $\boxed{e^{x^2} + C}$.

**Check by differentiating:** $\frac{d}{dx}e^{x^2} = e^{x^2}\cdot 2x$ by the chain rule. ✓

---

## 2. General rule

$$
\boxed{\int f\big(g(x)\big)\,g'(x)\,dx = \int f(u)\,du}, \qquad u = g(x),\ du = g'(x)\,dx
$$

For a **definite** integral, move the limits along with the variable:

$$
\boxed{\int_a^b f\big(g(x)\big)\,g'(x)\,dx = \int_{g(a)}^{g(b)} f(u)\,du}
$$

| Symbol | Meaning |
| :--- | :--- |
| $g(x)$ | the inner function you rename as $u$ |
| $g'(x)\,dx$ | must appear in the integrand (up to a constant factor) to become $du$ |
| $g(a),\ g(b)$ | new limits: where $u$ starts and stops as $x$ runs from $a$ to $b$ |

> [!proof]- Why it works: chain rule + FTC
> Let $F$ be an antiderivative of $f$. By the chain rule,
>
> $$
> \frac{d}{dx}F\big(g(x)\big) = f\big(g(x)\big)\,g'(x)
> $$
>
> So $F(g(x))$ is an antiderivative of the left-hand integrand. By the [[Fundamental theorem of calculus]]:
>
> $$
> \int_a^b f\big(g(x)\big)\,g'(x)\,dx = F\big(g(b)\big) - F\big(g(a)\big) = \int_{g(a)}^{g(b)} f(u)\,du
> $$

---

## 3. Canonical example: the Rayleigh CDF

The [[Rayleigh distribution]] CDF needs

$$
F_R(r) = \int_0^r \frac{t}{\sigma^2}e^{-t^2/(2\sigma^2)}\,dt
$$

The exponent is $\frac{t^2}{2\sigma^2}$ and its derivative $\frac{t}{\sigma^2}$ is sitting in front. So:

1. $u = \dfrac{t^2}{2\sigma^2}$, $\quad du = \dfrac{t}{\sigma^2}\,dt$.
2. **Change limits:** $t = 0 \Rightarrow u = 0$; $\quad t = r \Rightarrow u = \frac{r^2}{2\sigma^2}$.
3. Integrate:
   $$
   F_R(r) = \int_0^{r^2/(2\sigma^2)} e^{-u}\,du = \Big[-e^{-u}\Big]_0^{r^2/(2\sigma^2)} = \boxed{1 - e^{-r^2/(2\sigma^2)}}
   $$

The same move ($u = r^2/2$, $du = r\,dr$) finishes the [[Gaussian integral]] once polar coordinates have supplied the factor $r$.

> [!example]- Additional example: linear substitution (normalising $\mathcal{N}(\mu, \sigma^2)$)
> Show $\int_{-\infty}^{\infty} \frac{1}{\sigma\sqrt{2\pi}}e^{-(x-\mu)^2/(2\sigma^2)}\,dx = 1$.
>
> Let $z = \frac{x - \mu}{\sigma}$, so $dx = \sigma\,dz$. The limits $\pm\infty$ stay $\pm\infty$ (since $\sigma > 0$):
>
> $$
> \int_{-\infty}^{\infty} \frac{1}{\sigma\sqrt{2\pi}}e^{-z^2/2}\,\sigma\,dz = \frac{1}{\sqrt{2\pi}}\int_{-\infty}^{\infty} e^{-z^2/2}\,dz = \frac{\sqrt{2\pi}}{\sqrt{2\pi}} = 1
> $$
>
> The $\frac{1}{\sigma}$ in front and the $\sigma$ from $dx = \sigma\,dz$ cancel. This is the same cancellation as in [[General normal distribution PDF]], and it is the 1D version of a [[Jacobian transformation]].

> [!question]- Quick sanity check
> In $\int_0^2 x\,e^{x^2}\,dx$ with $u = x^2$, what are the new limits, and what happens to the missing factor $2$?
>
> **Limits** become $0$ to $4$. Since $du = 2x\,dx$, write $x\,dx = \frac12\,du$:
> $\frac12\int_0^4 e^u\,du = \frac12(e^4 - 1)$.

---

## 4. The bridge to change of variables

Rearranged, $du = g'(x)\,dx$ says **"a tiny $dx$ becomes a tiny $du$ stretched by $|g'(x)|$"**.

- In probability, that stretch factor is the 1D Jacobian $\left|\frac{dx}{dy}\right|$ in a [[Jacobian transformation]].
- In 2D, the stretch factor becomes a determinant: see [[Change of variables in multiple integrals]].

---

## Common mistakes

- **Not changing the limits:** After switching to $u$, the old $x$-limits are wrong. Either change limits, or swap back to $x$ before plugging in.
- **Leftover $x$'s:** If any $x$ survives after substituting, the choice of $u$ was wrong (or you need to solve for $x$ in terms of $u$).
- **Dropping constant factors:** $du = 2x\,dx$ means $x\,dx = \frac12\,du$; the $\frac12$ must come along.
- **Forcing it without the derivative present:** $\int e^{x^2}\,dx$ has no $x$ outside, so $u = x^2$ fails. (That integral has no elementary antiderivative; see [[Gaussian integral]].)

## Related notes

- [[Fundamental theorem of calculus]] — u-substitution is the chain rule plus FTC, read right-to-left.
- [[Change of variables in multiple integrals]] — the multivariable version, where $|g'(x)|$ becomes $|\det J|$.
- [[Jacobian transformation]] — probability's version: $f_Y(y) = f_X(x)\left|\frac{dx}{dy}\right|$ is u-substitution applied to a density.
- [[Rayleigh distribution]] — its CDF is the canonical worked example above.
- [[Gaussian integral]] — the last step after polar coordinates is the substitution $u = r^2/2$.
- [[Implicit differentiation]] — the chain rule run forwards: differentiating $\sin y$ attaches the $y'$ that u-substitution absorbs into $du$.
- [[Parametric differentiation]] — $\frac{dy}{dx} = \frac{dy/dt}{dx/dt}$ is the chain rule rearranged, the same identity behind $du = g'(x)\,dx$.

## Choosing a method in UMA006 Lecture 10

Start with the substitution test from pp. 5–7. In $\int\sin(kx)\,dx$, the inner derivative $k$ is constant. For $k\ne0$, setting $u=kx$ gives

$$
\int\sin(kx)\,dx=\frac1k\int\sin u\,du=-\frac{\cos(kx)}k+C.
$$

If the substitution leaves you stuck, look at the structure of the integrand.

- [[Integration using trigonometric identities]] — save a sine or cosine factor to supply the differential.
- [[Integration using standard forms]] — compare the numerator with the derivative of the denominator.
- [[Integration by partial fractions]] — split a rational function when no single substitution fits.
- [[Integration by parts]] — try differentiating one factor when that simplifies the product.

*Thomas’ Calculus §5.5, p. 339*
