---
tags: [integral]
---
# Integration by parts

Sometimes differentiating one factor makes a product simpler. Integration by parts lets you do that while integrating the other factor.

## How can we get rid of the $x$ in $xe^x$?

Differentiating $x$ turns it into $1$. Integrating $e^x$ leaves it unchanged.

The product rule shows exactly what we need to subtract.

$$
\frac{d}{dx}(xe^x)=e^x+xe^x
$$

The product $xe^x$ is almost the antiderivative we want. Its derivative contains one extra $e^x$.

$$
\begin{aligned}
\int xe^x\,dx
&=xe^x-\int e^x\,dx\\
&=\boxed{(x-1)e^x+C}.
\end{aligned}
$$

## The product rule in reverse

$$
\boxed{\int u\,dv=uv-\int v\,du}
$$

- $u$ is the factor you differentiate, giving $du=u'(x)\,dx$.
- $dv$ is the part you integrate, including $dx$.
- $v$ is one antiderivative of the coefficient of $dx$ in $dv$.

> [!proof]- Where does the minus sign come from?
> Start with the differential of a product.
> $$
> \begin{aligned}
> d(uv)&=u\,dv+v\,du\\
> u\,dv&=d(uv)-v\,du\\
> \int u\,dv&=uv-\int v\,du.
> \end{aligned}
> $$
> The arbitrary constant is included in the indefinite integral on the right.

## How to choose $u$

Lecture 10 uses **ILATE** as a starting order for choosing $u$.

| Priority | Function | Example |
|---|---|---|
| I | Inverse trigonometric | $\arctan x$ |
| L | Logarithmic | $\ln x$ |
| A | Algebraic | $x^2$ |
| T | Trigonometric | $\sin x$ |
| E | Exponential | $e^x$ |

Check your choice before calculating. Can you find $v$? Will $\int v\,du$ be easier?

> [!example]- What if the only visible factor is $\ln x$?
> For $x>0$, write $\ln x=1\cdot\ln x$. Choose $u=\ln x$ and $dv=dx$.
> $$
> \begin{aligned}
> \int\ln x\,dx
> &=x\ln x-\int x\frac1x\,dx\\
> &=x\ln x-x+C.
> \end{aligned}
> $$

## Common mistakes

- Choosing $u=e^x$ in the opening example leaves a higher power of $x$ in the next integral.
- For definite integrals evaluate $[uv]_a^b$ and keep the same limits on $\int_a^b v\,du$.

## Related notes

- [[u-substitution]] — check for an inner function and its derivative before splitting a product into parts.

*UMA006 Lecture 10, pp. 13–16 · Thomas’ Calculus §8.2*
