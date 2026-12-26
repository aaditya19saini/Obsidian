# Hannan Rissanen estimation and model selection

ARMA fitting is harder than AR fitting because past innovations are unknown. Hannan–Rissanen first approximates innovations with residuals from a longer AR model, then uses them in a regression.

## Notation guide

- $p,q$ — AR and MA orders; $m$ — order of the preliminary AR fit; $m_{\max}$ — largest preliminary order considered.
- $N$ — number of usable observations in a comparison.
- $RSS_m$ — residual sum of squares for AR($m$).
- $\hat\sigma_m^2$ — estimated residual variance for that AR fit.
- $\hat\eta_t$ — estimated innovation; $\hat e_t$ — residual from a candidate model.
- $\phi_i,\theta_j$ — AR and MA coefficients; $\mu$ — mean used for centering.
- AIC and BIC — model-selection scores; lower is preferred on the same sample.
- $\log$ — natural logarithm in these formulas.

## Step 0

Check stationarity. Difference or transform if appropriate, then center the stationary series.

Keep the training observations in time order.

## Step 1: fit a long AR model

Choose a maximum order $m_{\max}$ and fit AR models on a common sample.

For order $m$, compute

$$
\hat\sigma_m^2=RSS_m/N
$$

$$
AIC(m)=N\log(\hat\sigma_m^2)+2m
$$

This simplified expression drops constants common to all candidates. Pick the smallest AIC.

Choose a sufficiently long AR approximation for the candidate ARMA orders, then refit it to obtain residuals $\hat\eta_t$.

The lecture uses $\max(p,q)<m$ as an order guideline. The approximation also depends on the process and sample size.

For a fitted AR(m), compute each residual as the observed centered value minus its fitted value. Drop initial rows without enough lags.

## Step 2: fit candidate ARMA orders

For each candidate $(p,q)$, regress the centered series on its $p$ past values and $q$ estimated past innovations.

$$
X_t-\mu\approx\sum_{i=1}^p\phi_i(X_{t-i}-\mu)+\sum_{j=1}^q\theta_j\hat\eta_{t-j}+\eta_t
$$

Use the same usable time points for all candidate comparisons.

## Step 3: compare scores

For $N$ common residuals,

$$
\hat\sigma_{p,q}^2=\frac{1}{N}\sum_t\hat e_t^2
$$

The simplified criteria in the lecture are

$$
AIC=N\log(\hat\sigma_{p,q}^2)+2(p+q)
$$

$$
BIC=N\log(\hat\sigma_{p,q}^2)+(p+q)\log N
$$

Lower is better. Add other estimated parameter counts consistently when using a full likelihood criterion.

## Worked example

Suppose $N=100$ and two candidates have estimated residual variances 1.00 and 0.97.

| Model | $p+q$ | AIC | BIC |
|---|---:|---:|---:|
| ARMA(1,0) | 1 | 2.00 | 4.61 |
| ARMA(1,1) | 2 | 0.95 | 6.17 |

For the second model, $100\log(0.97)\approx-3.05$. AIC prefers ARMA(1,1), while BIC prefers ARMA(1,0).

## Step 4: refine and check

Use the estimates as starting values for maximum likelihood fitting. Check residual autocorrelation and model stability.

ACF and PACF can suggest candidate orders. For mixed models they are not exact order selectors.

## Common mistakes

- Comparing scores computed on different samples can mislead.
- The first-stage residuals are estimates of innovations.
- Lower AIC or BIC does not guarantee better forecasts.

## Related notes

- [[03 Linear projection and OLS]] explains the regression step.
- [[07 ARMA models]] defines the parameters being estimated.

Source: TMA-1 PDF, pp. 18–22.
