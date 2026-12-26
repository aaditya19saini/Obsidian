# ARMA models

An ARMA model uses both past values and past innovations. The AR order $p$ counts observation lags and the MA order $q$ counts innovation lags.

## Notation guide

- $p$ — AR order; $q$ — MA order.
- $\phi_i$ — weight on observation lag $i$; $\theta_j$ — weight on innovation lag $j$.
- $X_t$ — current value; $\mu$ — series mean; $\eta_t$ — new innovation.
- $L$ — lag operator; $\phi(L)$ — AR polynomial; $\theta(L)$ — MA polynomial.
- $\psi(L)$ — innovation-response filter; $\psi_j$ — response $j$ periods after a unit innovation.

## Model

$$
X_t-\mu=\sum_{i=1}^p\phi_i(X_{t-i}-\mu)+\eta_t+\sum_{j=1}^q\theta_j\eta_{t-j}
$$

The innovation $\eta_t$ is new information at time $t$.

With lag polynomials,

$$
\boxed{\phi(L)(X_t-\mu)=\theta(L)\eta_t}
$$

where $\phi(L)=1-\sum_{i=1}^p\phi_iL^i$ and $\theta(L)=1+\sum_{j=1}^q\theta_jL^j$.

## Stationarity and invertibility

For the standard causal representation, AR roots must lie outside the unit circle. For invertibility, MA roots must lie outside it too.

Common factors in the two polynomials can cancel. Use a representation without redundant factors when interpreting orders.

## Wold connection

For a causal stationary ARMA process,

$$
X_t-\mu=\psi(L)\eta_t
$$

$$
\psi(L)=\frac{\theta(L)}{\phi(L)}
$$

The coefficients of $\psi(L)$ give the impulse response.

## Worked ARMA(1,1)

Let

$$
X_t=0.6X_{t-1}+\eta_t+0.2\eta_{t-1}
$$

Assume $\mu=0$, $X_{t-1}=10$, $\eta_{t-1}=2$ and the new innovation is $-1$.

$$
X_t=0.6(10)-1+0.2(2)=5.4
$$

For impulse responses,

$$
\psi(L)=\frac{1+0.2L}{1-0.6L}
$$

Expanding gives $\psi_0=1$, $\psi_1=0.8$ and $\psi_2=0.48$.

## Identification

For a mixed ARMA model, both ACF and PACF often taper. Compare candidate models and inspect residuals.

## Common mistakes

- Past innovations are usually estimated, not directly observed.
- The MA sign convention matters.
- A fitted ARMA model needs diagnostic checks.

## Related notes

- [[04 Lag operators and Wold representation]] explains the impulse-response expansion.
- [[09 Hannan Rissanen estimation and model selection]] gives a practical fitting procedure.

Source: TMA-1 PDF, pp. 10–12 and 16–17.
