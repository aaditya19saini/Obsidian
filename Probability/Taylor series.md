# Taylor series

A Taylor series rewrites a complicated function like $e^x$, $\sin x$ or $\ln(1+x)$ as an (infinite) polynomial. This note builds the idea from scratch: first a constant, then a line, then a parabola, until the general formula falls out on its own.

## 1. The problem: we can only really compute polynomials

What is $e^{0.1}$? What is $\sin(0.5)$? What is $\sqrt{4.1}$?

You can't get these exactly by hand, and neither can a computer chip. The only operations a machine truly does are $+$, $-$, $\times$, $\div$. With only those you can evaluate one kind of function: **polynomials**, like

$$
p(x)=3+2x-5x^2+x^3
$$

So the question becomes:

> Can we find a polynomial that behaves almost exactly like $f(x)$, at least near some point we care about?

The answer is yes, and that polynomial is the Taylor polynomial. The trick is to **pick a point $a$ where we know everything about $f$** (its value, slope, curvature, …) and build a polynomial that copies all of that information.

## 2. Building it from zero, one layer at a time

We'll use $f(x)=e^x$ around $a=0$ as the running example, because we know $e^0=1$ and every derivative of $e^x$ is $e^x$ again. That means:

$$
f(0)=1,\quad f'(0)=1,\quad f''(0)=1,\quad f'''(0)=1,\ \dots
$$

### Layer 0: match the value

The laziest approximation is a flat line at the right height:

$$
P_0(x)=f(0)=1
$$

At $x=0.1$ this guesses $e^{0.1}\approx 1$. The true value is $1.10517$, so the guess is poor. A constant knows *where* the function is but not *which way it's going*.

### Layer 1: match the slope (the tangent line)

Add a term that tilts the line so its slope equals $f'(0)$:

$$
P_1(x)=f(0)+f'(0)\,x=1+x
$$

Check: $P_1(0)=1$ ✓ and $P_1'(x)=1=f'(0)$ ✓.

At $x=0.1$: $P_1(0.1)=1.1$. Much better (error $\approx 0.005$). This is just the **tangent line**, which is also called the *linear approximation*.

### Layer 2: match the curvature

$e^x$ bends upward, but a line can't bend. Add an $x^2$ term with an unknown coefficient $c_2$:

$$
P_2(x)=1+x+c_2x^2
$$

We want $P_2''(0)=f''(0)=1$. Differentiate twice:

$$
P_2'(x)=1+2c_2x,\qquad P_2''(x)=2c_2
$$

So $2c_2=1$, which gives $c_2=\tfrac12$. **The $\tfrac12$ is not arbitrary**: differentiating $x^2$ twice spits out a factor of $2$, and we have to divide it back out.

$$
P_2(x)=1+x+\frac{x^2}{2}
$$

At $x=0.1$: $P_2(0.1)=1.105$. Error $\approx 0.00017$.

### Layer 3: match the third derivative

Same move. Add $c_3x^3$ and demand $P_3'''(0)=f'''(0)=1$. Differentiating $x^3$ three times gives

$$
x^3\ \to\ 3x^2\ \to\ 6x\ \to\ 6=3!
$$

So $6c_3=1$, which gives $c_3=\tfrac{1}{6}=\tfrac{1}{3!}$.

$$
P_3(x)=1+x+\frac{x^2}{2!}+\frac{x^3}{3!}
$$

At $x=0.1$: $P_3(0.1)=1.1051667$. Error $\approx 0.000004$.

Here is what that looks like. Blue is $e^x$; each dashed curve adds one layer and hugs the blue curve over a wider range:

```desmos-graph
left=-3; right=3;
top=8; bottom=-1;
---
y=e^x|BLUE
y=1|RED|dashed
y=1+x|ORANGE|dashed
y=1+x+\frac{x^2}{2}|GREEN|dashed
y=1+x+\frac{x^2}{2}+\frac{x^3}{6}|PURPLE|dashed
```

## 3. The pattern: where the $n!$ comes from

Look at what happened in every layer. To match the $n$-th derivative we added $c_nx^n$, and differentiating $x^n$ exactly $n$ times gives

$$
\frac{d^n}{dx^n}x^n=n(n-1)(n-2)\cdots 1=n!
$$

