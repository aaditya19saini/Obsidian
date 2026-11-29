# Simple Linear Regression — Math Behind `main.cpp`

Simple linear regression fits a straight line

$$
\hat{y} = b_0 + b_1 x
$$

to a set of $n$ data points $\{(x_i, y_i)\}_{i=1}^n$ so that the predictions $\hat{y}_i$ are as close as possible to the actual targets $y_i$ in the least-squares sense. This note breaks down every formula in `SimpleLinearReg/main.cpp` and why it works.

---

## 1. The Objective: Minimizing Squared Error

For each point $(x_i, y_i)$, the prediction error (**residual**) is $e_i = y_i - \hat{y}_i = y_i - (b_0 + b_1 x_i)$. <span style="color:rgb(146, 208, 80)">Rather than summing raw errors (where positive and negative errors cancel out), ordinary least squares minimizes the <b>Sum of Squared Errors (SSE)</b> (proportional to the MSE [[cost function]] in [[Linear Regression]]):</span>

$$
S(b_0, b_1) = \sum_{i=1}^{n} \bigl(y_i - (b_0 + b_1 x_i)\bigr)^2
$$

Squaring achieves two things:
1. Every error contributes positively.
2. Larger errors are penalized more heavily than small ones, and $S(b_0, b_1)$ is smooth and convex (a single global minimum).

---

## 2. Deriving $b_0$ and $b_1$ (Why `getCoefficients` Works)

At the minimum of $S(b_0, b_1)$, both partial derivatives must equal zero.

### Step A: Solve for the intercept $b_0$

Differentiating $S$ with respect to $b_0$ and setting to $0$:

$$
\frac{\partial S}{\partial b_0} = -2 \sum_{i=1}^{n} (y_i - b_0 - b_1 x_i) = 0
$$

Dividing by $-2n$:

$$
\frac{1}{n}\sum_{i=1}^{n} y_i - b_0 - b_1 \frac{1}{n}\sum_{i=1}^{n} x_i = 0 \implies \boxed{b_0 = \bar{y} - b_1 \bar{x}}
$$

**Geometric meaning:** The best-fit line **always passes through the centroid** $(\bar{x}, \bar{y})$. In `main.cpp`:

```cpp
double b0 = getMean(ys) - b1 * getMean(xs);
```

### Step B: Solve for the slope $b_1$

Substitute $b_0 = \bar{y} - b_1 \bar{x}$ back into $S(b_0, b_1)$ so everything is centered around the means $(\bar{x}, \bar{y})$:

$$
S(b_1) = \sum_{i=1}^{n} \Bigl((y_i - \bar{y}) - b_1(x_i - \bar{x})\Bigr)^2
$$

Differentiate with respect to $b_1$ and set to $0$:

$$
\frac{dS}{db_1} = -2 \sum_{i=1}^{n} (x_i - \bar{x}) \Bigl((y_i - \bar{y}) - b_1(x_i - \bar{x})\Bigr) = 0
$$

Distributing and solving for $b_1$:

$$
\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y}) = b_1 \sum_{i=1}^{n} (x_i - \bar{x})^2
\implies
\boxed{b_1 = \frac{\sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^{n} (x_i - \bar{x})^2}}
$$

### Intuition for the slope formula

- **Numerator** $S_{xy} = \sum (x_i - \bar{x})(y_i - \bar{y})$ measures **co-movement**:
  - If points with $x_i > \bar{x}$ tend to have $y_i > \bar{y}$ (and $x_i < \bar{x}$ with $y_i < \bar{y}$), both factors share the same sign, so the product is positive $\implies b_1 > 0$.
  - If they sit in opposite quadrants around $(\bar{x}, \bar{y})$, the product is negative $\implies b_1 < 0$.
- **Denominator** $S_{xx} = \sum (x_i - \bar{x})^2$ measures the **total horizontal spread** of $x$, normalizing the slope to units of $\Delta y / \Delta x$.
- Dividing top and bottom by $n$ shows this is identically:

