# Linear projection and OLS

To predict a value from its past, fit a weighted sum of lagged observations. Ordinary least squares (OLS) chooses weights that minimize squared prediction errors in the sample.

## Notation guide

- $p$ — number of observation lags in the regression.
- $X_t$ — target; $X_{t-j}$ — predictor $j$ periods earlier.
- $c$ — intercept; $\phi_j$ — coefficient on lag $j$.
- $y$ — vector of observed targets; $Z$ — matrix of predictors; $\beta$ — vector of coefficients.
- A hat means fitted or estimated, as in $\hat\beta$ and $\hat X_t$.
- $\hat e_t$ — residual, observed minus fitted.
- $Z^\top$ — transpose; $(Z^\top Z)^{-1}$ — inverse of $Z^\top Z$ when it exists.
- OLS — ordinary least squares.

## Build the regression

For $p$ lags, write

$$
X_t=c+\phi_1 X_{t-1}+\cdots+\phi_p X_{t-p}+e_t
$$

The fitted value is $\hat X_t=c+\sum_{j=1}^p\phi_j X_{t-j}$, using estimated coefficients.

The residual is $\hat e_t=X_t-\hat X_t$.

## Matrix form

Put observed targets into $y$ and lagged predictors into the rows of $Z$. Include a column of ones if fitting an intercept.

$$
\hat\beta=(Z^\top Z)^{-1}Z^\top y
$$

$$
\hat y=Z\hat\beta,\qquad \hat e=y-\hat y
$$

The inverse formula requires full column rank. In practice use a least-squares solver.

## Worked example

Fit an AR(1) through the origin to the series $(2,4,5,8)$.

| Target $y$ | Lag $z$ |
|---:|---:|
| 4 | 2 |
| 5 | 4 |
| 8 | 5 |

$$
\hat\phi=\frac{\sum zy}{\sum z^2}
$$

$$
\hat\phi=\frac{2(4)+4(5)+5(8)}{2^2+4^2+5^2}
$$

$$
\hat\phi=\frac{68}{45}\approx1.511
$$

The fitted value for target 5 is $1.511(4)\approx6.044$. Its residual is $5-6.044\approx-1.044$.

This is a regression illustration. The fitted coefficient exceeds 1, so it does not describe a stable causal AR(1).

## Linear projection versus expectation

The population linear projection is the best mean-square predictor within the chosen linear span of past values.

A conditional expectation given the whole past can be nonlinear. The two agree under additional conditions, such as joint Gaussianity.

The prediction error is orthogonal to the variables used in the projection.

## Projection and diagnostics

OLS residuals are orthogonal to included predictor columns in the sample.

$$
Z^\top\hat e=0
$$

Check whether residuals still correlate with older lags. If they do, consider changing the model order or specification.

## Common mistakes

- Align each target with earlier observations.
- Fitting without an intercept changes the estimate.
- Sample orthogonality alone does not prove that residuals are white noise.

## Related notes

- [[05 AR models and Yule Walker equations]] gives a second route to AR coefficient estimation.
- [[09 Hannan Rissanen estimation and model selection]] uses lag regressions to estimate innovations.

Source: TMA-1 PDF, pp. 4–7.
