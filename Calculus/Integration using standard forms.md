---
tags: [integral]
aliases: [Integration using some particular functions]
---
# Integration using standard forms

Two fractions can have the same denominator and completely different antiderivatives. Check the numerator before choosing a formula.

## What difference does $2x$ make?

| Integral | What to notice | Antiderivative |
|---|---|---|
| $\int\frac{2x}{1+x^2}\,dx$ | $2x$ differentiates out of $1+x^2$ | $\ln(1+x^2)+C$ |
| $\int\frac{1}{1+x^2}\,dx$ | The fraction is the derivative of $\arctan x$ | $\arctan x+C$ |

In the first row, set $u=1+x^2$. Then $2x\,dx=du$, leaving $\int du/u$.

In the second row, the same substitution leaves a missing factor of $2x$. Recognizing the inverse tangent avoids that problem.

## The logarithmic pattern

On any interval where $f$ is differentiable and nonzero,

$$
\boxed{\int\frac{f'(x)}{f(x)}\,dx=\ln|f(x)|+C}.
$$

The numerator can be a **constant multiple** of the derivative. Pull that constant outside first.

> [!example]- Where is the logarithm hiding in $\tan x$?
> $$
> \begin{aligned}
> \int\tan x\,dx
> &=\int\frac{\sin x}{\cos x}\,dx\\
> &=-\int\frac{du}{u}\\
> &=-\ln|\cos x|+C.
> \end{aligned}
> $$
> Here $u=\cos x$, so its derivative supplies the minus sign.

## Recognizing inverse trigonometric forms

For a constant $a>0$, look for the sign and the square root.

$$
\boxed{\int\frac{dx}{a^2+x^2}=\frac1a\arctan\frac{x}{a}+C}
$$

$$
\boxed{\int\frac{dx}{\sqrt{a^2-x^2}}=\arcsin\frac{x}{a}+C}
\qquad (|x|<a)
$$

> [!proof]- Why does only the first formula have $1/a$ outside?
> Set $x=au$, so $dx=a\,du$.
> $$
> \frac{a\,du}{a^2(1+u^2)}=\frac1a\frac{du}{1+u^2}.
> $$
> Under the square root, the factor $a^2$ comes out as $a$ and cancels.
> $$
> \frac{a\,du}{a\sqrt{1-u^2}}=\frac{du}{\sqrt{1-u^2}}.
> $$

## Common mistakes

- A factor depending on $x$ cannot be pulled outside like a constant.
- Keep the absolute value in $\ln|f(x)|$ unless you know $f(x)>0$.

## Related notes

- [[u-substitution]] — renaming the denominator explains the logarithmic pattern.
- [[Integration using trigonometric identities]] — an identity can reveal a familiar derivative.
- [[Integration by partial fractions]] — splitting a fraction can expose several standard forms.

*UMA006 Lecture 10, pp. 6–7 (logarithmic pattern) · Thomas’ Calculus §8.1 (standard forms)*
