# MA models

A moving-average process combines today's innovation with a finite number of earlier innovations. The order $q$ is the number of lagged innovations included.

## Notation guide

- $q$ — MA order, the number of past innovations included.
- $\eta_t$ — current innovation; $\eta_{t-j}$ — innovation $j$ periods earlier.
- $\theta_j$ — weight on innovation lag $j$; $\theta_0=1$.
- $\theta(L)$ — MA lag polynomial; $L$ — lag operator.
- $\mu$ — series mean; $\sigma^2$ — innovation variance.
- $\gamma(k)$ — autocovariance; $\rho(k)$ — autocorrelation at lag $k$.

## Definition

$$
X_t=\mu+\eta_t+\theta_1\eta_{t-1}+\cdots+\theta_q\eta_{t-q}
$$

Here $\eta_t$ is white noise with variance $\sigma^2$.

Using the lag operator,

$$
X_t-\mu=\theta(L)\eta_t
$$

$$
\theta(L)=1+\theta_1L+\cdots+\theta_qL^q
$$

Some books use minus signs for the MA coefficients. Check the convention before substituting values.

## Mean and covariance

Set $\theta_0=1$. Then

$$
E(X_t)=\mu
$$

$$
\gamma(0)=\sigma^2\sum_{j=0}^q\theta_j^2
$$

For $0\le k\le q$,

$$
\gamma(k)=\sigma^2\sum_{j=0}^{q-k}\theta_j\theta_{j+k}
$$

For $k>q$, $\gamma(k)=0$ because the two observations share no innovations.

## Worked MA(1)

Let $X_t=10+\eta_t+0.5\eta_{t-1}$ and $\sigma^2=4$.

$$
\gamma(0)=4(1+0.5^2)=5
$$

$$
\gamma(1)=4(0.5)=2
$$

$$
\rho(1)=2/5=0.4
$$

All higher-lag autocorrelations are zero in the population.

## Invertibility

An MA model is invertible when its innovations can be recovered using a convergent filter of current and past observations.

For the usual causal inverse, roots of $\theta(z)=0$ must lie outside the unit circle.

For MA(1), this means $|\theta_1|<1$. In the example, the root is $-2$, so it is invertible.

## Common mistakes

- An MA process averages innovations with weights that need not sum to one.
- A rolling average of observations is a different operation.
- A finite MA process is weakly stationary for finite-variance white noise even when it is noninvertible.

## Related notes

- [[02 Autocovariance ACF and PACF]] explains the ACF cutoff.
- [[07 ARMA models]] combines MA and AR terms.

Source: TMA-1 PDF, pp. 15–16.
