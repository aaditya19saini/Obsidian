# Autocovariance ACF and PACF

If today's value tends to move with yesterday's value, the observations contain useful time dependence. Lag measures how far apart two observations are.

## Notation guide

- $X_t$ — value at time $t$; $X_{t-k}$ is the value $k$ periods earlier.
- $k$ — lag; $n$ — number of observations; $\bar x$ — sample mean.
- $\gamma(k)$ — population autocovariance at lag $k$; $\gamma(0)$ is the variance.
- $\rho(k)$ — population autocorrelation at lag $k$.
- A hat, as in $\hat\gamma(k)$ or $\hat\rho(k)$, means an estimate from data.
- ACF — autocorrelation function; PACF — partial autocorrelation function.

## Autocovariance and ACF

For a weakly stationary process,

$$
\gamma(k)=\operatorname{Cov}(X_t,X_{t-k})
$$

$$
\boxed{\rho(k)=\frac{\gamma(k)}{\gamma(0)}}
$$

- $\gamma(0)=\operatorname{Var}(X_t)$.
- $\rho(k)$ is autocorrelation at lag $k$.
- $\rho(0)=1$ when variance is positive, and $\rho(-k)=\rho(k)$.

The ACF measures linear association between observations separated by $k$ periods.

## Worked sample ACF

Take $x=(2,4,4,2)$, with mean $\bar x=3$.

The deviations are $(-1,1,1,-1)$.

Using the common denominator $n=4$,

$$
\hat\gamma(0)=\frac{1+1+1+1}{4}=1
$$

$$
\hat\gamma(1)=\frac{-1+1-1}{4}=-0.25
$$

$$
\hat\rho(1)=-0.25/1=-0.25
$$

This tiny sample illustrates arithmetic. It gives little evidence about the underlying process.

## Partial autocorrelation

The PACF at lag $k$ measures the linear association between $X_t$ and $X_{t-k}$ after removing the linear effects of the intervening lags.

At lag 2, regress both endpoints on $X_{t-1}$ and correlate their residuals.

For an AR(1) with coefficient $0.6$, the ACF at lag 2 is $0.36$, but the population PACF at lag 2 is zero.

## Reading plots

For white noise, approximate pointwise 95% reference bounds for sample ACF are $\pm1.96/\sqrt n$ under standard assumptions.

For $n=100$, these are about $\pm0.196$.

An occasional spike can occur by chance. Model identification uses the overall shape and checks fitted residuals.

## Common mistakes

- ACF is correlation, so it has no measurement units.
- PACF is not simply the ACF shifted by one lag.
- Trend can create misleadingly large sample autocorrelations.

## Related notes

- [[05 AR models and Yule Walker equations]] uses ACF and PACF to identify and estimate AR models.
- [[06 MA models]] explains why population ACF cuts off after lag $q$ for an MA(q).

Source: TMA-1 PDF, pp. 2–3, 13–16 and 19–22.
