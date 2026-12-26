# Lag operators and Wold representation

A lag operator lets us write past observations compactly. Wold representation explains how a stationary series can be built from present and past innovations plus a deterministic part.

## Notation guide

- $L$ — lag operator; $L^j$ moves a value $j$ periods back.
- $L^{-j}$ — lead operator, moving $j$ periods forward.
- $\eta_t$ — innovation at time $t$.
- $\psi_j$ — response at lag $j$ to a unit innovation; $\psi_0=1$ under the usual normalization.
- $\psi(L)$ — filter made from the coefficients $\psi_j$; $\psi(L)^{-1}$ is its inverse when it exists.
- $v_t$ — linearly deterministic component; $\mu$ — mean.
- $\psi(1)$ — sum of impulse-response coefficients when the sum converges.

## Lag operator

$$
LX_t=X_{t-1},\qquad L^k X_t=X_{t-k}
$$

$L^0$ leaves the value unchanged. Formally $L^{-k}X_t=X_{t+k}$ denotes a lead.

For example,

$$
(1-0.5L)X_t=X_t-0.5X_{t-1}
$$

## Wold representation

For a covariance-stationary process, after centering,

$$
X_t-\mu=\sum_{j=0}^{\infty}\psi_j\eta_{t-j}+v_t
$$

- $\eta_t$ is the innovation, the new linear prediction error from the infinite past.
- $\psi_0=1$ under the usual normalization.
- $v_t$ is the linearly deterministic component, uncorrelated with innovations.
- $\sum_j\psi_j^2<\infty$ for the innovation component.

For a purely nondeterministic centered process, $v_t=0$.

Write $\psi(L)=\sum_{j=0}^\infty\psi_jL^j$ to obtain $X_t-\mu=\psi(L)\eta_t$ when $v_t=0$.

## Impulse response

$\psi_j$ measures how a unit innovation affects the series $j$ periods later in this linear representation.

If the coefficients are absolutely summable, the cumulative response is

$$
\sum_{j=0}^\infty\psi_j=\psi(1)
$$

## Worked example

Suppose $X_t=0.5X_{t-1}+\eta_t$ with mean zero.

Repeated substitution gives

$$
X_t=\eta_t+0.5\eta_{t-1}+0.25\eta_{t-2}+\cdots
$$

Thus $\psi_j=0.5^j$. A unit shock contributes 1 now, 0.5 next period and 0.25 two periods later.

Its cumulative response is $1/(1-0.5)=2$.

## Inverting the representation

When a suitable convergent inverse exists, $\eta_t=\psi(L)^{-1}(X_t-\mu)$ for the purely nondeterministic component.

In the example, $\eta_t=(1-0.5L)X_t$.

## Infinite autoregression

If the inverse filter has a suitable convergent expansion, we can express a purely nondeterministic series as an AR of infinite order.

For example, take $X_t=\eta_t+0.5\eta_{t-1}$.

$$
\eta_t=(1+0.5L)^{-1}X_t
$$

$$
\eta_t=X_t-0.5X_{t-1}+0.25X_{t-2}-\cdots
$$

Rearranging gives $X_t=0.5X_{t-1}-0.25X_{t-2}+\cdots+\eta_t$.

## Common mistakes

- $L$ shifts time. It does not multiply observations by a number.
- An innovation is uncorrelated with the past in the linear prediction sense.
- A cumulative response requires convergence of the sum.

## Related notes

- [[05 AR models and Yule Walker equations]] uses lag polynomials for autoregression.
- [[07 ARMA models]] connects AR and MA polynomials to impulse responses.

Source: TMA-1 PDF, pp. 7–10.