$$
b_1 = \frac{\operatorname{Cov}(x, y)}{\operatorname{Var}(x)} = r \frac{s_y}{s_x}
$$

where $r$ is the Pearson correlation coefficient and $s_x, s_y$ are standard deviations. This is also the 1-feature special case of the [[normal equation]] $\boldsymbol{\theta} = (X^T X)^{-1} X^T \mathbf{y}$.

---

## 3. Why `getVariance` and `getCovariance` Skip Dividing by $n$

In `main.cpp`:
- `getVariance(xs)` computes $S_{xx} = \sum_{i=1}^{n}(x_i - \bar{x})^2$ (not divided by $n$ or $n - 1$).
- `getCovariance(xs, ys)` computes $S_{xy} = \sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})$ (not divided by $n$ or $n - 1$).

Even though these are technically the **sum of squared deviations** and **sum of cross-deviations** rather than true sample variance/covariance, `b1 = getCovariance(xs, ys) / getVariance(xs)` still gives the **exact** slope because the $\frac{1}{n}$ factor cancels:

$$
\frac{\frac{1}{n}\sum (x_i - \bar{x})(y_i - \bar{y})}{\frac{1}{n}\sum (x_i - \bar{x})^2} = \frac{S_{xy}}{S_{xx}}
$$

> [!warning] Watch out if reusing these helpers
> If you call `getVariance` or `getCovariance` elsewhere expecting true variance or covariance, they will be off by a factor of $n$ (population) or $n - 1$ (sample).

---

## 4. The Shortcut in `myGetCoefficients` (and the Comment Typo)

The top comment in `main.cpp` notes an algebraic identity used in `myGetCoefficients`:

1. **Deviations from the mean always sum to zero:**
   $$
   \sum_{i=1}^{n}(y_i - \bar{y}) = \sum_{i=1}^{n} y_i - n\bar{y} = n\bar{y} - n\bar{y} = 0
   $$
   (Same for $\sum (x_i - \bar{x}) = 0$.)

2. **Therefore, you only need to center one factor in each sum:**
   $$
   \sum_{i=1}^{n}(x_i - \bar{x})(y_i - \bar{y})
   = \sum_{i=1}^{n} x_i (y_i - \bar{y}) - \bar{x}\underbrace{\sum_{i=1}^{n}(y_i - \bar{y})}_{=\,0}
   = \sum_{i=1}^{n} x_i (y_i - \bar{y})
   $$
   and likewise for the denominator:
   $$
   \sum_{i=1}^{n}(x_i - \bar{x})^2 = \sum_{i=1}^{n} x_i (x_i - \bar{x})
   $$

That is why `myGetCoefficients` computes:
- `numeratro += dataset[i][0] * (ys[i] - getMean(ys));`
- `denuminator += dataset[i][0] * (xs[i] - getMean(xs));`

and gets the exact same $b_1$ as `getCoefficients`.

> [!note] Two small quirks in `main.cpp`
> 1. **Comment typo (line 11):** The comment writes `(y_i * y_mean)` instead of `(y_i - y_mean)`. The code in `myGetCoefficients` uses `-` correctly.
> 2. **Time complexity in `myGetCoefficients`:** Calling `getMean(ys)` and `getMean(xs)` *inside* the `for` loops recomputes the mean on every iteration, making it $O(n^2)$ instead of $O(n)$. Storing `meanX` and `meanY` beforehand (as `getVariance` and `getCovariance` do) fixes that.

---

## 5. Worked Example (`trainSet` in `main.cpp`)

`main.cpp` uses the 5 points:

$$
\text{trainSet} = \{(1, 1),\; (2, 3),\; (4, 3),\; (3, 2),\; (5, 5)\}
$$

### Step 1: Means
$$
\bar{x} = \frac{1 + 2 + 4 + 3 + 5}{5} = \frac{15}{5} = 3, \qquad
\bar{y} = \frac{1 + 3 + 3 + 2 + 5}{5} = \frac{14}{5} = 2.8
$$

