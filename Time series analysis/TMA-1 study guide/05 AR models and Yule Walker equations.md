# AR models and Yule Walker equations

An autoregressive model predicts the current value using previous values and a new innovation. The order $p$ tells us how many lags enter.

## Notation guide

- $p$ — AR order; $\phi_j$ — coefficient on observation lag $j$.
- $X_t$ — current value; $\mu$ — stationary mean; $c$ — intercept.
- $\eta_t$ — innovation; $\sigma_\eta^2$ — innovation variance.
- $\phi(z)$ — AR polynomial evaluated at $z$; its roots determine the usual causal stationarity condition.
- $\gamma(k)$ — autocovariance at lag $k$; $\rho(k)$ — autocorrelation at lag $k$.
- A hat means estimated from data, as in $\hat\phi_j$ and $\hat\gamma(k)$.
- $j,k$ — lag indices.

## AR(p)

$$
X_t-\mu=\sum_{j=1}^{p}\phi_j(X_{t-j}-\mu)+\eta_t
$$

Equivalently,

$$
X_t=c+\sum_{j=1}^{p}\phi_jX_{t-j}+\eta_t
$$

where $c=\mu(1-\sum_j\phi_j)$.

The lag polynomial is $\phi(z)=1-\phi_1z-\cdots-\phi_pz^p$.

For a causal stationary AR model, its roots must lie outside the unit circle: $|z|>1$.

## Worked AR(1)

Let $X_t=2+0.6X_{t-1}+\eta_t$, with zero-mean innovations of variance 4.

The stationary mean satisfies

$$
\mu=2+0.6\mu
$$

$$
\mu=5
$$

The variance is

$$
\gamma(0)=\frac{4}{1-0.6^2}=6.25
$$

The ACF is $\rho(k)=0.6^{|k|}$. At lag 2 it is $0.36$.

## Yule–Walker equations

Multiply the centered AR equation by $X_{t-k}-\mu$ and take expectations. For $k\ge1$, the innovation is uncorrelated with past values.

$$
\gamma(k)=\sum_{j=1}^{p}\phi_j\gamma(k-j)
$$

For $k=0$,

$$
\sigma_\eta^2=\gamma(0)-\sum_{j=1}^p\phi_j\gamma(j)
$$

Use $\gamma(-k)=\gamma(k)$ to build the system for $k=1,\ldots,p$.

## Worked AR(2) estimation

Suppose estimated autocovariances are $\hat\gamma(0)=4$, $\hat\gamma(1)=2$, $\hat\gamma(2)=1.5$.

Solve

$$
\begin{pmatrix}4&2\\2&4\end{pmatrix}
\begin{pmatrix}\hat\phi_1\\\hat\phi_2\end{pmatrix}
=
\begin{pmatrix}2\\1.5\end{pmatrix}
$$

The solution is $\hat\phi_1=5/12$ and $\hat\phi_2=1/6$.

$$
\hat\sigma_\eta^2=4-(5/12)(2)-(1/6)(1.5)=35/12
$$

## Identification

For a pure AR(p), the population PACF is zero beyond lag $p$. The ACF generally tails off.

## Common mistakes

- The intercept $c$ and mean $\mu$ are generally different.
- For AR(1), the causal stationary condition is $|\phi_1|<1$.
- Sample PACF rarely becomes exactly zero after lag $p$.

## Related notes

- [[03 Linear projection and OLS]] gives the regression approach to fitting lag coefficients.
- [[04 Lag operators and Wold representation]] explains the shock response of a stable AR process.

Source: TMA-1 PDF, pp. 11–15.
