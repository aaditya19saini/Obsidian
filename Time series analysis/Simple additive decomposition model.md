# Simple additive decomposition model

A time series can rise over time while also showing recurring seasonal changes. The simple additive model describes the observed value as the sum of an underlying level, a seasonal effect and a remaining error.

## Start with an example

Suppose December sales are ₹1,150.

| Component | Value |
|---|---:|
| Trend level | ₹1,000 |
| December seasonal effect | +₹200 |
| Residual | −₹50 |

Adding the components gives

$$
1150=1000+200-50
$$

December adds ₹200 to the underlying level. The residual accounts for the ₹50 shortfall from the expected ₹1,200.

## The model

$$
\boxed{Y_t=T_t+S_t+R_t}
$$

- $Y_t$ is the observed value at time $t$.
- $T_t$ is the trend or underlying level.
- $S_t$ is the seasonal effect at that time.
- $R_t$ is the residual left after accounting for trend and seasonality.

The seasonal effect can be positive or negative.

## Why additive?

The components are added in the same units as the observations.

The model is useful when seasonal changes are roughly constant in absolute size as the level changes.

For example, a December effect of +₹200 gives sales of ₹1,200 at a trend level of ₹1,000 and ₹2,200 at a trend level of ₹2,000, assuming zero residual.

If seasonal changes grow in proportion to the level, a multiplicative model may fit better.

## What decomposition estimates

Usually we observe only $Y_t$. We estimate the trend and seasonal effects from the series, then calculate the residual.

$$
\boxed{R_t=Y_t-T_t-S_t}
$$

The residual can include unexpected changes and patterns the model did not capture.

## Common mistakes

- Treating seasonal effects as percentages when the model uses absolute amounts.
- Assuming the trend and seasonal effects are directly observed.
- Assuming residuals must be zero or perfectly random.

## Related notes

- [[TIME SERIES ANALYSIS]] introduces time-ordered data and the patterns decomposition helps describe.
