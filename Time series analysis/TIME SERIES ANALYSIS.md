# Time series analysis

A time series is a sequence of observations recorded over time. Analyzing their order helps us understand patterns and forecast future values.

## Start with an example

Suppose a shop records its daily sales.

| Day | Sales |
|---|---:|
| Monday | ₹100 |
| Tuesday | ₹110 |
| Wednesday | ₹120 |
| Thursday | ₹130 |
| Friday | ₹140 |

The values rise by ₹10 each day.

If that pattern continues, a simple prediction for Saturday is ₹150. Real sales can also change for other reasons, so this prediction is uncertain.

## What makes it a time series?

We write the observations as

$$
Y_1,Y_2,\ldots,Y_t
$$

- $Y_t$ is the observed value at time $t$.
- $t$ identifies the time period.

The order matters because earlier values may contain information about later values.

Observations are often recorded at regular intervals, such as hourly, daily or monthly.

## Patterns to look for

- **Trend** is a long-term rise or fall in the underlying level.
- **Seasonality** is a pattern that repeats at a fixed interval, such as higher sales every December.
- **Cycles** are longer fluctuations whose duration may vary, such as business cycles.
- **Residual variation** is the part left unexplained by the model.

A series can contain several of these patterns at once.

## What does analysis do?

We can plot observations against time to look for changes and repetition.

We can also estimate components separately to understand how they contribute to the observed values. [[Simple additive decomposition model]] describes one way to combine trend, seasonality and residuals.

Forecasting uses the information available up to the present to estimate future values.

## Common mistakes

- Ignoring time order when looking for patterns.
- Treating every rise as a trend without checking whether it repeats seasonally.
- Assuming a pattern will continue with certainty.

## Related notes

- [[Simple additive decomposition model]] explains how an observed series can be split into estimated components.
