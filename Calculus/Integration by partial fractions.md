---
tags: [integral]
---
# Integration by partial fractions

Adding fractions hides their individual denominators. Undoing that addition can turn one difficult integral into two logarithms.

## Split the denominator first

Lecture 10 asks us to integrate $\frac{3x+11}{x^2-x-6}$. The denominator factors as $(x-3)(x+2)$.

Give each factor its own fraction with an unknown constant.

$$
\frac{3x+11}{(x-3)(x+2)}
=\frac{A}{x-3}+\frac{B}{x+2}
$$

Multiply through by the common denominator.

$$
3x+11=A(x+2)+B(x-3)
$$

**Choose values that erase one unknown at a time.**

| Choose | Surviving equation | Result |
|---|---|---|
| $x=3$ | $20=5A$ | $A=4$ |
| $x=-2$ | $5=-5B$ | $B=-1$ |

Those values are forbidden in the original fraction. We use them in the cleared polynomial identity, which holds for all $x$ because the polynomials agree away from the two roots.

$$
\begin{aligned}
\int\frac{3x+11}{x^2-x-6}\,dx
&=\int\left(\frac4{x-3}-\frac1{x+2}\right)dx\\
&=\boxed{4\ln|x-3|-\ln|x+2|+C}.
\end{aligned}
$$

The answer holds separately on each interval cut out by $-2$ and $3$.

## How do I choose the fractions?

For a rational function $P(x)/Q(x)$, first divide if the numerator has degree at least as large as the denominator. Keep the polynomial part and split the remainder over $Q$.

Factor the denominator over the reals. Each row shows the terms contributed by one factor.

| Factor | Terms to include |
|---|---|
| $x-r$ | $A/(x-r)$ |
| $(x-r)^2$ | $A/(x-r)+B/(x-r)^2$ |
| Irreducible quadratic $q(x)$ | $(Ax+B)/q(x)$ |
| $q(x)^2$ | $(Ax+B)/q(x)+(Cx+D)/q(x)^2$ |

Use fresh constants for each term. For higher repetitions include every power up to the multiplicity.

> [!question]- How would you split $\frac{4x-11}{x^2(x-9)}$?
> $$
> \frac A x+\frac B{x^2}+\frac C{x-9}
> $$
> After clearing denominators, $x=0$ and $x=9$ give $B$ and $C$. Use another value or compare coefficients to find $A$.

## Common mistakes

- A repeated factor needs every lower power too.
- Only terms with a single linear denominator give logarithms directly. Integrate $1/(x-r)^2$ using the power rule.

## Related notes

- [[Integration using standard forms]] — the split terms often match logarithm or inverse tangent derivatives.
- [[u-substitution]] — a numerator proportional to the denominator’s derivative can save the entire decomposition.

*UMA006 Lecture 10, pp. 17–23 · Thomas’ Calculus §8.5*
