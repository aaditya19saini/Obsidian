# Differencing and ARIMA

Differencing subtracts a previous observation from the current one. It can remove a stochastic trend such as a random walk.

## Notation guide

- $X_t$ — value at time $t$; $X_{t-1}$ — previous value.
- $L$ — lag operator; $\Delta=1-L$ — first-difference operator.
- $\Delta^d$ — apply differencing $d$ times.
- $p$ — AR order; $d$ — differencing order; $q$ — MA order.
- $\phi(L),\theta(L)$ — AR and MA lag polynomials.
- $\eta_t$ — innovation; $c$ — constant in the model equation.
- $a,b$ — intercept and slope in the linear-trend example.

## Difference operator

$$
\Delta X_t=X_t-X_{t-1}
$$

Using the lag operator, $\Delta=1-L$.

$$
\Delta^2X_t=X_t-2X_{t-1}+X_{t-2}
$$

Higher differences apply the same operation repeatedly.

## Worked linear trend

Let $X_t=10+3t+\eta_t$.

$$
\Delta X_t=(10+3t+\eta_t)-(10+3(t-1)+\eta_{t-1})
$$

$$
\Delta X_t=3+\eta_t-\eta_{t-1}
$$

The linear trend becomes a constant. A quadratic trend has a constant second difference.

## Random walk

$$
X_t=X_{t-1}+\eta_t
$$

Starting at $X_0$,

$$
X_t=X_0+\sum_{j=1}^t\eta_j
$$

For uncorrelated innovations with variance $\sigma^2$ and fixed $X_0$, $\operatorname{Var}(X_t)=t\sigma^2$.

The level is nonstationary, but

$$
\Delta X_t=\eta_t
$$

is stationary in the weak sense for white noise.

With drift $c$, $X_t=c+X_{t-1}+\eta_t$, so $\Delta X_t=c+\eta_t$.

## ARIMA

ARIMA$(p,d,q)$ means the $d$-th difference is modeled as an ARMA$(p,q)$ process.

$$
\phi(L)(1-L)^dX_t=c+\theta(L)\eta_t
$$

The constant's interpretation depends on the differenced model.

## Worked example

For observations $(10,13,12,17)$, first differences are

$$
(13-10,\ 12-13,\ 17-12)=(3,-1,5)
$$

Second differences are $(-4,6)$. Each difference uses one additional initial observation.

## Common mistakes

- Differencing a deterministic trend and differencing a unit root have different interpretations.
- More differencing can introduce unnecessary dependence.
- Stationarity after differencing still needs checking.

## Related notes

- [[08 ADF and KPSS tests]] helps assess the differenced series.
- [[07 ARMA models]] describes the stationary part of ARIMA.

Source: TMA-1 PDF, pp. 16–18.
