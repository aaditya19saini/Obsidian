# Second moments

A second moment averages squared values. It helps us describe spread and decide whether variance is finite.

## Start with numbers

Let $X$ take $1,2,3$ with equal probability.

$$
E[X]=\frac{1+2+3}{3}=2
$$

$$
E[X^2]=\frac{1^2+2^2+3^2}{3}=\frac{14}{3}
$$

Square each value first, then average.

## Second moment and variance

The **second raw moment** is $E[X^2]$.

The **second central moment** is the variance. We first subtract the mean $\mu=E[X]$.

$$
\operatorname{Var}(X)=E[(X-\mu)^2]
$$

Expanding the square gives

$$
\boxed{\operatorname{Var}(X)=E[X^2]-(E[X])^2}
$$

For the example,

$$
\operatorname{Var}(X)=\frac{14}{3}-2^2=\frac23
$$

## Finite second moment

A random variable has a finite second moment if

$$
E[X^2]<\infty
$$

This ensures its mean and variance are finite.

In time series, weak stationarity requires finite second moments for each $X_t$. We then compare means, variances and covariances across time.

## Common mistakes

- $E[X^2]$ means square first, then average.
- $(E[X])^2$ means average first, then square.
- A finite second moment alone does not make a series stationary.

## Related notes

- [[Expected value]] explains the averaging operation.
- [[Variance and Covariance]] describes spread and how two variables move together.
- [[01 Time series and stationarity]] uses finite second moments in weak stationarity.