All the *lower* powers become $0$ after $n$ derivatives, and all the *higher* powers still contain an $x$, so they vanish at $x=0$. So the only thing that survives is $n!\,c_n$, and we need

$$
n!\,c_n=f^{(n)}(0)\quad\Longrightarrow\quad c_n=\frac{f^{(n)}(0)}{n!}
$$

That's the whole secret. Each coefficient is "the derivative you want to match, divided by the $n!$ that differentiation will produce".

## 4. The general formula

Around a general point $a$ we use powers of $(x-a)$ instead of $x$, so each term vanishes at $x=a$ the same way $x^n$ vanished at $0$:

$$
\boxed{f(x)=\sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x-a)^n=f(a)+f'(a)(x-a)+\frac{f''(a)}{2!}(x-a)^2+\frac{f'''(a)}{3!}(x-a)^3+\cdots}
$$

| Symbol | Meaning |
|---|---|
| $f(x)$ | the function you want to approximate |
| $a$ | the expansion point, where you know $f$ and its derivatives |
| $f^{(n)}(a)$ | the $n$-th derivative evaluated **at $a$** (a plain number) |
| $n!$ | $n$ factorial, which cancels the factor produced by differentiating $(x-a)^n$ |
| $(x-a)^n$ | powers of the distance from the expansion point |

Stopping after the degree-$n$ term gives the **Taylor polynomial** $P_n(x)$. Keeping all terms gives the **Taylor series**.

### Taylor vs. Maclaurin

**Maclaurin series** is just the name for the special case $a=0$:

$$
f(x)=f(0)+f'(0)x+\frac{f''(0)}{2!}x^2+\cdots
$$

**Taylor series** allows any expansion point $a$. You pick $a$ where (1) you know $f$ exactly and (2) close to where you want the answer. The closer $x$ is to $a$, the fewer terms you need.

## 5. Worked example: $e^x$ (Maclaurin)

From Section 2 every coefficient is $\frac{1}{n!}$:

$$
\boxed{e^x=\sum_{n=0}^{\infty}\frac{x^n}{n!}=1+x+\frac{x^2}{2!}+\frac{x^3}{3!}+\frac{x^4}{4!}+\cdots}
$$

**Computing $e^{0.1}$ (close to $a=0$):**

| Terms up to | Partial sum | Error vs. $1.1051709$ |
|---|---|---|
| $x^0$ | $1$ | $0.105$ |
| $x^1$ | $1.1$ | $0.0052$ |
| $x^2$ | $1.105$ | $0.00017$ |
| $x^3$ | $1.1051667$ | $0.0000043$ |
| $x^4$ | $1.1051708$ | $0.0000001$ |

**Computing $e = e^1$ (further from $a=0$):**

| Terms up to | Partial sum |
|---|---|
| $x^0$ | $1$ |
| $x^1$ | $2$ |
| $x^2$ | $2.5$ |
| $x^3$ | $2.6667$ |
| $x^4$ | $2.7083$ |
| $x^5$ | $2.7167$ |
| $x^6$ | $2.71806$ |
| $x^7$ | $2.71825$ |

True value: $e=2.71828\ldots$ It still converges, but it needs more terms because $x=1$ is further from the expansion point. **Distance from $a$ costs you terms.**

## 6. Worked example: $\sin x$ (Maclaurin)

The derivatives of $\sin x$ cycle with period 4:

