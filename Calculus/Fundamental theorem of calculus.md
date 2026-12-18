---
tags: [differential, integral]
---

# Fundamental Theorem of Calculus

The **Fundamental Theorem of Calculus (FTC)** says differentiation and integration undo each other.

That turns "add up infinitely many thin strips" into "find an antiderivative and subtract two numbers", which is the only reason most integrals are computable by hand.

## 1. Toy example: speedometer vs odometer

A scooter's speed is $v(t) = 2t$ metres per second. How far does it go between $t = 0$ and $t = 3$?

- **Area view:** The area under $v(t) = 2t$ from $0$ to $3$ is a triangle: $\frac12 \cdot 3 \cdot 6 = 9$ metres.
- **Odometer view:** The odometer reading $s(t) = t^2$ has $s'(t) = 2t = v(t)$. The distance is $s(3) - s(0) = 9 - 0 = 9$ metres.

**Same answer.** The odometer is an antiderivative of the speedometer, and the area under speed is the change in odometer reading.

```desmos-graph
left=-0.5; right=4;
top=12; bottom=-1;
---
y=2x|BLUE
y=x^2|ORANGE|dashed
x=3|GRAY|dotted
```

*Blue: speed $v(t)$. Orange: distance $s(t)$. The height of orange at $t = 3$ equals the area under blue on $[0, 3]$.*

---

## 2. The two parts

### Part 1: the accumulation function's slope is the integrand

If $f$ is continuous on $[a, b]$, define the running area $A(x) = \int_a^x f(t)\,dt$. Then

$$
\boxed{\frac{d}{dx}\int_a^x f(t)\,dt = f(x)}
$$

### Part 2: evaluate integrals with any antiderivative

If $F' = f$ on $[a, b]$ and $f$ is continuous there, then

$$
\boxed{\int_a^b f(x)\,dx = F(b) - F(a) = \Big[F(x)\Big]_a^b}
$$

| Symbol | Meaning |
| :--- | :--- |
| $f$ | integrand: a rate (speed, density, slope) |
| $F$ | any antiderivative: $F' = f$ (the "$+C$" cancels in $F(b) - F(a)$) |
| $t$ | dummy variable inside the integral; $x$ is the moving upper limit |
| $A(x)$ | accumulated area from $a$ up to $x$ |

> [!proof]- Why Part 1 works: one thin strip
> Nudge the upper limit from $x$ to $x + h$. The extra area is a thin strip of width $h$ and height about $f(x)$:
>
> $$
> A(x+h) - A(x) = \int_x^{x+h} f(t)\,dt \approx f(x)\,h
> $$
>
> Divide by $h$:
>
> $$
> \frac{A(x+h) - A(x)}{h} \approx f(x)
> $$
>
> As $h \to 0$, continuity makes the strip's height exactly $f(x)$, so $A'(x) = f(x)$.
>
> **Part 2 follows:** $A$ and $F$ have the same derivative, so they differ by a constant: $F(x) = A(x) + C$. Then
>
> $$
> F(b) - F(a) = A(b) - A(a) = \int_a^b f - 0
> $$

---

## 3. Canonical use: CDF ↔ PDF

For a continuous random variable, the CDF is the running area under the [[Probability Density Function (PDF)|PDF]]:

$$
F_X(x) = \int_{-\infty}^x f_X(t)\,dt
$$

- **Part 1** gives $F_X'(x) = f_X(x)$: the density is the slope of the CDF.
- **Part 2** gives $P(a \le X \le b) = F_X(b) - F_X(a)$.

**Example:** $f_X(x) = 2e^{-2x}$ for $x \ge 0$. An antiderivative is $-e^{-2x}$, so

$$
P(X \le 1) = \Big[-e^{-2x}\Big]_0^1 = -e^{-2} + 1 \approx 0.8647
$$

> [!example]- Additional example: moving upper limit + chain rule
> If the upper limit is a function $g(x)$, combine Part 1 with the chain rule:
>
> $$
> \frac{d}{dx}\int_a^{g(x)} f(t)\,dt = f\big(g(x)\big)\,g'(x)
> $$
>
> **Example:** $\frac{d}{dx}\int_0^{x^2} e^{-t}\,dt = e^{-x^2}\cdot 2x$.
>
> **Probability use:** if $Y = X^2$ with $X \ge 0$, then $F_Y(y) = F_X(\sqrt{y})$, so $f_Y(y) = f_X(\sqrt{y})\cdot\frac{1}{2\sqrt{y}}$. That $\frac{1}{2\sqrt{y}}$ is the 1D [[Jacobian transformation|Jacobian]] factor.

> [!question]- Quick sanity check
> Is $\int_{-1}^{1} \frac{1}{x^2}\,dx = \left[-\frac{1}{x}\right]_{-1}^{1} = -2$?
>
> **No.** The integrand is positive, so a negative area is impossible. $\frac{1}{x^2}$ blows up at $x = 0$, so FTC's continuity condition fails; the integral actually diverges.

---

## Common mistakes

- **Using FTC across a discontinuity:** $F(b) - F(a)$ requires $f$ continuous on the whole interval (or a carefully split improper integral).
- **Forgetting the chain rule with a variable limit:** $\frac{d}{dx}\int_0^{x^2} f(t)\,dt$ is $f(x^2)\cdot 2x$, not $f(x^2)$.
- **Reusing $x$ as both limit and dummy variable:** Write $\int_a^x f(t)\,dt$, not $\int_a^x f(x)\,dx$.
- **Treating a PDF value as a probability:** $f_X(x) = F_X'(x)$ is a slope (probability per unit length), not $P(X = x)$.

## Related notes

- [[u-substitution]] — the chain rule run backwards; FTC is what lets a substituted antiderivative be evaluated at the limits.
- [[Probability Density Function (PDF)]] — the PDF is the derivative of the CDF, exactly Part 1 of the theorem.
- [[Taylor series convergence and remainder]] — applying FTC repeatedly to $f(x) = f(a) + \int_a^x f'(t)\,dt$ is how Taylor's theorem and its remainder are derived.
- [[Gaussian integral]] — the standard example where no elementary antiderivative exists, so FTC alone can't finish the job.
