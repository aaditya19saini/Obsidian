# General normal distribution PDF

The normal distribution is a bell-shaped continuous distribution. Its PDF has two jobs: the exponential term controls the bell's shape, while the constant in front rescales the curve so its total area is exactly $1$.

The general form is obtained in two small steps:

1. Normalize the standard bell $e^{-z^2/2}$.
2. Shift it by the mean and stretch it by the standard deviation.

## Toy example: $X \sim \mathcal{N}(10, 2^2)$

Here the center is $10$ and the standard deviation is $2$. Therefore,

$$
f_X(x) = \frac{1}{2\sqrt{2\pi}}
\exp\!\left(-\frac{(x-10)^2}{2\cdot 2^2}\right)
$$

- $x-10$ measures distance from the center.
- Dividing by $2$ puts that distance in standard-deviation units.
- Squaring makes both sides of the center behave symmetrically.
- The factor $1/2$ compensates for the horizontal stretching.

The probability of an interval is the area under this curve, as explained in [[Probability Density Function (PDF)]].

## Standard normal PDF

Let $Z \sim \mathcal{N}(0,1)$. Symmetry suggests the bell has the form

$$
f_Z(z) = C e^{-z^2/2},
$$

where $C$ is chosen so that the total area is $1$:

$$
1 = \int_{-\infty}^{\infty} C e^{-z^2/2}\,dz
  = C\int_{-\infty}^{\infty} e^{-z^2/2}\,dz.
$$

So the key task is evaluating the Gaussian integral

$$
I = \int_{-\infty}^{\infty} e^{-z^2/2}\,dz.
$$

## Deriving the Gaussian integral

The integral is difficult in one dimension, but its square becomes a two-dimensional area integral:

$$
I^2
= \left(\int_{-\infty}^{\infty} e^{-x^2/2}\,dx\right)
  \left(\int_{-\infty}^{\infty} e^{-y^2/2}\,dy\right)
$$

$$
= \iint_{\mathbb{R}^2} e^{-(x^2+y^2)/2}\,dx\,dy.
$$

Use polar coordinates:

$$
x=r\cos\theta, \qquad y=r\sin\theta,
$$

$$
x^2+y^2=r^2, \qquad dx\,dy=r\,dr\,d\theta.
$$

The Jacobian factor $r$ is the area-scaling term from [[Jacobian transformation]]. Thus,

$$
I^2
= \int_0^{2\pi}\int_0^\infty e^{-r^2/2}r\,dr\,d\theta.
$$

Use $u=r^2/2$, so $du=r\,dr$:

$$
I^2
= \int_0^{2\pi}d\theta\int_0^\infty e^{-u}\,du
= 2\pi\cdot 1
= 2\pi.
$$

Since $I>0$,

$$
I=\sqrt{2\pi}.
$$

Therefore,

$$
1=C\sqrt{2\pi}
\quad\Longrightarrow\quad
\boxed{C=\frac{1}{\sqrt{2\pi}}}.
$$

The standard normal PDF is

$$
\boxed{f_Z(z)=\frac{1}{\sqrt{2\pi}}e^{-z^2/2}}.
$$

## From standard normal to general normal

Let

$$
X=\mu+\sigma Z, \qquad \sigma>0,
$$

where $Z\sim\mathcal{N}(0,1)$. Equivalently,

$$
Z=\frac{X-\mu}{\sigma}.
$$

The transformation stretches every horizontal length by $\sigma$. Density must therefore shrink by $1/\sigma$ so the area remains $1$:

$$
f_X(x)
=f_Z\!\left(\frac{x-\mu}{\sigma}\right)
\left|\frac{d}{dx}\frac{x-\mu}{\sigma}\right|
$$

$$
=\frac{1}{\sqrt{2\pi}}
\exp\!\left(-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2\right)
\frac{1}{\sigma}.
$$

Hence the general normal PDF is

$$
\boxed{
f_X(x)=\frac{1}{\sigma\sqrt{2\pi}}
\exp\!\left(-\frac{(x-\mu)^2}{2\sigma^2}\right),
\qquad -\infty<x<\infty,
\quad \sigma>0
}
$$

## What each part means

| Part | Meaning |
|---|---|
| $\mu$ | Mean and center of the bell |
| $\sigma$ | Standard deviation and horizontal spread |
| $1/(\sigma\sqrt{2\pi})$ | Normalizing height; keeps total area equal to $1$ |
| $(x-\mu)^2$ | Squared distance from the center |
| $2\sigma^2$ | Scales squared distance in variance units |
| $e^{-\text{distance}^2/2}$ | Makes distant values decay smoothly and symmetrically |

The notation is conventionally $X\sim\mathcal{N}(\mu,\sigma^2)$: the second parameter is the **variance**, not the standard deviation. See the notation warning in [[Expected value]].

## Why the formula is normalized

Substitute $z=(x-\mu)/\sigma$, so $dx=\sigma\,dz$:

$$
\int_{-\infty}^{\infty} f_X(x)\,dx
=\int_{-\infty}^{\infty}
\frac{1}{\sigma\sqrt{2\pi}}e^{-z^2/2}\,\sigma\,dz
=\frac{1}{\sqrt{2\pi}}I
=1.
$$

The $1/\sigma$ in front and the horizontal substitution by $\sigma$ cancel exactly.

## Common mistakes

- Writing $1/(\sigma^2\sqrt{2\pi})$ in front. Density rescales by $1/\sigma$, not $1/\sigma^2$.
- Using $\sigma$ as the second parameter of $\mathcal{N}(\mu,\sigma^2)$ while treating it as the variance.
- Forgetting the square on $(x-\mu)$, which would destroy symmetry around $\mu$.
- Treating $f_X(x)$ as $P(X=x)$; probabilities come from integrating the PDF over an interval.

## Related notes

- [[Probability Density Function (PDF)]] — explains why the normal curve's area, rather than its point height, gives probability.
- [[Expected value]] — uses the standard normal PDF to compute means and moments.
- [[Variance and Covariance]] — explains why the spread parameter is the variance $\sigma^2$.
- [[Jacobian transformation]] — supplies the $r$ factor in the Gaussian integral and the $1/\sigma$ factor under rescaling.
- [[Box-Muller transform]] — uses the two-dimensional Gaussian density derived from the standard normal PDF.
- [[Even and odd functions]] — gives symmetry shortcuts for centered normal distributions.
