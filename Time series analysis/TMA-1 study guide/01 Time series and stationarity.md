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

A process with finite [[Second moments|second moments]] ($E[X_t^2]<\infty$) is weakly stationary if

- $E(X_t)=\mu$ is constant.
- $\operatorname{Var}(X_t)=\sigma_X^2$ is constant.
- $\operatorname{Cov}(X_t,X_{t+k})=\gamma(k)$ depends only on lag $k$.

Strict stationarity implies weak stationarity when second moments exist. The reverse need not hold in general.

## Worked example, one step at a time

Compare these two models

$$
X_t=10+\eta_t
$$

$$
Z_t=10+2t+\eta_t
$$

For this example, imagine $\eta_t$ is independently $-2$ or $+2$ at each time, each with probability $0.5$.

The noise mean is

$$
E[\eta_t]=(-2)(0.5)+(2)(0.5)=0
$$

The noise variance is

$$
\operatorname{Var}(\eta_t)=(-2)^2(0.5)+(2)^2(0.5)=4
$$

### First model — fixed level

At time $t=1$, $X_1$ can be $10-2=8$ or $10+2=12$.

$$
E[X_1]=8(0.5)+12(0.5)=10
$$

At time $t=2$, the same two values are possible, so $E[X_2]=10$ too.

In symbols, hold $t$ fixed and average over the possible noise values.

$$
E[X_t]=E[10+\eta_t]
$$

$$
=10+E[\eta_t]
$$

$$
=10+0=10
$$

The noise contributes to each possible value. Its contribution to the **mean** is zero because its positive and negative possibilities balance.

The deviations from the mean are $-2$ and $+2$, so the variance is 4 at every time.

For different times, the noise is independent. The covariance is therefore zero at nonzero lags. At lag zero it is 4.

All three weak-stationarity conditions hold.

### Second model — rising level

Pick $t=3$ first. Replace $t$ with 3 before taking the mean.

$$
Z_3=10+2(3)+\eta_3=16+\eta_3
$$

The two possible values are $14$ and $18$.

$$
E[Z_3]=14(0.5)+18(0.5)=16
$$

Now use any fixed time $t$.

$$
E[Z_t]=E[10+2t+\eta_t]
$$

$$
=10+2t+E[\eta_t]
$$

$$
\boxed{E[Z_t]=10+2t}
$$

The terms $10$ and $2t$ stay the same while we average over noise at that fixed time.

| Time $t$ | Possible values of $Z_t$ | Mean |
|---:|---|---:|
| 1 | 10 or 14 | 12 |
| 2 | 12 or 16 | 14 |
| 3 | 14 or 18 | 16 |

The spread around each time's mean is still 4. Covariance at nonzero lags is still zero because the noise values are independent.

The mean changes from 12 to 14 to 16. That alone is enough to show $Z_t$ is not weakly stationary.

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
