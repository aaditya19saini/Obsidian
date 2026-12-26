# ADF and KPSS tests

A plot can suggest a changing level, but a statistical test helps assess a specific form of nonstationarity. ADF and KPSS start from different null hypotheses.

## Notation guide

- $H_0$ — null hypothesis; $H_1$ — alternative hypothesis.
- $\Delta X_t$ — current value minus the previous value.
- $a$ — intercept; $b$ — time-trend coefficient; $t$ — time index.
- $\delta$ — coefficient on $X_{t-1}$ in the ADF regression; $\delta=0$ is the unit-root null.
- $\alpha_j$ — coefficient on lagged difference $j$; $m$ — number of those lags.
- $u_t$ — regression error.
- p-value — compare with the chosen significance level, such as 0.05.
- ADF — augmented Dickey–Fuller; KPSS — Kwiatkowski–Phillips–Schmidt–Shin.

## ADF

The augmented Dickey–Fuller test has a unit root under the null hypothesis.

$$
H_0:\text{unit root},\qquad H_1:\text{no unit root in the specified alternative}
$$

A common regression is

$$
\Delta X_t=a+bt+\delta X_{t-1}+\sum_{j=1}^m\alpha_j\Delta X_{t-j}+u_t
$$

The intercept and trend are included as appropriate. The null is $\delta=0$.

The lagged differences help account for serial correlation. Use the test's appropriate critical values or reported p-value.

## KPSS

KPSS takes level stationarity or trend stationarity as the null, depending on the specification.

$$
H_0:\text{stationary around the specified deterministic part}
$$

A small p-value is evidence against that null.

## Worked interpretation

Suppose both tests use a 5% significance level.

| ADF p | KPSS p | Interpretation |
|---:|---:|---|
| 0.01 | 0.10 | Evidence favors stationarity under the chosen specification |
| 0.40 | 0.01 | Evidence favors nonstationarity |
| 0.01 | 0.01 | Conflicting evidence, investigate specification or breaks |
| 0.40 | 0.10 | Inconclusive |

For ADF p = 0.01, reject the unit-root null at 5%. For KPSS p = 0.10, fail to reject stationarity.

## Common mistakes

- The null hypotheses differ.
- Failure to reject does not prove the null.
- A trend specification can change the interpretation of both tests.

## Related notes

- [[01 Time series and stationarity]] defines the property being assessed.
- [[10 Differencing and ARIMA]] explains one response to a unit root.

Source: TMA-1 PDF, pp. 23–24.
