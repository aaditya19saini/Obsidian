# Rayleigh Distribution

The Rayleigh distribution describes the **distance from the origin** when a point is formed from two independent, equally spread, zero-centred Gaussian coordinates. It appears whenever direction is discarded and only the magnitude remains, such as the size of a two-dimensional measurement error.

Imagine repeated dart throws aimed at the centre of a board. Let $X$ be the horizontal miss and $Y$ the vertical miss. If these errors are independent Gaussian variables with the same spread, the distance $R=\sqrt{X^2+Y^2}$ is Rayleigh distributed.

## Definition and intuition

Let

$$
X,Y\overset{\text{i.i.d.}}{\sim}\mathcal{N}(0,\sigma^2),\qquad \sigma>0.
$$

Define the radial distance

$$
R=\sqrt{X^2+Y^2}.
$$

Then

$$
\boxed{R\sim\operatorname{Rayleigh}(\sigma)}
$$

Here $R$ is nonnegative, and $\sigma$ is the scale of either Gaussian coordinate. The two-dimensional Gaussian is isotropic: its density depends only on distance from the origin, not direction.

## Probability density function (PDF)

For $r\geq 0$, the Rayleigh PDF is

$$
\boxed{f_R(r)=\frac{r}{\sigma^2}e^{-r^2/(2\sigma^2)}}.
$$

For $r<0$, $f_R(r)=0$. The symbols mean:

- $r$: a possible radial distance.
- $\sigma$: the standard deviation of each Gaussian coordinate $X$ and $Y$.
- $r/\sigma^2$: the radial geometry contribution.
- $e^{-r^2/(2\sigma^2)}$: the Gaussian decay with distance.

### Why the PDF has a factor of $r$

At radius $r$, the two-dimensional Gaussian density is

$$
g(x,y)=\frac{1}{2\pi\sigma^2}e^{-(x^2+y^2)/(2\sigma^2)}
=\frac{1}{2\pi\sigma^2}e^{-r^2/(2\sigma^2)}.
$$

A thin circular ring of radius $r$ and thickness $dr$ has area approximately $2\pi r\,dr$. Multiplying the density by this ring area gives the probability of landing at a distance between $r$ and $r+dr$:

$$
f_R(r)\,dr
=\frac{1}{2\pi\sigma^2}e^{-r^2/(2\sigma^2)}\,2\pi r\,dr.
$$

So the ring's probability density in the radial coordinate is

$$
\boxed{f_R(r)=\frac{r}{\sigma^2}e^{-r^2/(2\sigma^2)}}.
$$

The factor $r$ comes from the growing circumference of rings farther from the origin. The exponential factor pushes probability back down at large distances. Their competition creates the PDF's single peak.

## Cumulative distribution function (CDF)

For $r\geq 0$, the CDF accumulates the density from $0$ through $r$:

$$
F_R(r)=\int_0^r\frac{t}{\sigma^2}e^{-t^2/(2\sigma^2)}\,dt.
$$

Use the substitution $u=t^2/(2\sigma^2)$, so $du=(t/\sigma^2)\,dt$ (see [[u-substitution]]):

$$
F_R(r)=\int_0^{r^2/(2\sigma^2)}e^{-u}\,du
=1-e^{-r^2/(2\sigma^2)}.
$$

Thus

$$
\boxed{
F_R(r)=
\begin{cases}
0, & r<0,\\
1-e^{-r^2/(2\sigma^2)}, & r\geq0.
\end{cases}}
$$

The CDF gives $P(R\leq r)$. Its complement is especially simple:

$$
P(R>r)=e^{-r^2/(2\sigma^2)},\qquad r\geq0.
$$

## Shape and useful properties

The distribution is positively skewed and asymmetric. Its PDF starts at zero, rises as the number of available points on each circular ring grows, then falls as the Gaussian density decays.

| Property | Value |
| :--- | :--- |
| Support | $[0,\infty)$ |
| Parameter | $\sigma>0$ (scale) |
| Mean | $\sigma\sqrt{\pi/2}$ |
| Variance | $\frac{4-\pi}{2}\sigma^2$ |
| Mode | $\sigma$ |
| Median | $\sigma\sqrt{2\ln 2}$ |
| MGF existence | All real $t$ |
| Skewness | Approximately $0.631$ |

When $\sigma=1$, the standard Rayleigh PDF and CDF are $f_R(r)=r e^{-r^2/2}$ and $F_R(r)=1-e^{-r^2/2}$ for $r\geq0$.

## Connections to other distributions

These identities follow from squaring the radial distance or applying the inverse CDF:

- **Two Gaussian coordinates:** If $X,Y\overset{\text{i.i.d.}}{\sim}\mathcal{N}(0,\sigma^2)$, then $\sqrt{X^2+Y^2}\sim\operatorname{Rayleigh}(\sigma)$.
- **Chi-squared:** If $R\sim\operatorname{Rayleigh}(\sigma)$, then $R^2/\sigma^2\sim\chi^2_2$.
- **Exponential:** $R^2/(2\sigma^2)\sim\operatorname{Exp}(1)$, where $1$ is the rate.
- **Uniform sampling:** If $U\sim\operatorname{Uniform}(0,1)$, then $\sigma\sqrt{-2\ln U}\sim\operatorname{Rayleigh}(\sigma)$.
- **Weibull:** The Rayleigh distribution is a Weibull distribution with shape $k=2$ and scale $\lambda=\sqrt{2}\,\sigma$.

In particular, for standard normal $Z_1,Z_2$, $Z_1^2+Z_2^2\sim\chi^2_2$, $\sqrt{Z_1^2+Z_2^2}\sim\operatorname{Rayleigh}(1)$, and $(Z_1^2+Z_2^2)/2\sim\operatorname{Exp}(1)$.

## Applications

- Magnitude of two-dimensional measurement errors, when horizontal and vertical errors are independent with the same Gaussian spread.
- Wind-speed models under assumptions that the two perpendicular wind components are independent, centred, and equally variable.
- Wireless communication models for signal fading, and ocean-wave amplitude models under suitable assumptions.
- Magnitude of a complex Gaussian variable, by treating its real and imaginary parts as the two Gaussian coordinates.

## Common mistakes

- **Using the formula for negative values:** The support is $r\geq0$; set the PDF to zero and the CDF to zero for $r<0$.
- **Treating the PDF value as a probability:** Probabilities are areas under the PDF; the CDF gives accumulated probability.
- **Dropping the radial factor $r$:** The two-dimensional Gaussian density alone is not the density of its radius. Circular rings have area proportional to $r$.
- **Confusing scale conventions:** Here $\sigma$ is the standard deviation of each Gaussian component; the equivalent Weibull scale is $\sqrt{2}\sigma$.

## Related notes

- [[Probability Density Function (PDF)]] — explains how a density differs from point probability and how integration gives interval probabilities.
- [[Box-Muller transform]] — uses the radius of two standard Gaussian coordinates, which follows the standard Rayleigh distribution.
- [[Jacobian transformation]] — the polar-coordinate area factor is the analytic counterpart of the circular-ring factor used in the derivation.
- [[Change of variables in multiple integrals]] — $dA = r\,dr\,d\theta$ is exactly the ring area $2\pi r\,dr$ once $\theta$ is integrated out.
- [[u-substitution]] — the CDF integral collapses via $u = t^2/(2\sigma^2)$.
- [[General normal distribution PDF]] — gives the Gaussian coordinate density from which the Rayleigh radial density is derived.
