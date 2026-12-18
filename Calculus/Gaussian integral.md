---
tags: [integral]
---

# Gaussian Integral

$e^{-x^2}$ has **no** antiderivative you can write with elementary functions, so the [[Fundamental theorem of calculus]] can't touch it directly.

Yet the area under the whole curve is exactly $\sqrt{\pi}$. The trick: **square the integral, switch to polar coordinates, and let the Jacobian $r$ make it easy.**

This constant is where the $\frac{1}{\sqrt{2\pi}}$ in the normal distribution comes from.

## 1. Toy example: a crude numerical check

Approximate $\int_{-\infty}^{\infty} e^{-x^2/2}\,dx$ with rectangles of width $1$ centred at $x = -5, \dots, 5$:

| $x$ | $0$ | $\pm1$ | $\pm2$ | $\pm3$ | $\pm4$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $e^{-x^2/2}$ | $1$ | $0.60653$ | $0.13534$ | $0.01111$ | $0.00034$ |

$$
1 + 2(0.60653 + 0.13534 + 0.01111 + 0.00034) \approx 2.50664
$$

Compare $\sqrt{2\pi} \approx 2.50663$. **The area is some definite number; we just need a way to get it exactly.**

```desmos-graph
left=-4; right=4;
top=1.3; bottom=-0.2;
---
y=e^{-x^2}|BLUE
y=e^{-x^2/2}|ORANGE|dashed
```

*Blue: $e^{-x^2}$, area $\sqrt{\pi} \approx 1.77$. Orange: $e^{-x^2/2}$, wider, area $\sqrt{2\pi} \approx 2.51$.*

---

## 2. The core trick: square it and go polar

Let $I = \int_{-\infty}^{\infty} e^{-x^2}\,dx$.

**Step 1 — square it, using a different dummy variable for each copy:**

$$
I^2 = \left(\int_{-\infty}^{\infty} e^{-x^2}\,dx\right)\left(\int_{-\infty}^{\infty} e^{-y^2}\,dy\right) = \iint_{\mathbb{R}^2} e^{-(x^2 + y^2)}\,dx\,dy
$$

**Step 2 — switch to polar** ($x^2 + y^2 = r^2$, $dx\,dy = r\,dr\,d\theta$; see [[Change of variables in multiple integrals]]):

$$
I^2 = \int_0^{2\pi}\int_0^{\infty} e^{-r^2}\,r\,dr\,d\theta
$$

**Step 3 — the Jacobian $r$ is the derivative we were missing**, so [[u-substitution]] with $u = r^2$, $du = 2r\,dr$ works:

$$
\int_0^{\infty} e^{-r^2}\,r\,dr = \frac12\int_0^{\infty} e^{-u}\,du = \frac12
$$

**Step 4 — the $\theta$ integral just contributes $2\pi$:**

$$
I^2 = 2\pi \cdot \frac12 = \pi
$$

**Step 5 — take the positive root** (the integrand is positive, so $I > 0$):

$$
\boxed{\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}}
$$

---

## 3. The general version

Rescale with the linear substitution $x = \sqrt{a}\,t$:

$$
\boxed{\int_{-\infty}^{\infty} e^{-a x^2}\,dx = \sqrt{\frac{\pi}{a}}}, \qquad a > 0
$$

| Case | $a$ | Value | Where it's used |
| :--- | :---: | :---: | :--- |
| $e^{-x^2}$ | $1$ | $\sqrt{\pi}$ | the classic form |
| $e^{-x^2/2}$ | $\frac12$ | $\sqrt{2\pi}$ | standard normal $\mathcal{N}(0,1)$ |
| $e^{-x^2/(2\sigma^2)}$ | $\frac{1}{2\sigma^2}$ | $\sigma\sqrt{2\pi}$ | general normal $\mathcal{N}(\mu, \sigma^2)$ |

So the standard normal PDF must be $\frac{1}{\sqrt{2\pi}}e^{-z^2/2}$ to have total area $1$ (see [[General normal distribution PDF]]).

> [!proof]- Derivation of the $a$-version
> Let $t = \sqrt{a}\,x$, so $dx = \frac{dt}{\sqrt{a}}$, and the limits stay $\pm\infty$:
>
> $$
> \int_{-\infty}^{\infty} e^{-a x^2}\,dx = \frac{1}{\sqrt{a}}\int_{-\infty}^{\infty} e^{-t^2}\,dt = \frac{\sqrt{\pi}}{\sqrt{a}}
> $$

> [!example]- Additional example: a shifted, scaled Gaussian
> Find $\int_{-\infty}^{\infty} e^{-(x-3)^2/8}\,dx$.
>
> Shifting by $3$ doesn't change the area (the limits are $\pm\infty$), so this equals $\int e^{-x^2/8}\,dx$.
>
> Here $a = \frac18$:
>
> $$
> \sqrt{\frac{\pi}{1/8}} = \sqrt{8\pi} \approx 5.013
> $$
>
> That's the $\sigma\sqrt{2\pi}$ row with $\sigma = 2$.

> [!question]- Quick sanity check
> What is $\int_0^{\infty} e^{-x^2}\,dx$?
>
> $e^{-x^2}$ is **even** (see [[Even and odd functions]]), so the half-line gets exactly half: $\frac{\sqrt{\pi}}{2}$.

---

## Common mistakes

- **Looking for an antiderivative:** $\int e^{-x^2}\,dx$ has no elementary closed form (it defines the error function $\operatorname{erf}$). Only the full-line (or half-line) value is neat.
- **Reusing the same dummy variable when squaring:** $\left(\int e^{-x^2}dx\right)^2 \ne \int e^{-2x^2}dx$. The two copies need separate variables $x$ and $y$ to become a double integral.
- **Dropping the Jacobian $r$:** Without it, $\int_0^\infty e^{-r^2}\,dr$ is just the original problem again; the trick only works because of the $r$.
- **Mixing up $\sqrt{\pi}$ and $\sqrt{2\pi}$:** Check the coefficient of $x^2$ in the exponent and use $\sqrt{\pi/a}$.

## Related notes

- [[Change of variables in multiple integrals]] — supplies $dx\,dy = r\,dr\,d\theta$, the step that cracks the integral.
- [[u-substitution]] — finishes the radial integral via $u = r^2$, and rescales to the general $\sqrt{\pi/a}$ form.
- [[General normal distribution PDF]] — the normal PDF's normalising constant $\frac{1}{\sigma\sqrt{2\pi}}$ is this integral, rearranged.
- [[Even and odd functions]] — evenness gives the half-line value $\frac{\sqrt\pi}{2}$; oddness makes $\int x\,e^{-x^2}dx = 0$.
- [[Box-Muller transform]] — runs the same polar trick backwards to *generate* Gaussian samples.
- [[Fundamental theorem of calculus]] — the standard tool that fails here, which is why a 2D detour is needed.
