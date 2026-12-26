# Time series and stationarity

A time series records values in time order. A stochastic process describes the random variables that could generate such a series.

For example, daily temperatures of 28, 30 and 29°C are one observed path. A model describes possible temperatures across days and their dependence.

## Notation guide

- $X_t$ — random variable at time $t$; $x_t$ is an observed value.
- $t+k$ — time $k$ periods after $t$; $h$ is a shift of all time indices.
- $P$ — probability; $E$ — expected value; $\operatorname{Var}$ — variance; $\operatorname{Cov}$ — covariance.
- $\mu$ — mean; $\sigma_X^2$ — variance of $X_t$.
- $\gamma(k)$ — autocovariance at lag $k$.
- $\eta_t$ — noise or innovation at time $t$; $WN(0,\sigma^2)$ denotes white noise with mean 0 and variance $\sigma^2$.
- $\overset{d}{=}$ — equal in distribution.

## Time series as a process

Write the process as $\{X_t\}$ and an observed value as $x_t$.

For selected times, $P(X_{t_1}\le x_1,\ldots,X_{t_k}\le x_k)$ describes the joint distribution.

The index can be a day, month or another time unit.

## Strict stationarity

A process is strictly stationary when shifting every time index by the same amount leaves every finite joint distribution unchanged.

$$
(X_{t_1},\ldots,X_{t_k})\overset{d}{=}(X_{t_1+h},\ldots,X_{t_k+h})
$$

Here $\overset{d}{=}$ means equality in distribution. The ==🟡shift $h$ can be any admissible integer.==

## Weak stationarity

A process with finite second moments is weakly stationary if

- $E(X_t)=\mu$ is constant.
- $\operatorname{Var}(X_t)=\sigma_X^2$ is constant.
- $\operatorname{Cov}(X_t,X_{t+k})=\gamma(k)$ depends only on lag $k$.

Strict stationarity implies weak stationarity when second moments exist. The reverse need not hold in general.

## Worked example

Let $X_t=10+\eta_t$, where $\eta_t$ is independent, identically distributed noise with mean 0 and variance 4.

Then $E(X_t)=10$, $\operatorname{Var}(X_t)=4$ and $\gamma(k)=0$ for $k\ne0$. This process is weakly stationary.

Now let $Z_t=10+2t+\eta_t$. Its mean is $10+2t$, so it is not weakly stationary.

## White noise

White noise $\eta_t\sim WN(0,\sigma^2)$ has mean zero, variance $\sigma^2$ and zero covariance at nonzero lags.

White noise need not be independent unless that is separately assumed.

## Common mistakes

- A stationary series can still fluctuate.
- Equal means alone do not establish weak stationarity.
- Zero autocorrelation does not generally imply independence.

## Related notes

- [[02 Autocovariance ACF and PACF]] measures dependence across lags.
- [[08 ADF and KPSS tests]] explains how to assess stationarity from data.

Source: TMA-1 PDF, pp. 1–3 and 23–24.
