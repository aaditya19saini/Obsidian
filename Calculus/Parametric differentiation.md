---
tags: [differential]
---

# Parametric Differentiation

Sometimes a curve is given by a third variable instead of $y = f(x)$: $x = x(t)$ and $y = y(t)$. Think of $t$ as time and $(x(t), y(t))$ as a moving point.

You still want the slope $\frac{dy}{dx}$. **Don't eliminate $t$.** Differentiate each coordinate with respect to $t$ and divide:

$$
\boxed{\frac{dy}{dx} = \frac{dy/dt}{dx/dt}}, \qquad \frac{dx}{dt} \neq 0
$$

**Why it works:** in a short time $dt$, the point moves $dx$ sideways and $dy$ up. The slope is rise over run, and the $dt$'s cancel.

## 1. Toy example: the circle $x = 5\cos t,\ y = 5\sin t$

$$
\frac{dx}{dt} = -5\sin t, \qquad \frac{dy}{dt} = 5\cos t
$$

$$
\frac{dy}{dx} = \frac{5\cos t}{-5\sin t} = \boxed{-\cot t}
$$

**Check:** at the point $(3, 4)$ we have $\cos t = \tfrac35$ and $\sin t = \tfrac45$, so the slope is $-\tfrac{3/5}{4/5} = -\tfrac34$. That's the same answer as $-x/y$ from [[Implicit differentiation]] on $x^2 + y^2 = 25$. ✓

---

## 2. The recipe

1. **Simplify** $x(t)$ and $y(t)$ first (log rules, trig identities). This often saves most of the algebra.
2. **Differentiate each** with respect to $t$, using the chain rule wherever the argument isn't plain $t$.
3. **Divide** $\dfrac{dy/dt}{dx/dt}$ and simplify.

| Symbol | Meaning |
| :--- | :--- |
| $t$ (or $\theta$) | the **parameter**, a third variable that both coordinates depend on |
| $dx/dt$ | horizontal speed of the moving point |
| $dy/dt$ | vertical speed of the moving point |
| $dx/dt = 0$ | the point momentarily moves straight up or down, so the tangent is **vertical** |

---

## 3. Worked example: $x = a\left\{\cos t + \tfrac12\log\tan^2\tfrac{t}{2}\right\},\ y = a\sin t$

**Step 1: simplify $x$.** Since $\log u^2 = 2\log u$, the $\tfrac12$ cancels the 2:

$$
x = a\left\{\cos t + \log\tan\tfrac{t}{2}\right\}
$$

**Step 2: differentiate $x$.** The log term needs the chain rule twice: once for $\log(\cdot)$ and once for the half-angle $t/2$.

$$
\frac{dx}{dt} = a\left\{-\sin t + \frac{1}{\tan(t/2)}\cdot\sec^2\tfrac{t}{2}\cdot\tfrac12\right\}
$$

The second term collapses to $\dfrac{1}{\sin t}$ (algebra folded below), so:

$$
\frac{dx}{dt} = a\left\{\frac{1}{\sin t} - \sin t\right\} = a\,\frac{1 - \sin^2 t}{\sin t} = a\,\frac{\cos^2 t}{\sin t}
$$

> [!proof]- Why $\dfrac{1}{\tan(t/2)}\sec^2\tfrac{t}{2}\cdot\tfrac12 = \dfrac{1}{\sin t}$
> Rewrite everything in sin and cos:
>
> $$
> \frac{\cos(t/2)}{\sin(t/2)}\cdot\frac{1}{\cos^2(t/2)}\cdot\frac12 = \frac{1}{2\sin(t/2)\cos(t/2)}
> $$
>
> One $\cos(t/2)$ cancels. Now use the **double-angle identity** $\sin t = 2\sin\tfrac{t}{2}\cos\tfrac{t}{2}$:
>
> $$
> \frac{1}{2\sin(t/2)\cos(t/2)} = \frac{1}{\sin t}
> $$
>
> Spotting this identity is the key move in the whole problem.

**Step 3: differentiate $y$.**

$$
\frac{dy}{dt} = a\cos t
$$

**Step 4: divide.**

$$
\frac{dy}{dx} = \frac{a\cos t}{a\,\dfrac{\cos^2 t}{\sin t}} = \frac{\cos t\,\sin t}{\cos^2 t} = \boxed{\tan t}
$$

> [!example]- Additional example: the cycloid $x = a(\theta - \sin\theta),\ y = a(1 - \cos\theta)$
> $$
> \frac{dx}{d\theta} = a(1 - \cos\theta), \qquad \frac{dy}{d\theta} = a\sin\theta
> $$
>
> $$
> \frac{dy}{dx} = \frac{\sin\theta}{1 - \cos\theta}
> $$
>
> Use the half-angle identities $\sin\theta = 2\sin\tfrac\theta2\cos\tfrac\theta2$ and $1 - \cos\theta = 2\sin^2\tfrac\theta2$:
>
> $$
> \frac{dy}{dx} = \frac{2\sin\tfrac\theta2\cos\tfrac\theta2}{2\sin^2\tfrac\theta2} = \boxed{\cot\tfrac{\theta}{2}}
> $$