### Step 2: Deviations, $S_{xx}$, and $S_{xy}$

| $i$ | $x_i$ | $y_i$ | $x_i - \bar{x}$ | $y_i - \bar{y}$ | $(x_i - \bar{x})^2$ | $(x_i - \bar{x})(y_i - \bar{y})$ |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | 1 | 1 | $-2$ | $-1.8$ | $4$ | $+3.6$ |
| 2 | 2 | 3 | $-1$ | $+0.2$ | $1$ | $-0.2$ |
| 3 | 4 | 3 | $+1$ | $+0.2$ | $1$ | $+0.2$ |
| 4 | 3 | 2 | $0$ | $-0.8$ | $0$ | $0.0$ |
| 5 | 5 | 5 | $+2$ | $+2.2$ | $4$ | $+4.4$ |
| **Sum** | **15** | **14** | **$0$** | **$0$** | **$S_{xx} = 10$** | **$S_{xy} = 8.0$** |

### Step 3: Coefficients
$$
b_1 = \frac{S_{xy}}{S_{xx}} = \frac{8.0}{10} = 0.8
$$
$$
b_0 = \bar{y} - b_1 \bar{x} = 2.8 - 0.8(3) = 0.4
$$

So the fitted line is:

$$
\hat{y} = 0.4 + 0.8 x
$$

### Visual Intuition

The graph below shows the 5 training points (red), the centroid $(\bar{x}, \bar{y}) = (3, 2.8)$ (green), and the fitted line $y = 0.8x + 0.4$ (blue):

```desmos-graph
left=0; right=6;
top=6; bottom=0;
---
y=0.8x+0.4|BLUE|
(1,1)|RED|
(2,3)|RED|
(4,3)|RED|
(3,2)|RED|
(5,5)|RED|
(3,2.8)|GREEN|
```

### Step 4: Predictions & `evaluation()` (RMSE)

`evaluation()` computes the [[Root Mean Squared Error (RMSE)]]:

$$
\text{RMSE} = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2}
$$

| $x_i$ | $y_i$ | $\hat{y}_i = 0.4 + 0.8 x_i$ | Residual $y_i - \hat{y}_i$ | $(y_i - \hat{y}_i)^2$ |
| :-: | :-: | :-: | :-: | :-: |
| 1 | 1 | $1.2$ | $-0.2$ | $0.04$ |
| 2 | 3 | $2.0$ | $+1.0$ | $1.00$ |
| 4 | 3 | $3.6$ | $-0.6$ | $0.36$ |
| 3 | 2 | $2.8$ | $-0.8$ | $0.64$ |
| 5 | 5 | $4.4$ | $+0.6$ | $0.36$ |
| **Sum** | | | **$0.0$** | **$2.40$** |

Notice again that the residuals sum to $0$ (guaranteed whenever an intercept $b_0$ is included!).

$$
\text{MSE} = \frac{2.40}{5} = 0.48, \qquad
\text{RMSE} = \sqrt{0.48} \approx 0.69282
$$

---

## 6. Common Mistakes & Edge Cases

1. **All $x_i$ are identical ($S_{xx} = 0$):** If every training point has the same $x$, `getVariance(xs)` returns `0`, causing division by zero in `b1`. Geometrically, a vertical cloud of points has no unique slope.
2. **Confusing $S_{xx}$ / $S_{xy}$ with variance / covariance:** Works in the ratio $b_1 = S_{xy}/S_{xx}$, fails if you report `getVariance(xs)` alone as $\operatorname{Var}(x)$.
3. **Extrapolating far outside the training $x$-range:** The linear fit only describes the trend observed near $[1, 5]$.

---

## Related Notes
- [[Variance and Covariance]]
- [[Linear Regression]]
- [[normal equation]]
- [[cost function]]
- [[Root Mean Squared Error (RMSE)]]
- [[Expected value]]
