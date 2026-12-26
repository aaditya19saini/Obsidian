# TMA-1 Study Guide

Work through these topics in order. Each note has the core idea, formulas, a worked example and common mistakes.

The coverage checklist below was checked against the 24 pages of [TMA-1_notes.pdf](file:///home/aaditya/Downloads/TMA-1_notes.pdf). Checkboxes in the study list are for your own progress.

## Study checklist

- [ ] [[01 Time series and stationarity]] — distinguish a realization, strict stationarity, weak stationarity and white noise.
- [ ] [[02 Autocovariance ACF and PACF]] — calculate lagged covariance and read ACF/PACF.
- [ ] [[03 Linear projection and OLS]] — construct lagged regressors, fit coefficients and calculate residuals.
- [ ] [[04 Lag operators and Wold representation]] — shift a series, expand a filter and interpret impulse responses.
- [ ] [[05 AR models and Yule Walker equations]] — check causal stationarity and solve for AR coefficients.
- [ ] [[06 MA models]] — calculate covariance and check invertibility.
- [ ] [[07 ARMA models]] — combine AR and MA terms using lag polynomials.
- [ ] [[10 Differencing and ARIMA]] — difference a series and interpret $(p,d,q)$.
- [ ] [[09 Hannan Rissanen estimation and model selection]] — estimate innovations, compare orders with AIC/BIC and refine by likelihood.
- [ ] [[08 ADF and KPSS tests]] — interpret both null hypotheses and p-values.

## Source coverage checklist

These checks track coverage of the source, independently of your study progress.

- [x] PDF p. 1 — time series definition, random variables, index set and joint distributions → [[01 Time series and stationarity]].
- [x] PDF pp. 2–3 — strict and weak stationarity, mean, variance, autocovariance and ACF → [[01 Time series and stationarity]], [[02 Autocovariance ACF and PACF]].
- [x] PDF p. 4 — white noise and Wold representation → [[01 Time series and stationarity]], [[04 Lag operators and Wold representation]].
- [x] PDF pp. 4–7 — linear projection, lagged data matrix, OLS fitted values and residual checks → [[03 Linear projection and OLS]].
- [x] PDF pp. 7–10 — lag and lead operators, Wold filter, impulse and cumulative responses, inverse filter → [[04 Lag operators and Wold representation]].
- [x] PDF pp. 10–12 — invertibility and infinite autoregression, ARMA equation and lag polynomials → [[04 Lag operators and Wold representation]], [[07 ARMA models]].
- [x] PDF pp. 12–15 — AR model, intercept and mean, root condition, Yule–Walker equations and innovation variance → [[05 AR models and Yule Walker equations]].
- [x] PDF pp. 15–16 — MA model, invertibility, mean, variance and autocovariance → [[06 MA models]].
- [x] PDF pp. 16–18 — differencing, polynomial trends, random walk, drift and ARIMA → [[10 Differencing and ARIMA]].
- [x] PDF pp. 18–22 — stationarity preparation, long AR fit, residuals, candidate ARMA regressions, AIC/BIC and maximum likelihood → [[09 Hannan Rissanen estimation and model selection]].
- [x] PDF pp. 19–22 — ACF/PACF order suggestions and significance bands → [[02 Autocovariance ACF and PACF]].
- [x] PDF pp. 23–24 — ADF and KPSS hypotheses and decisions → [[08 ADF and KPSS tests]].

## Extra reading from the vault PDFs

Use [Unit 1](../Time_Series_Analysis__Unit_1.pdf) for descriptive examples, decomposition, dependence and trend estimation. Its sections on stationarity and correlation support the first two topics.

Use [time series analysis](../time%20series%20analysis.pdf) for mathematical reference. Sections 1–2 cover stationary models and ARMA, and section 7 covers fitting and forecasting. Spectral methods and state-space models go beyond this TMA-1 guide.

## How to practice

1. Read one topic and explain the idea without looking.
2. Recalculate its worked example before reading the answer.
3. Return to the corresponding source pages and compare notation.
4. Mark the study checkbox when you can explain and use the result.

The numerical examples are teaching examples built for this guide. The source is mostly handwritten definitions and symbolic steps.
