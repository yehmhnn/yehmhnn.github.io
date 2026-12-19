---
title: "Autoregressive Moving Average"
created: "2026-11-08 13:21"
tags file:
---

# The Definition (What)

**Autoregressive Moving Average (ARMA)** is a statistical model that predicts future values of a time series using both its past values and its past prediction errors.

# Why It Is Important (Why)

Many time series exhibit **temporal dependence**: their current values are influenced by what happened previously.

Two important sources of dependence are:
- **Persistence:** Previous values influence current values.
- **Past shocks:** Unexpected changes can continue influencing future observations.

Simple models often capture only one of these effects.

**ARMA combines both mechanisms**, allowing it to describe temporal patterns more flexibly without requiring a large number of parameters.

It is especially useful for forecasting stationary time series, such as fluctuations around a stable average in financial, environmental, or physiological data.

# How It Works (How)

An ARMA model combines two components:

- **AR (Autoregressive):** Uses past observations.
- **MA (Moving Average):** Uses past prediction errors.

## Step 1: Autoregressive component (AR)

The AR component assumes that the current value depends on previous values.

For an AR(1) model:

$$
x_t=\mu+\phi(x_{t-1}-\mu)+\varepsilon_t
$$

Where:
- $x_t$: Current observation.
- $x_{t-1}$: Previous observation.
- $\mu$: Long-term mean.
- $\phi$: Autoregressive coefficient, controlling how strongly the previous value influences the current value.
- $\varepsilon_t$: New random disturbance (unpredictable shock).

**Intuition:** If the previous observation was above average and $\phi>0$, the next observation is also expected to be above average.

For example, if $\mu=10$, $\phi=0.8$, and $x_{t-1}=15$:

$$
\hat{x}_t=10+0.8(15-10)=14
$$

The predicted value remains above average, but moves toward the mean.

## Step 2: Moving Average component (MA)

The MA component accounts for the influence of previous unexpected disturbances.

For an MA(1) model:

$$
x_t=\mu+\varepsilon_t+\theta\varepsilon_{t-1}
$$

Where:
- $\varepsilon_t$: Current random shock.
- $\varepsilon_{t-1}$: Previous random shock.
- $\theta$: Moving-average coefficient, controlling how strongly the previous shock affects the current observation.

**Intuition:** An unexpected event can influence not only the current observation but also the next one.

For example, if:
- $\mu=10$
- $\theta=0.5$
- $\varepsilon_{t-1}=4$

Then the prediction before observing the new shock is:

$$
\hat{x}_t=10+0.5(4)=12
$$

The previous positive shock increases the expected current value.

**Important:** The MA component uses past *errors*, not a moving average of past observations.

## Step 3: Combine AR and MA

An ARMA model combines both mechanisms.

The general ARMA($p,q$) model is:

$$
x_t=\mu+\sum_{i=1}^{p}\phi_i(x_{t-i}-\mu)+\varepsilon_t+\sum_{j=1}^{q}\theta_j\varepsilon_{t-j}
$$

Where:
- $p$: Number of previous observations used (AR order).
- $q$: Number of previous shocks used (MA order).
- $\phi_i$: Influence of past observation $x_{t-i}$.
- $\theta_j$: Influence of past shock $\varepsilon_{t-j}$.
- $\varepsilon_t$: Current unpredictable disturbance.

The simplest combined model, ARMA(1,1), is:

$$
x_t=\mu+\phi(x_{t-1}-\mu)+\varepsilon_t+\theta\varepsilon_{t-1}
$$

**Intuition:** The current value depends on:
1. Its long-term average.
2. How far the previous value was from that average.
3. The influence of the previous unexpected shock.
4. A new unpredictable shock.

## Step 4: Make predictions

Once the parameters are estimated from historical data, ARMA predicts future values by combining known past observations and estimated past shocks.

For ARMA(1,1), the one-step-ahead forecast is:

$$
\hat{x}_{t+1}=\mu+\phi(x_t-\mu)+\theta\hat{\varepsilon}_t
$$

Where:
- $x_t$: Most recent observed value.
- $\hat{\varepsilon}_t$: Estimated latest shock.
- $\hat{x}_{t+1}$: Predicted next value.

The future shock $\varepsilon_{t+1}$ is omitted because its expected value is zero.

# Additional Insights

## Direct Comparison

**ARMA vs. ARIMA**

| ARMA | ARIMA |
|---|---|
| Models stationary time series | Can handle certain nonstationary time series |
| Combines AR and MA components | Adds differencing to ARMA |
| Assumes a stable mean and dependence structure | Can remove certain trends through differencing |
| ARMA($p,q$) | ARIMA($p,d,q$) |

**Key distinction:** ARIMA introduces a differencing parameter $d$.

For example:

$$
\Delta x_t=x_t-x_{t-1}
$$

Differencing models changes between consecutive observations rather than their original levels.

When $d=0$, ARIMA($p,0,q$) is equivalent to ARMA($p,q$).

## Major Limitations

**ARMA assumes stationarity:** The statistical properties of the time series, particularly its mean, variance, and autocovariance structure, should remain stable over time.

This becomes problematic when:
- The series contains a persistent trend.
- Its variability changes substantially over time.
- Its temporal relationships change across different periods.

**Why this matters:** ARMA estimates fixed relationships from historical observations. If those relationships change, its forecasts can become unreliable.

For nonstationary series with trends, ARIMA may be more appropriate.

## Common Misconceptions

- **"Moving Average means averaging recent observations."** No. In ARMA, the MA component models the effects of current and past random shocks, not a rolling average of observed values.
- **"ARMA captures any type of temporal dependence."** No. Standard ARMA models capture linear, typically short-memory relationships. They may not adequately represent nonlinear dynamics or long-range correlations.
- **"A larger model is always more accurate."** No. Increasing $p$ and $q$ adds parameters and can lead to overfitting rather than better forecasts.

**Key takeaway:** ARMA predicts a time series by combining two sources of information: *what the series did previously (AR)* and *what unexpectedly happened previously (MA)*.
