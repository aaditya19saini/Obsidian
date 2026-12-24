---
tags: [integral]
---
# Integration using trigonometric identities

An identity can expose the derivative you need for [[u-substitution]]. For powers of sine and cosine, count the factors before choosing which one to save.

## Why save one sine?

In $\int\sin^3 x\,dx$, two of the three sines make a square. Rewrite that square and keep the third sine for $du$.

$$
\sin^3 x=(1-\cos^2 x)\sin x
$$

Now $u=\cos x$ gives $du=-\sin x\,dx$. Every factor has a job.

$$
\begin{aligned}
\int\sin^3 x\,dx
&=-\int(1-u^2)\,du\\
&=-u+\frac{u^3}{3}+C\\
&=\boxed{-\cos x+\frac{\cos^3 x}{3}+C}.
\end{aligned}
$$

Differentiate to check. The result is $\sin x-\cos^2 x\sin x$, exactly the product we started with.

## Which factor should I save?

For $\int\sin^m x\cos^n x\,dx$, let $m,n$ be nonnegative integers.

| Powers | Save | Rewrite the rest |
|---|---|---|
| $m$ odd | $\sin x\,dx$ | Replace each $\sin^2 x$ by $1-\cos^2 x$. |
| $n$ odd | $\cos x\,dx$ | Replace each $\cos^2 x$ by $1-\sin^2 x$. |
| Both odd | Either | Saving from the smaller power usually means less expansion. |
| Both even | Neither | Reduce the powers using double angles. |

## Why even powers need a different move

Removing one factor from an even power leaves an odd power. Pairing up the remaining factors no longer works.

Instead, solve the double-angle formulas for the squares.

$$
\boxed{\sin^2 x=\frac{1-\cos 2x}{2}}
$$
$$
\boxed{\cos^2 x=\frac{1+\cos 2x}{2}}
$$

> [!example]- What happens to $\int\sin^2 x\,dx$?
> $$
> \begin{aligned}
> \int\sin^2 x\,dx
> &=\frac12\int(1-\cos 2x)\,dx\\
> &=\frac{x}{2}-\frac{\sin 2x}{4}+C.
> \end{aligned}
> $$
> The second factor of $1/2$ comes from integrating $\cos 2x$.

## Common mistakes

- $\sin^2 x$ squares a value. $\sin 2x$ doubles the angle.
- Saving $\sin x\,dx$ for $u=\cos x$ introduces a minus sign.

## Related notes

- [[Integration using standard forms]] — rewriting tangent as a quotient exposes a logarithmic derivative.

*UMA006 Lecture 10, pp. 7–12 · Thomas’ Calculus §8.3*


![[Pasted image 20261224093254.png]]