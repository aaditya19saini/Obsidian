# Variance and Covariance

If you already know regression slopes ($b_{yx}, b_{xy}$ or $y = b + ax$) and Pearson correlation $r$ from raw summation formulas, **variance** and **covariance** are the exact geometric objects sitting underneath them.

![[covariance_quadrants.svg]]

---

## 1. How Variance Works (Spread of One Variable)

Suppose you have numbers $x_1, x_2, \dots, x_n$ with mean $\bar{x}$. We want one number measuring how spread out the points are from $\bar{x}$.

- **Why not average the deviations $(x_i - \bar{x})$?**
  Positive and negative deviations always cancel to zero:
  $$
  \sum_{i=1}^{n} (x_i - \bar{x}) = 0
  $$
- **Why square them?**
  Squaring turns every deviation into a non-negative **square of side $|x_i - \bar{x}|$**, penalizes large outliers more heavily, and stays smooth/differentiable (unlike $|x_i - \bar{x}|$).

#### **Variance** is the average squared distance from the mean:

$$
\operatorname{Var}(x) = \frac{1}{n}\sum_{i=1}^{n} (x_i - \bar{x})^2
\qquad \text{or for a random variable } X: \qquad
\operatorname{Var}(X) = E\bigl[(X - E[X])^2\bigr]
$$

*(For an unbiased sample estimate from $n$ observations, statistics often divides by $n - 1$ instead of $n$; in regression slopes and correlation, that denominator cancels out.)*

### Algebraic shortcut

Expanding $(x_i - \bar{x})^2$ connects directly to raw-sum formulas (see [[Expected value]]):

$$
\operatorname{Var}(x) = \frac{1}{n}\sum_{i=1}^{n} x_i^2 - \bar{x}^2 = \frac{n\sum x_i^2 - (\sum x_i)^2}{n^2}
$$

- **Units:** If $x$ is in $\text{cm}$, $\operatorname{Var}(x)$ is in $\text{cm}^2$. Taking the square root gives the **standard deviation** $\sigma_x = \sqrt{\operatorname{Var}(x)}$, back in $\text{cm}$.

---

## 2. How Covariance Works (Signed Rectangle Area of Two Variables)

Now take paired points $(x_i, y_i)$ and shift the origin to the centroid $(\bar{x}, \bar{y})$. Look at the product of the two deviations:

$$
(x_i - \bar{x})(y_i - \bar{y})
$$

Geometrically, this is the **signed area of the rectangle** from $(\bar{x}, \bar{y})$ to $(x_i, y_i)$:

- **Quadrant I** ($x_i > \bar{x},\; y_i > \bar{y}$): $(+)(+) > 0$ — both above average.
- **Quadrant III** ($x_i < \bar{x},\; y_i < \bar{y}$): $(-)(-) > 0$ — both below average.
- **Quadrant II** ($x_i < \bar{x},\; y_i > \bar{y}$): $(-)(+) < 0$ — move in opposite directions.
- **Quadrant IV** ($x_i > \bar{x},\; y_i < \bar{y}$): $(+)(-) < 0$ — move in opposite directions.

**Covariance** is simply the **average signed rectangle area**:

$$
\operatorname{Cov}(x, y) = \frac{1}{n}\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})
\qquad \text{or for random variables } X, Y: \qquad
\operatorname{Cov}(X, Y) = E\bigl[(X - E[X])(Y - E[Y])\bigr]
$$

### What the sign and magnitude tell you

- $\operatorname{Cov}(x, y) > 0$: points lie mostly in Q1 and Q3 ($x$ and $y$ increase together).
- $\operatorname{Cov}(x, y) < 0$: points lie mostly in Q2 and Q4 ($y$ decreases as $x$ increases).
- $\operatorname{Cov}(x, y) = 0$: positive and negative rectangle areas balance out (no *linear* trend).
- **Variance is just self-covariance:**
  $$
  \operatorname{Cov}(x, x) = \frac{1}{n}\sum_{i=1}^{n} (x_i - \bar{x})(x_i - \bar{x}) = \operatorname{Var}(x)
  $$

### Algebraic shortcut

$$
\operatorname{Cov}(x, y) = \frac{1}{n}\sum_{i=1}^{n} x_i y_i - \bar{x}\bar{y} = \frac{n\sum x_i y_i - (\sum x_i)(\sum y_i)}{n^2}
$$

And for random variables: $\operatorname{Cov}(X, Y) = E[XY] - E[X]E[Y]$ (which is $0$ whenever $X$ and $Y$ are [[Independence|independent]]).

