---
tags: [differential]
aliases: ["L'Hopital's rule", "L’Hôpital’s rule"]
---

# L’Hôpital’s rule

When two quantities both shrink to zero, how can we tell which shrinks faster? L’Hôpital’s rule lets us compare their **rates of change** to find the limit of their ratio.

## What does $0/0$ hide?

Try dividing $e^x-1$ by $x$ near zero. Plugging in zero gives $0/0$, but nearby values tell us more.

| $x$ | $e^x-1$ | $(e^x-1)/x$ |
| ---: | ---: | ---: |
| $-0.1$ | $-0.09516$ | $0.9516$ |
| $-0.01$ | $-0.00995$ | $0.9950$ |
| $0.01$ | $0.01005$ | $1.0050$ |
| $0.1$ | $0.10517$ | $1.0517$ |

From both sides, the ratio seems to approach $1$. Why?

At zero, both functions pass through the origin with slope $1$. Zoom in and their tangent lines coincide, so the same tiny step in $x$ produces nearly equal changes in height.

**Differentiate the top and bottom separately** to check the prediction.

$$
\begin{aligned}
\lim_{x\to 0}\frac{e^x-1}{x}
&\overset{\mathrm{L'H}}{=}\lim_{x\to 0}\frac{e^x}{1}\\
&=\boxed{1}.
\end{aligned}
$$

The equality holds between the **limits**. At $x=0.1$, the original ratio is about $1.0517$, while the derivative ratio is about $1.1052$.

## When can I use it?

First check the numerator $f(x)$ and denominator $g(x)$ separately as $x$ approaches $a$.

| Form | What happens |
| --- | --- |
| $0/0$ | Both approach zero. |
| $\infty/\infty$ | Each tends to $+\infty$ or $-\infty$. |

For either form, suppose $f$ and $g$ are differentiable near $a$ on the side being considered, with $g'(x)\ne 0$ there. The functions can be undefined at $a$ itself.

If the derivative ratio approaches a number or tends to $+\infty$ or $-\infty$, then

$$
\boxed{\lim_{x\to a}\frac{f(x)}{g(x)}
=\lim_{x\to a}\frac{f'(x)}{g'(x)}}
$$

- $a$ can be a finite point or $\pm\infty$.
- $f'$ and $g'$ measure how fast the two quantities change.
- For a two-sided limit, both sides must agree.

> [!example]- Which grows faster, $\ln x$ or $x$?
> As $x\to\infty$, both grow without bound. Compare their slopes.
> $$
> \begin{aligned}
> \lim_{x\to\infty}\frac{\ln x}{x}
> &\overset{\mathrm{L'H}}{=}\lim_{x\to\infty}\frac{1/x}{1}\\
> &=\boxed{0}.
> \end{aligned}
> $$
> So $\ln x$ becomes a vanishing fraction of $x$ even as it keeps growing.

## Why does the rule work?

In the first example, the ratio at $x=0.1$ is about $1.0517$. Somewhere between $0$ and $0.1$, the derivative $e^c$ equals that ratio **exactly**.

The trick is to compare **changes over an interval**. Cauchy’s mean value theorem says their ratio equals the ratio of derivatives at some point inside the interval.

> [!proof]- Proof for both forms
> Work on one side of $a$. Let $L$ be the limit of $f'/g'$, and first suppose $L$ is finite.
>
> **Step 1. Trap the ratio of changes.**
>
> Pick any tolerance $\varepsilon>0$. Close enough to $a$, every derivative ratio lies between $L-\varepsilon$ and $L+\varepsilon$.
>
> Choose two distinct points $x$ and $y$ in that region. By Cauchy’s mean value theorem, some $c$ between them satisfies
>
> $$
> \frac{f(x)-f(y)}{g(x)-g(y)}
> =\frac{f'(c)}{g'(c)}.
> $$
>
> The denominator on the left cannot vanish. If $g(x)=g(y)$, Rolle’s theorem would give a point between them where $g'=0$.
>
> Since $c$ is also in the region, we have
>
> $$
> L-\varepsilon
> <\frac{f(x)-f(y)}{g(x)-g(y)}
> <L+\varepsilon.
> $$
>
> **Step 2a. For $0/0$, move one endpoint to $a$.**
>
> Hold $x$ fixed and let $y\to a$. Both $f(y)$ and $g(y)$ vanish, so the bounds become
>
> $$
> L-\varepsilon\le \frac{f(x)}{g(x)}\le L+\varepsilon.
> $$
>
> Here $g(x)\ne 0$ because $g$ is strictly monotone on this side and approaches zero. Since $\varepsilon$ can be arbitrarily small, $f(x)/g(x)\to L$.
>
> **Step 2b. For $\infty/\infty$, keep one endpoint fixed.**
>
> Fix $y$ in the region. Call the ratio of changes above $R(x,y)$. Solve for $f(x)$, then divide by $g(x)$.
>
> $$
> \begin{aligned}
> f(x)&=R(x,y)\bigl(g(x)-g(y)\bigr)+f(y),\\
> \frac{f(x)}{g(x)}
> &=R(x,y)\left(1-\frac{g(y)}{g(x)}\right)
> +\frac{f(y)}{g(x)}.
> \end{aligned}
> $$
>
> As $x\to a$, the fixed values $g(y)$ and $f(y)$ become negligible compared with $g(x)$. The multiplier tends to $1$ and the last term tends to $0$.
>
> Since $R(x,y)$ stays bounded between $L-\varepsilon$ and $L+\varepsilon$, the difference between $f(x)/g(x)$ and $R(x,y)$ tends to zero. Eventually $f(x)/g(x)$ is within $2\varepsilon$ of $L$. Again, $\varepsilon$ was arbitrary.
>
> **What if $L$ is infinite?** For $L=+\infty$, pick any $M>0$ and choose the region so that $R(x,y)>2M$ by Step 1.
>
> In the $0/0$ case, letting $y\to a$ gives $f(x)/g(x)\ge 2M$. In the $\infty/\infty$ case, the multiplier eventually exceeds $3/4$ and the last term has magnitude below $M/2$, so $f(x)/g(x)>M$. For $L=-\infty$, apply the same argument to $-f$.
>
> The proof also works at $+\infty$ or $-\infty$. We only ever apply the mean value theorem between two finite points.

## Common mistakes

- **Using the quotient rule.** You need $f'/g'$. The quotient rule computes $(f/g)'$.
- **Skipping the form check.** For example, $1/0$ gives no permission to apply the rule. Check the conditions again before every repeat.
- **Giving up if the derivative ratio oscillates.** The original limit may still exist. Try a different method.

## Related notes

- [[Taylor series]] — the first nonzero term of $e^x-1$ near zero is $x$, which explains why dividing by $x$ gives a limit of $1$.