| Derivative | Value at $x=0$ |
|---|---|
| $f(x)=\sin x$ | $0$ |
| $f'(x)=\cos x$ | $1$ |
| $f''(x)=-\sin x$ | $0$ |
| $f'''(x)=-\cos x$ | $-1$ |
| $f^{(4)}(x)=\sin x$ | $0$ (cycle repeats) |

Plug into the formula. Every even-order term is $0$, and the odd ones alternate $+1,-1,+1,\dots$:

$$
\boxed{\sin x=x-\frac{x^3}{3!}+\frac{x^5}{5!}-\frac{x^7}{7!}+\cdots}
$$

Only odd powers appear because the even-order derivatives are zero at the origin. That fits with $\sin x$ being an odd function; see [[Even and odd functions]].

**Computing $\sin(0.5)$:**

| Terms up to | Partial sum |
|---|---|
| $x$ | $0.5$ |
| $x^3$ | $0.4791667$ |
| $x^5$ | $0.4794271$ |
| $x^7$ | $0.4794255$ |

True value: $0.4794255$. Four nonzero terms give seven correct digits.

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

**Bonus: $\cos x$ for free.** You can repeat the derivative table, or just differentiate the $\sin$ series term by term (allowed inside the interval of convergence):

$$
\cos x=\frac{d}{dx}\sin x=1-\frac{x^2}{2!}+\frac{x^4}{4!}-\cdots
$$

Only even powers appear, which matches $\cos x$ being even. Check: $\cos(0.5)\approx 1-0.125+0.0026=0.8776$; true value $0.87758$.

## 7. Worked example: $\sqrt{x}$ around $a=4$ (a true Taylor series)

Why not use $a=0$ here? Because $f'(x)=\frac{1}{2\sqrt{x}}$ blows up at $0$, so there's no Maclaurin series for $\sqrt x$. So pick a point we know exactly and that's close to the target: $\sqrt 4=2$.

| Derivative | Formula | Value at $a=4$ |
|---|---|---|
| $f$ | $x^{1/2}$ | $2$ |
| $f'$ | $\tfrac12x^{-1/2}$ | $\tfrac14$ |
| $f''$ | $-\tfrac14x^{-3/2}$ | $-\tfrac1{32}$ |
| $f'''$ | $\tfrac38x^{-5/2}$ | $\tfrac3{256}$ |

So

$$
\sqrt x\approx 2+\frac14(x-4)-\frac{1}{64}(x-4)^2+\frac{1}{512}(x-4)^3
$$

(the $\frac{1}{64}$ is $\frac{1/32}{2!}$ and the $\frac{1}{512}$ is $\frac{3/256}{3!}$).

**Computing $\sqrt{4.1}$**, so $x-a=0.1$:

| Terms up to | Partial sum |
|---|---|
| constant | $2$ |
| linear | $2.025$ |
| quadratic | $2.0248438$ |
| cubic | $2.0248457$ |

True value: $2.0248457$. Three corrections, seven digits.

## 8. When the series stops working: convergence

A Taylor *polynomial* always exists if the derivatives exist. But the infinite *series* doesn't always add up to $f(x)$. Sometimes it only works within some distance of $a$, called the **radius of convergence**.

**Example: $\ln(1+x)$.** Its derivatives at $0$ give

$$
\ln(1+x)=x-\frac{x^2}{2}+\frac{x^3}{3}-\frac{x^4}{4}+\cdots\qquad(-1<x\le 1)
$$

| Terms | $x=0.5$ (true $0.40547$) | $x=2$ (true $1.09861$) |
|---|---|---|
| 1 | $0.5$ | $2$ |
| 2 | $0.375$ | $0$ |
| 3 | $0.41667$ | $2.667$ |
| 4 | $0.40104$ | $-1.333$ |
| 5 | $0.40729$ | $5.067$ |
| 6 | $0.40469$ | $-5.6$ |
| 8 | $0.40532$ | $-19.3$ |

At $x=0.5$ the sums settle down to the true value. At $x=2$ they swing wildly and blow up, because the terms $\frac{2^n}{n}$ grow instead of shrinking. The function $\ln 3$ is perfectly fine, but this series just can't reach that far.

In the graph below the polynomials (dashed) track $\ln(1+x)$ (blue) between $-1$ and $1$, then peel away violently past $x=1$:

```desmos-graph
left=-1.5; right=3;
top=3; bottom=-3;
---
y=\ln(1+x)|BLUE
y=x-\frac{x^2}{2}+\frac{x^3}{3}-\frac{x^4}{4}|GREEN|dashed
y=x-\frac{x^2}{2}+\frac{x^3}{3}-\frac{x^4}{4}+\frac{x^5}{5}-\frac{x^6}{6}+\frac{x^7}{7}-\frac{x^8}{8}|PURPLE|dashed
x=1|GRAY|dotted
```

Another example is $\frac{1}{1-x}=1+x+x^2+\cdots$ from the [[Geometric series]] note, which converges only for $|x|<1$. By contrast, $e^x$, $\sin x$ and $\cos x$ converge for **every** $x$, because the $n!$ in the denominator eventually beats any power $x^n$.

## 9. How wrong is the approximation? The remainder