---

## 3. Bridging Classical Stats ($y = b + ax$, $b_{yx}, b_{xy}, r$) to $\operatorname{Cov}/\operatorname{Var}$

In classical statistics, regression is often written without mentioning variance or covariance explicitly:
- Line of $y$ on $x$: $y = b + ax$ (or $y - \bar{y} = b_{yx}(x - \bar{x})$)
- Line of $x$ on $y$: $x - \bar{x} = b_{xy}(y - \bar{y})$ (sometimes written $b'$ or $a'$)

Those formulas are **identical** to $\operatorname{Cov}/\operatorname{Var}$—just with $n^2$ cleared from numerator and denominator:

### Regression slope of $y$ on $x$ ($a$ or $b_{yx}$)

$$
a = b_{yx}
= \frac{n\sum x_i y_i - (\sum x_i)(\sum y_i)}{n\sum x_i^2 - (\sum x_i)^2}
= \frac{\frac{1}{n}\sum x_i y_i - \bar{x}\bar{y}}{\frac{1}{n}\sum x_i^2 - \bar{x}^2}
= \frac{\operatorname{Cov}(x, y)}{\operatorname{Var}(x)}
$$

### Regression slope of $x$ on $y$ ($b_{xy}$)

$$
b_{xy}
= \frac{n\sum x_i y_i - (\sum x_i)(\sum y_i)}{n\sum y_i^2 - (\sum y_i)^2}
= \frac{\operatorname{Cov}(x, y)}{\operatorname{Var}(y)}
$$

### Correlation $r$ (scale-free covariance)

Covariance depends on units (switching $x$ from meters to centimeters multiplies $\operatorname{Cov}(x,y)$ by $100$). Dividing by $\sigma_x \sigma_y$ strips away both scales and forces the value into $[-1, 1]$:

$$
r = \frac{\operatorname{Cov}(x, y)}{\sigma_x \sigma_y} = \frac{\operatorname{Cov}(x, y)}{\sqrt{\operatorname{Var}(x)\operatorname{Var}(y)}}
$$

### Why slope divides by $\operatorname{Var}(x)$ while correlation divides by $\sigma_x \sigma_y$

Look at the units:
- $\operatorname{Cov}(x, y)$ has units $(\text{unit of } x)(\text{unit of } y)$.
- **Correlation $r$** divides by $(\text{unit of } x)(\text{unit of } y) \implies$ **dimensionless** (symmetric in $x$ and $y$).
- **Slope $b_{yx} = \frac{\operatorname{Cov}(x,y)}{\operatorname{Var}(x)}$** divides by $(\text{unit of } x)^2 \implies$ units of $\frac{\text{unit of } y}{\text{unit of } x}$, which is literally $\frac{\Delta y}{\Delta x}$!

And this immediately recovers the classical identity:

$$
b_{yx} = \frac{\operatorname{Cov}(x,y)}{\sigma_x^2} = \underbrace{\frac{\operatorname{Cov}(x,y)}{\sigma_x \sigma_y}}_{r} \cdot \frac{\sigma_y}{\sigma_x} = r \frac{\sigma_y}{\sigma_x},
\qquad
b_{xy} = r \frac{\sigma_x}{\sigma_y},
\qquad
b_{yx} \cdot b_{xy} = r^2
$$

---

## 4. Key Identities & Common Mistakes

- **Scaling & shifting:**
  - $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$ (shifting by $b$ moves all points equally, so spread doesn't change; scaling by $a$ scales squares by $a^2$).
  - $\operatorname{Cov}(aX + b,\; cY + d) = ac\,\operatorname{Cov}(X, Y)$.
- **Sum of two variables:**
  $$
  \operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) + 2\operatorname{Cov}(X, Y)
  $$
- **Common mistake — $\operatorname{Cov}(X, Y) = 0 \implies$ independence (FALSE):**
  Zero covariance only means no **linear** relationship. For example, if $X \sim N(0, 1)$ and $Y = X^2$, then $X$ and $Y$ are completely dependent, yet by [[Even and odd functions|odd symmetry]] $E[X^3] = 0$, so $\operatorname{Cov}(X, X^2) = E[X^3] - E[X]E[X^2] = 0$.

---

## Related Notes
- [[Expected value]]
- [[Independence]]
- [[Linear Regression]]
- [[Simple Linear Regression Math]]
- [[Even and odd functions]]
- [[Taylor series]] — the delta method $\operatorname{Var}(g(X)) \approx g'(\mu)^2 \operatorname{Var}(X)$ comes from a first-order Taylor approximation.