---

## 4. Second derivative

$\frac{dy}{dx}$ is itself a function of $t$. Apply the same "divide by $dx/dt$" rule to it:

$$
\boxed{\frac{d^2y}{dx^2} = \frac{\dfrac{d}{dt}\!\left(\dfrac{dy}{dx}\right)}{dx/dt}}
$$

**Cycloid:** $\frac{d}{d\theta}\cot\tfrac\theta2 = -\tfrac12\csc^2\tfrac\theta2$. Divide by $\frac{dx}{d\theta} = 2a\sin^2\tfrac\theta2$:

$$
\frac{d^2y}{dx^2} = -\frac{1}{4a\sin^4(\theta/2)}
$$

> [!question]- Quick sanity check
> For $x = t^2,\ y = t^3$, find $\frac{dy}{dx}$ and $\frac{d^2y}{dx^2}$.
>
> **Answer:** $\frac{dy}{dx} = \frac{3t^2}{2t} = \frac32 t$, then $\frac{d^2y}{dx^2} = \frac{3/2}{2t} = \frac{3}{4t}$. It is **not** $\frac{6t}{2} = 3t$.

---

## Common mistakes

- **Second derivative as a ratio of second derivatives:** $\frac{d^2y}{dx^2} \neq \frac{d^2y/dt^2}{d^2x/dt^2}$. Differentiate $\frac{dy}{dx}$ with respect to $t$, then divide by $\frac{dx}{dt}$ once.
- **Flipping the fraction:** it's $\dfrac{dy/dt}{dx/dt}$, with $y$ on top. Writing $\dfrac{dx/dt}{dy/dt}$ gives $\frac{dx}{dy}$ instead.
- **Missing the inner chain-rule factor:** $\frac{d}{dt}\tan\tfrac t2 = \tfrac12\sec^2\tfrac t2$, not $\sec^2\tfrac t2$.
- **Grinding before simplifying:** collapse $\tfrac12\log\tan^2$ to $\log\tan$ (and look for double-angle identities) *before* differentiating.

## Related notes

- [[Implicit differentiation]] — another way to get $dy/dx$ when $y = f(x)$ isn't handy. The circle gives the same slope by both methods.
- [[u-substitution]] — the same chain rule $\frac{dy}{dt} = \frac{dy}{dx}\frac{dx}{dt}$ that this formula rearranges.
- [[Change of variables in multiple integrals]] — the multivariable version of "describe things through a new variable", where derivative ratios become a Jacobian.
- [[Math notes for long-term memory]] — uses this note as the worked example of writing recall prompts.

## Recall prompts

- Parametric $\frac{dy}{dx}$ formula?::$\dfrac{dy/dt}{dx/dt}$
- Why can you divide $dy/dt$ by $dx/dt$?::Chain rule: $\frac{dy}{dt} = \frac{dy}{dx}\cdot\frac{dx}{dt}$
- When is a parametric tangent vertical?::$dx/dt = 0$ (with $dy/dt \neq 0$)
- Parametric $\frac{d^2y}{dx^2}$: differentiate what, divide by what?::$\frac{d}{dt}\!\left(\frac{dy}{dx}\right)$, divided by $\frac{dx}{dt}$ once
- Counterexample to $\frac{d^2y}{dx^2} = \frac{d^2y/dt^2}{d^2x/dt^2}$?::$x = t^2,\ y = t^3$ gives $\frac{3}{4t}$, not $3t$
- First move before differentiating $x = a\{\cos t + \tfrac12\log\tan^2\tfrac t2\}$?::Use $\log u^2 = 2\log u$, so $x = a\{\cos t + \log\tan\tfrac t2\}$
- $\frac{d}{dt}\tan\frac t2$?::$\tfrac12\sec^2\frac t2$ (inner chain-rule factor $\tfrac12$)
- Identity that collapses $\frac{1}{2\sin(t/2)\cos(t/2)}$?::$\sin t = 2\sin\frac t2\cos\frac t2$, so it equals $\frac{1}{\sin t}$
- $\frac{dy}{dx}$ for $x = a\{\cos t + \log\tan\tfrac t2\},\ y = a\sin t$?::$\tan t$
- $\frac{dy}{dx}$ for the cycloid $x = a(\theta - \sin\theta),\ y = a(1 - \cos\theta)$?::$\cot\frac\theta2$
