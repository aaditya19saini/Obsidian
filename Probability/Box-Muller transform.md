# Box–Muller Transform

The **Box–Muller transform** generates two [[Independence|independent]] standard normal variables $Z_1, Z_2 \sim \mathcal{N}(0, 1)$ from two independent uniform numbers $U_1, U_2 \sim \operatorname{Uniform}(0, 1)$.

---

## 1. The problem & core trick

You cannot invert the $\mathcal{N}(0, 1)$ CDF directly in elementary functions. **Core trick:** switch to **2D polar coordinates** $(R, \Theta)$—the polar [[Jacobian transformation]] puts an extra factor of $r$ in front of $e^{-r^2/2}$, making it trivially integrable!

---

## 2. Polar Jacobian derivation (2D Gaussians $\to$ Uniform)

Start with two independent $\mathcal{N}(0, 1)$ variables $(X, Y)$. By [[Independence]], their joint [[Probability Density Function (PDF)|PDF]] is:

$$
f_{X,Y}(x, y) = \frac{1}{2\pi}\exp\!\left(-\frac{x^2 + y^2}{2}\right)
$$

Change to polar coordinates $x = r\cos\theta$, $y = r\sin\theta$ ($r > 0$, $\theta \in [0, 2\pi)$):

1. Compute the Jacobian determinant from $(r, \theta)$ to $(x, y)$:
   $$
   \det J_{(r,\theta)\mapsto(x,y)} = \det\begin{pmatrix}
   \cos\theta & -r\sin\theta \\
   \sin\theta & r\cos\theta
   \end{pmatrix} = r(\cos^2\theta + \sin^2\theta) = r
   $$
2. Multiply $f_{X,Y}(r\cos\theta, r\sin\theta)$ by $|\det J| = r$:
   $$
   \boxed{f_{R,\Theta}(r, \theta) = \underbrace{\frac{1}{2\pi}}_{\Theta \sim \operatorname{Uniform}(0, 2\pi)} \cdot \underbrace{r\,e^{-r^2/2}}_{R^2 \sim \operatorname{Exp}(1/2)}}
   $$

Because the joint density factors cleanly, $\Theta$ and $R$ are **independent**, with $\Theta \sim \operatorname{Uniform}(0, 2\pi)$ and $R^2 = X^2 + Y^2 \sim \operatorname{Exp}(\frac{1}{2})$.

---

## 3. Running it backward to sample $\mathcal{N}(0, 1)$

Given $U_1, U_2 \sim \operatorname{Uniform}(0, 1)$:
- Set $\Theta = 2\pi U_2 \sim \operatorname{Uniform}(0, 2\pi)$.
- Since $e^{-r^2/2}$ is the survival function of $R^2 \sim \operatorname{Exp}(\frac{1}{2})$, set $R^2 = -2\ln U_1$, so $R = \sqrt{-2\ln U_1}$.

Plug back into $Z_1 = R\cos\Theta$ and $Z_2 = R\sin\Theta$:

$$
\boxed{Z_1 = \sqrt{-2\ln U_1}\cos(2\pi U_2), \qquad Z_2 = \sqrt{-2\ln U_1}\sin(2\pi U_2)}
$$

---

## 4. Common mistakes

- **Forgetting the $r$ Jacobian:** Without the factor $r$ from polar coordinates, $e^{-r^2/2}$ would not integrate in closed form and would miss the $\operatorname{Exp}(1/2)$ distribution of $R^2$.
- **Plugging $U_1 = 0$ into $\ln U_1$:** Ensure $U_1 \in (0, 1]$ to avoid $\ln 0 = -\infty$.

## Related notes

- [[Jacobian transformation]] — supplies the polar area-scaling factor $|\det J| = r$.
- [[Change of variables in multiple integrals]] — the calculus behind $dx\,dy = r\,dr\,d\theta$.
- [[Gaussian integral]] — the same square-and-go-polar trick, used to normalize the Gaussian rather than sample it.
- [[General normal distribution PDF]] — gives the one-dimensional Gaussian density that Box–Muller generates.
- [[Independence]] — explains why $(X, Y)$'s density factors and why $(R, \Theta)$ are independent.
- [[Probability Density Function (PDF)]] — joint and radial densities integrated over $(r, \theta)$.
- [[Rayleigh distribution]] — identifies the polar radius of two standard normal variables as Rayleigh distributed.
