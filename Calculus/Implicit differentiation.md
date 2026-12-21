---
tags: [differential]
---

# Implicit Differentiation

Sometimes you can't (or don't want to) solve for $y$ before differentiating, as with $y + \sin y + \cos x = 0$.

**Implicit differentiation** skips that step. Differentiate both sides with respect to $x$ as they stand, and treat $y$ as some unknown function $y(x)$.

The whole trick is one rule: **every time you differentiate something containing $y$, the chain rule throws out a factor of $y'$.**

## 1. Toy example: the circle $x^2 + y^2 = 25$

This isn't a single function: it's the top half $y = \sqrt{25 - x^2}$ glued to the bottom half. Implicit differentiation handles both halves at once.

Differentiate both sides with respect to $x$:

$$
\frac{d}{dx}(x^2) + \frac{d}{dx}(y^2) = \frac{d}{dx}(25)
$$

$$
2x + 2y\,y' = 0
$$

The $y^2$ term picked up a $y'$, because $y^2$ is "(something)$^2$" with something $= y(x)$.

**Solve for $y'$:**

$$
\boxed{y' = -\frac{x}{y}}
$$

**Check at $(3, 4)$:** the slope is $-\tfrac{3}{4}$. The radius to $(3,4)$ has slope $\tfrac{4}{3}$, and the tangent must be perpendicular to it: $\tfrac{4}{3} \cdot \left(-\tfrac{3}{4}\right) = -1$. ✓

```desmos-graph
left=-7; right=7;
top=7; bottom=-7;
---
x^2+y^2=25|BLUE
y-4=-\frac{3}{4}(x-3)|ORANGE
y=\frac{4}{3}x|GRAY|dashed
(3,4)|BLACK
```

---

## 2. The recipe

1. **Differentiate every term** of both sides with respect to $x$.
2. **Attach $y'$** whenever you differentiate a term containing $y$ (chain rule).
3. **Collect** all $y'$ terms on one side and everything else on the other.
4. **Factor out $y'$** and divide.

The chain-rule pieces you'll use most:

| Term | $\dfrac{d}{dx}$ of it | Why |
| :--- | :--- | :--- |
| $y$ | $y'$ | $y$ is a function of $x$ |
| $y^n$ | $n y^{n-1}\,y'$ | power rule, then the chain-rule factor |
| $\sin y$ | $\cos y\cdot y'$ | outer derivative times inner derivative |
| $e^y$ | $e^y\,y'$ | same pattern |
| $xy$ | $y + x\,y'$ | **product rule**: both factors vary |

---

## 3. Worked example: $y + \sin y + \cos x = 0$

Differentiate term by term:

$$
y' + \cos y\cdot y' - \sin x = 0
$$

Collect the $y'$ terms (**factor out $y'$**):

$$
y'(1 + \cos y) = \sin x
$$

$$
\boxed{\frac{dy}{dx} = \frac{\sin x}{1 + \cos y}}, \qquad \cos y \neq -1
$$

**The answer may contain $y$.** That's normal: the slope depends on which point of the curve you're at, and you need both coordinates to name a point.

> [!example]- Additional example: a product term, $x^2 y + y^3 = 10$
> The $x^2 y$ term needs the **product rule**:
>
> $$
> \underbrace{2x\,y + x^2\,y'}_{\text{product rule}} + 3y^2\,y' = 0
> $$
>
> Collect and factor:
>
> $$
> y'(x^2 + 3y^2) = -2xy
> $$
>
> $$
> \boxed{y' = -\frac{2xy}{x^2 + 3y^2}}
> $$

> [!proof]- Shortcut: $y' = -F_x / F_y$
> Write the curve as $F(x, y) = 0$. Differentiating along the curve gives
>
> $$
> F_x + F_y\,y' = 0 \quad\Longrightarrow\quad \boxed{y' = -\frac{F_x}{F_y}}, \qquad F_y \neq 0
> $$
>
> Here $F_x$ and $F_y$ are partial derivatives: differentiate with respect to one variable and hold the other constant.
>
> Check with §3: $F = y + \sin y + \cos x$ gives $F_x = -\sin x$ and $F_y = 1 + \cos y$, so $y' = \dfrac{\sin x}{1 + \cos y}$. ✓

> [!question]- Quick sanity check
> Find $y'$ for $e^y = x$.
>
> **Answer:** $e^y\,y' = 1$, so $y' = e^{-y} = \tfrac{1}{x}$. That's the derivative of $\ln x$, which is right, because $e^y = x$ means $y = \ln x$.

---

## Common mistakes

- **Dropping the $y'$:** writing $\frac{d}{dx}\sin y = \cos y$. It's $\cos y\cdot y'$. This is *the* implicit-differentiation error.
- **Forgetting the product rule on mixed terms:** $\frac{d}{dx}(xy) = y + xy'$, not $y'$ or $1\cdot y'$.
- **Differentiating the constant side wrong:** $\frac{d}{dx}(25) = 0$, but a non-constant right side like $x^2$ must also be differentiated.
- **Ignoring where $y'$ blows up:** where the denominator is $0$ (like $y = 0$ on the circle), the tangent is vertical and $y'$ doesn't exist.

## Related notes

- [[Parametric differentiation]] — the other way to get $dy/dx$ without writing $y = f(x)$. There, both $x$ and $y$ depend on a third variable $t$.
- [[u-substitution]] — built on the same chain rule. Here it attaches $y'$, and there it's run backwards to undo it.

## Recall prompts

- Implicit differentiation: differentiate with respect to what, and how do you treat $y$?::Both sides with respect to $x$; treat $y$ as an unknown function $y(x)$
- Why does $\frac{d}{dx}\sin y$ pick up a $y'$?::Chain rule: outer derivative $\cos y$ times inner derivative $y'$
- $\frac{d}{dx}\left(y^3\right)$?::$3y^2\,y'$
- $\frac{d}{dx}(xy)$?::$y + x\,y'$ (product rule)
- Slope of $x^2 + y^2 = 25$ by implicit differentiation?::$y' = -\dfrac{x}{y}$
- $\frac{dy}{dx}$ for $y + \sin y + \cos x = 0$?::$\dfrac{\sin x}{1 + \cos y}$
- Shortcut for $y'$ on a curve $F(x, y) = 0$?::$y' = -\dfrac{F_x}{F_y}$, valid where $F_y \neq 0$
- Where is $y'$ undefined on $x^2 + y^2 = 25$, and what does it mean geometrically?::At $(\pm 5, 0)$, where $y = 0$: the tangent is vertical
- Why may an implicit derivative contain $y$ as well as $x$?::The slope depends on the point, and naming a point on the curve needs both coordinates
