# Taylor series

## 1. What is a Taylor series?

A Taylor series represents a complicated function as an infinite sum of simpler polynomial terms.

Suppose you have a function like $e^x$, $\sin x$, or $\ln(1+x)$. Instead of working with the original function directly, you can approximate it using powers of $x$.

The general formula is:

$$
\boxed{f(x)=\sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x-a)^n}
$$

Here is what each symbol means:

- $f(x)$: the original function.
    
- $a$: the point around which you expand the function.
    
- $f^{(n)}(a)$: the $n$-th derivative evaluated at $a$.
    
- $n!$: factorial of $n$.
    
- $(x-a)^n$: powers of the distance from the expansion point.
    

You use the function's derivatives to construct a polynomial that matches its behavior near $a$.

## 2. Example: Taylor series of $e^x$

The exponential function is particularly convenient because every derivative of $e^x$ is $e^x$.

At $x=0$, every derivative equals $1$. Substituting into the formula gives:

$$
\boxed{e^x=\sum_{n=0}^{\infty}\frac{x^n}{n!}=1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\cdots}
$$

Let's approximate $e^{0.1}$ using just the first four terms:

$$
e^{0.1}\approx 1+0.1+\frac{0.1^2}{2}+\frac{0.1^3}{6}
$$

$$
e^{0.1}\approx 1.105167
$$

The actual value is $e^{0.1}\approx 1.105171$, so the error is only about $4\times10^{-6}$. Even a low-degree polynomial gives an excellent approximation here.

That's the power of Taylor series.

## 3. How do you derive one?

Let's take a simple function:

$$
f(x)=\sin x
$$

We expand around $a=0$, which is called a Maclaurin series.