If you stop at degree $n$, the error is the **remainder** $R_n(x)=f(x)-P_n(x)$. The Lagrange form says that for some $c$ between $a$ and $x$:

$$
R_n(x)=\frac{f^{(n+1)}(c)}{(n+1)!}(x-a)^{n+1}
$$

In words, the error looks like "the next term you didn't include", with the derivative evaluated at some unknown point $c$ in between. You don't know $c$, but you can bound it.

**Example 1: checking $e^{0.1}$.** We used terms up to $n=3$. Then $R_3=\frac{e^c}{4!}(0.1)^4$ with $0<c<0.1$, and $e^c<1.11$:

$$
R_3(0.1)<\frac{1.11}{24}(0.1)^4\approx 4.6\times10^{-6}
$$

The actual error was $4.25\times10^{-6}$, so it sits inside the bound ✓.

**Example 2: how many terms for $e$ to 6 decimal places?** With $x=1$, $0<c<1$ and $e^c<3$:

$$
|R_n(1)|<\frac{3}{(n+1)!}
$$

| $n$ | $\frac{3}{(n+1)!}$ |
|---|---|
| 6 | $6.0\times10^{-4}$ |
| 7 | $7.4\times10^{-5}$ |
| 8 | $8.3\times10^{-6}$ |
| 9 | $8.3\times10^{-7}$ |

So $n=9$ (ten terms) guarantees the error is below $10^{-6}$. The $(n+1)!$ grows so fast that the error collapses quickly.

## 10. Building new series from old ones

You rarely need to grind out derivatives. Known series can be substituted, multiplied, differentiated and integrated.

**Substitution.** Replace $x$ with $-x^2$ in the $e^x$ series:

$$
e^{-x^2}=1-x^2+\frac{x^4}{2!}-\frac{x^6}{3!}+\cdots
$$

This matters in probability, because the normal density contains $e^{-x^2/2}$ and **has no antiderivative in elementary functions**. Integrate the series term by term instead:

$$
\int_0^{0.5}e^{-x^2}\,dx\approx 0.5-\frac{0.5^3}{3}+\frac{0.5^5}{10}-\frac{0.5^7}{42}=0.461272
$$

The true value is $0.461281$. This is essentially how normal-distribution tables can be computed.

## 11. Taylor series in probability and beyond

**Poisson probabilities sum to 1.** The Poisson distribution has $P(X=k)=\frac{e^{-\lambda}\lambda^k}{k!}$. Why do these add to $1$? Because the sum is the $e^x$ series in disguise:

$$
\sum_{k=0}^{\infty}\frac{e^{-\lambda}\lambda^k}{k!}=e^{-\lambda}\underbrace{\sum_{k=0}^{\infty}\frac{\lambda^k}{k!}}_{e^{\lambda}}=e^{-\lambda}e^{\lambda}=1
$$

The same trick gives the [[Expected value]]:

$$
E[X]=\sum_{k=1}^{\infty}k\,\frac{e^{-\lambda}\lambda^k}{k!}=\lambda e^{-\lambda}\sum_{k=1}^{\infty}\frac{\lambda^{k-1}}{(k-1)!}=\lambda e^{-\lambda}e^{\lambda}=\lambda
$$

**The delta method (variance of a function).** Suppose $X$ has mean $\mu$ and small variance, and you want $\mathrm{Var}(g(X))$. Linearise $g$ around $\mu$ with the first-order Taylor polynomial:

$$
g(X)\approx g(\mu)+g'(\mu)(X-\mu)\quad\Longrightarrow\quad \mathrm{Var}(g(X))\approx g'(\mu)^2\,\mathrm{Var}(X)
$$

For example, if $\mu=4$, $\mathrm{Var}(X)=0.01$ and $g(x)=\sqrt x$, then $\mathrm{Var}(\sqrt X)\approx\left(\frac14\right)^2(0.01)=0.000625$. See [[Variance and Covariance]].

**Change of variables.** Locally, a smooth transformation behaves like its first-order Taylor term. In several dimensions that linear term is the Jacobian; see [[Jacobian transformation]].

**Optimisation and Newton's method.** The second-order approximation

$$
f(x+\Delta x)\approx f(x)+f'(x)\Delta x+\frac{f''(x)}{2}(\Delta x)^2
$$

