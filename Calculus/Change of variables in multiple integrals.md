---
tags: [integral]
---

# Change of Variables in Multiple Integrals

Some integrals are miserable on a square $(x, y)$ grid but trivial on a curved grid, such as circles and rays in **polar coordinates**.

Switching grids is allowed, as long as you multiply by the **Jacobian determinant**: the factor that says how much area each little cell of the new grid covers.

## 1. Toy example: area of a disk of radius $3$

In polar coordinates the disk is just $0 \le r \le 3$, $0 \le \theta \le 2\pi$: a rectangle in the $(r, \theta)$ plane.

- **Naive (wrong):** $\int_0^{2\pi}\int_0^3 dr\,d\theta = 3 \cdot 2\pi = 6\pi$.
- **With the Jacobian $r$ (right):**
  $$
  \int_0^{2\pi}\int_0^3 r\,dr\,d\theta = 2\pi \cdot \frac{9}{2} = 9\pi = \pi(3)^2 \quad ✓
  $$

**Why $r$?** A polar cell spanning $dr$ and $d\theta$ has sides $dr$ (radial) and $r\,d\theta$ (arc length). Cells far from the origin are wider, so

$$
\boxed{dA = dx\,dy = r\,dr\,d\theta}
$$

---

## 2. General formula

If $(x, y) = T(u, v)$ is a smooth one-to-one map from region $S$ onto region $R$:

$$
\boxed{\iint_R f(x, y)\,dx\,dy = \iint_S f\big(x(u,v),\, y(u,v)\big)\,\left|\det \frac{\partial(x, y)}{\partial(u, v)}\right|\,du\,dv}
$$

where the **Jacobian matrix** is

$$
\frac{\partial(x, y)}{\partial(u, v)} = \begin{pmatrix} \dfrac{\partial x}{\partial u} & \dfrac{\partial x}{\partial v} \\[2mm] \dfrac{\partial y}{\partial u} & \dfrac{\partial y}{\partial v} \end{pmatrix}
$$

| Symbol | Meaning |
| :--- | :--- |
| $T$ | map from new coordinates $(u, v)$ to old $(x, y)$ |
| $S$ | the region described in new coordinates |
| $\lvert\det J\rvert$ | local area-scaling: a $du \times dv$ cell maps to a patch of area $\lvert\det J\rvert\,du\,dv$ |

In 1D this is exactly [[u-substitution]], where $|\det J|$ is just $|g'(u)|$. In 3D it's the same formula with a $3 \times 3$ determinant.

> [!proof]- Derivation: the polar Jacobian
> With $x = r\cos\theta$ and $y = r\sin\theta$:
>
> $$
> \det\frac{\partial(x, y)}{\partial(r, \theta)} = \det\begin{pmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{pmatrix}
> $$
>
> Expand the $2 \times 2$ determinant:
>
> $$
> = r\cos^2\theta + r\sin^2\theta = r(\cos^2\theta + \sin^2\theta) = r
> $$
>
> Since $r \ge 0$, $|\det J| = r$.
>
> **Why a determinant measures area:** near a point, $T$ acts like its linear approximation $J$ (the multivariable first-order [[Taylor series|Taylor]] term). A linear map sends the unit square to a parallelogram of area $|\det J|$.

---

## 3. Canonical example: $\iint_{x^2 + y^2 \le 1} e^{-(x^2 + y^2)}\,dA$

In $(x, y)$ this is hopeless: $e^{-x^2}$ has no elementary antiderivative.

In polar coordinates $x^2 + y^2 = r^2$, and the disk becomes $0 \le r \le 1$, $0 \le \theta \le 2\pi$:

$$
\int_0^{2\pi}\int_0^1 e^{-r^2}\,r\,dr\,d\theta
$$

The Jacobian $r$ is exactly the derivative of $r^2$ (up to $\frac12$), so [[u-substitution]] with $u = r^2$, $du = 2r\,dr$ finishes it:

$$
= 2\pi \cdot \frac12\int_0^1 e^{-u}\,du = \pi\left(1 - e^{-1}\right) \approx 1.986
$$

Push the radius to $\infty$ and you get $\pi$: that is the [[Gaussian integral]].

> [!example]- Additional example: common Jacobians
> | Coordinates | Map | $\lvert\det J\rvert$ |
> | :--- | :--- | :---: |
> | Polar (2D) | $x = r\cos\theta,\ y = r\sin\theta$ | $r$ |
> | Linear | $\mathbf{x} = A\mathbf{u} + \mathbf{b}$ | $\lvert\det A\rvert$ |
> | Cylindrical (3D) | $x = r\cos\theta,\ y = r\sin\theta,\ z = z$ | $r$ |
> | Spherical (3D) | $x = \rho\sin\varphi\cos\theta,\ y = \rho\sin\varphi\sin\theta,\ z = \rho\cos\varphi$ | $\rho^2\sin\varphi$ |
>
> **Linear sanity check:** $x = 2u$, $y = 3v$ stretches a unit square into a $2 \times 3$ rectangle, and $\det\begin{pmatrix}2&0\\0&3\end{pmatrix} = 6$. ✓

> [!question]- Quick sanity check
> Using $x = 2u$, $y = 3v$, what does $\iint_{u^2+v^2\le1} 1\,du\,dv = \pi$ turn into, and what shape is it?
>
> The image is the ellipse $\frac{x^2}{4} + \frac{y^2}{9} \le 1$, with area $\pi \cdot |\det J| = 6\pi$ (matching the ellipse formula $\pi ab = \pi \cdot 2 \cdot 3$).

---

## Common mistakes

- **Forgetting the $r$:** $dx\,dy \ne dr\,d\theta$. Dropping it gives $6\pi$ instead of $9\pi$ in the toy example.
- **Wrong direction:** The determinant is $\frac{\partial(x,y)}{\partial(u,v)}$ (old w.r.t. new) when you integrate in $du\,dv$. Using the inverse map's Jacobian means using $1/|\det J|$ instead.
- **Signed determinant:** Area is never negative; always take $|\det J|$.
- **Mis-describing the new region:** A full disk needs $\theta \in [0, 2\pi)$, not $[0, \pi]$; a quarter-disk in the first quadrant needs $\theta \in [0, \frac{\pi}{2}]$.

## Related notes

- [[u-substitution]] — the 1D special case; $du = g'(x)\,dx$ is a $1 \times 1$ Jacobian.
- [[Gaussian integral]] — the most famous polar-coordinates trick, where the Jacobian $r$ is what makes the integral solvable.
- [[Jacobian transformation]] — the same $|\det J|$ factor, applied to probability densities instead of areas.
- [[Box-Muller transform]] — polar change of variables turns two Gaussians into an independent radius and angle.
- [[Rayleigh distribution]] — the radius density $r\,e^{-r^2/2}$ gets its leading $r$ from the polar Jacobian.
- [[Taylor series]] — the Jacobian matrix is the first-order Taylor approximation of a multivariable map.
- [[Parametric differentiation]] — the 1D curve case of describing coordinates through a new variable, where the Jacobian shrinks to the ratio $\frac{dy/dt}{dx/dt}$.