|Derivative|Value at $x=0$|
|---|---|
| $f(x)=\sin x$ | $0$ |
| $f'(x)=\cos x$ | $1$ |
| $f''(x)=-\sin x$ | $0$ |
| $f'''(x)=-\cos x$ | $-1$ |
| $f^{(4)}(x)=\sin x$ | $0$ |

Insert these values into the formula:

$$
\boxed{\sin x=x-\frac{x^3}{3!}+\frac{x^5}{5!}-\cdots}
$$

Notice that only odd powers appear because the even-order derivatives evaluate to zero at the origin (consistent with $\sin x$ being an odd function; see [[Even and odd functions]]).

Each extra term hugs $\sin x$ over a wider stretch around $0$. Blue is $\sin x$; orange, green and purple are the degree-1, 3 and 5 polynomials:

```desmos-graph
left=-7; right=7;
top=3; bottom=-3;
---
y=\sin(x)|BLUE
y=x|ORANGE|dashed
y=x-\frac{x^3}{6}|GREEN|dashed
y=x-\frac{x^3}{6}+\frac{x^5}{120}|PURPLE|dashed
```

## 4. Taylor series vs. Maclaurin series

**Taylor series**

Expands a function around any suitable point $a$.

$$
f(x)=f(a)+f'(a)(x-a)+\cdots
$$

**Maclaurin series**

A special case of the Taylor series where $a=0$.

$$
f(x)=f(0)+f'(0)x+\cdots
$$

## 5. Why should you care?

Taylor series has practical applications across several fields:

- Calculus: understanding local function behavior and estimating limits.
    
- Numerical analysis: approximating functions when exact calculations are expensive.
    
- Machine learning: understanding local approximations, optimization, and gradient-based methods.
    
- Physics and engineering: simplifying complicated equations near equilibrium points.
    
- Statistics: deriving approximations for likelihoods, distributions, and estimators.
    

For example, in optimization, a second-order Taylor approximation is:

$$
f(x+\Delta x)\approx f(x)+f'(x)\Delta x+\frac{f''(x)}{2}(\Delta x)^2
$$

The first derivative describes the local slope, while the second derivative captures curvature. This is closely related to Newton's optimization method.

## 6. The most important intuition

Think of Taylor series as building a function in layers:

- Constant term: matches the function's value at the expansion point.
    
- Linear term: matches its slope.
    
- Quadratic term: matches its curvature.
    
- Cubic and higher terms: capture increasingly subtle local behavior.
    

One important caveat: an infinite Taylor series does not necessarily converge to the original function everywhere. You must consider its interval or region of convergence. A useful example is the expansion of $\frac{1}{1-x}$ from the [[Geometric series]] note, which converges only for $|x|<1$.

## 7. The remainder: how wrong is the approximation?

If you stop after the degree-$n$ term, the truncated polynomial is $P_n(x)$ and the error is the remainder $R_n(x)=f(x)-P_n(x)$. The Lagrange form says that for some $c$ between $a$ and $x$:

$$
R_n(x)=\frac{f^{(n+1)}(c)}{(n+1)!}(x-a)^{n+1}
$$

**Check with $e^{0.1}$:** we used terms up to $n=3$, so the error is $\frac{e^c}{4!}(0.1)^4$ with $0<c<0.1$. Since $e^c<e^{0.1}<1.11$:

$$
R_3(0.1)<\frac{1.11}{24}(0.1)^4\approx 4.6\times10^{-6}
$$

The actual error was about $4.25\times10^{-6}$, inside the bound. The $(n+1)!$ in the denominator is why these series get accurate so quickly.

## 8. Common mistakes

- **Forgetting the $n!$.** The coefficient is $\frac{f^{(n)}(a)}{n!}$, not just $f^{(n)}(a)$.
- **Plugging in $x$ instead of $a$.** Derivatives are evaluated at the expansion point $a$; only $(x-a)^n$ contains $x$.
- **Dropping $(x-a)$ when $a\neq0$.** Writing $x^n$ instead of $(x-a)^n$ silently turns it into a Maclaurin series.
- **Ignoring convergence.** For example, $\ln(1+x)=x-\frac{x^2}{2}+\frac{x^3}{3}-\cdots$ only works for $-1<x\le1$. Plug in $x=2$ and the terms blow up.
- **Trusting a truncated polynomial far from $a$.** In the graph above, every polynomial peels away from $\sin x$ once $|x|$ gets large.

## 9. Summary

- A Taylor series rebuilds $f$ near $a$ from its derivatives: $f(x)=\sum \frac{f^{(n)}(a)}{n!}(x-a)^n$.
- Maclaurin means $a=0$.
- Truncating gives a polynomial approximation, and the Lagrange remainder bounds its error.
- Always check where the series converges.

Standard Maclaurin series worth memorising:

| Function | Series | Converges for |
|---|---|---|
| $e^x$ | $\sum_{n=0}^{\infty}\frac{x^n}{n!}$ | all $x$ |
| $\sin x$ | $\sum_{n=0}^{\infty}\frac{(-1)^n x^{2n+1}}{(2n+1)!}$ | all $x$ |
| $\cos x$ | $\sum_{n=0}^{\infty}\frac{(-1)^n x^{2n}}{(2n)!}$ | all $x$ |
| $\ln(1+x)$ | $\sum_{n=1}^{\infty}\frac{(-1)^{n+1}x^n}{n}$ | $-1<x\le1$ |
| $\frac{1}{1-x}$ | $\sum_{n=0}^{\infty}x^n$ | $\lvert x\rvert<1$ |

**Suggested learning order:** learn Taylor series in this order: derivatives and factorials, Maclaurin expansions of $e^x$, $\sin x$, and $\cos x$, then general Taylor expansions and the remainder/error term. Once those click, the topic becomes much easier.

## Related

- [[Geometric series]]: $\frac{1}{1-x}=\sum x^n$ is the simplest Maclaurin series and shows why convergence matters.
- [[Even and odd functions]]: symmetry decides whether a Maclaurin series has only even or only odd powers.
- [[Jacobian transformation]]: the Jacobian is the multivariate first-order Taylor term of a change of variables.