describes the local slope (first derivative) and curvature (second derivative). Minimising this parabola is Newton's optimisation method. The first-order version, used to find roots, gives Newton's root-finding step $x_{\text{new}}=x-\frac{f(x)}{f'(x)}$. For $f(x)=x^2-2$ starting at $x=1$:

$$
1\ \to\ 1.5\ \to\ 1.41667\ \to\ 1.414216\ \to\ 1.4142136\ (=\sqrt2)
$$

This is roughly how calculators compute square roots.

Other uses include physics and engineering (small-angle approximation $\sin\theta\approx\theta$ for pendulums) and machine learning (gradient descent is a first-order Taylor step).

## 12. The core intuition

A Taylor polynomial is a function built in layers, each matching one more piece of local information at $a$:

| Term | What it matches | Geometric meaning |
|---|---|---|
| $f(a)$ | value | where the graph is |
| $f'(a)(x-a)$ | slope | which way it's heading |
| $\frac{f''(a)}{2!}(x-a)^2$ | curvature | how it bends |
| $\frac{f'''(a)}{3!}(x-a)^3$ and up | higher derivatives | finer and finer details |

The more derivatives you match, the further from $a$ the polynomial stays accurate, as long as you stay inside the radius of convergence.

## 13. Common mistakes

- **Forgetting the $n!$.** The coefficient is $\frac{f^{(n)}(a)}{n!}$, not just $f^{(n)}(a)$. (Section 3 explains why it must be there.)
- **Plugging in $x$ instead of $a$.** Derivatives are evaluated at the expansion point $a$, so they're constants. Only $(x-a)^n$ contains $x$.
- **Dropping $(x-a)$ when $a\neq0$.** Writing $x^n$ instead of $(x-a)^n$ silently turns it into a Maclaurin series.
- **Ignoring convergence.** The $\ln(1+x)$ series at $x=2$ blows up even though $\ln 3$ is fine (Section 8).
- **Trusting a truncated polynomial far from $a$.** In every graph above, the polynomials eventually peel away from the true curve.
- **Choosing a bad expansion point.** Pick $a$ where $f$ is known exactly and the derivatives exist ($\sqrt x$ at $4$, not at $0$).

## 14. Summary

- Computers only evaluate polynomials, so we approximate $f$ by a polynomial that matches $f$'s value and derivatives at a point $a$.
- Matching the $n$-th derivative forces the coefficient $\frac{f^{(n)}(a)}{n!}$, giving $f(x)=\sum \frac{f^{(n)}(a)}{n!}(x-a)^n$.
- Maclaurin is the special case $a=0$.
- Close to $a$, a few terms are extremely accurate. Further away you need more terms, and outside the radius of convergence the series fails.
- The Lagrange remainder $\frac{f^{(n+1)}(c)}{(n+1)!}(x-a)^{n+1}$ bounds the error.

Standard Maclaurin series worth memorising:

| Function | Series | Converges for |
|---|---|---|
| $e^x$ | $\sum_{n=0}^{\infty}\frac{x^n}{n!}$ | all $x$ |
| $\sin x$ | $\sum_{n=0}^{\infty}\frac{(-1)^n x^{2n+1}}{(2n+1)!}$ | all $x$ |
| $\cos x$ | $\sum_{n=0}^{\infty}\frac{(-1)^n x^{2n}}{(2n)!}$ | all $x$ |
| $\ln(1+x)$ | $\sum_{n=1}^{\infty}\frac{(-1)^{n+1}x^n}{n}$ | $-1<x\le1$ |
| $\frac{1}{1-x}$ | $\sum_{n=0}^{\infty}x^n$ | $\lvert x\rvert<1$ |

**Suggested learning order:** derivatives and factorials → Maclaurin series of $e^x$, $\sin x$, $\cos x$ → general Taylor expansions around $a\neq0$ → convergence → the remainder/error term.

## Related

- [[Geometric series]]: $\frac{1}{1-x}=\sum x^n$ is the simplest Maclaurin series and shows why convergence matters.
- [[Even and odd functions]]: symmetry decides whether a Maclaurin series has only even or only odd powers.
- [[Jacobian transformation]]: the Jacobian is the multivariate first-order Taylor term of a change of variables.
- [[Expected value]]: the Poisson mean falls out of the $e^x$ series.
- [[Variance and Covariance]]: the delta method uses a first-order Taylor approximation.
