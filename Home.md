# Welcome to the Facebook-Prophet-Avocado-Pricing-Project wiki!

## Facebook Prophet

Prophet is open source software released by Facebook's Core Data Science team: [Facebook Research Link](https://research.fb.com/blog/2017/02/prophet-forecasting-at-scale/).
It implements a procedure for forecasting time series data based on an additive model where non-linear trends are fit with yearly, weekly, daily seasonality plus holiday effects.
Prophet works best with time series that have strong seasonal effects and several seasons of historical data.

More information can be found on Github: [FB prophet Github Link](https://github.com/facebook/prophet)



### How does it work? Prophet Equation
The procedure makes use of a decomposable time series model with three main model components: trend, seasonality, and holidays.

Similar to a generalized additive model (GAM), with time as a regressor, Prophet fits several linear and non-linear functions of time as components. In its simplest form:

y(t) = g(t) + s(t) + h(t) + e(t)
where:
* g(t)   trend models non-periodic changes (i.e. growth over time)
* s(t)   seasonality presents periodic changes (i.e. weekly, monthly, yearly)
* h(t)   ties in effects of holidays (on potentially irregular schedules ≥ 1 day(s))
* e(t)   covers idiosyncratic changes not accommodated by the model

In other words, the procedure’s equation can be written: 


![Figure 1](https://miro.medium.com/max/399/1*ou96ceGd-wtOMFXSUl0Dtw.png)

Modeling seasonality as an additive component is the same approach taken by exponential smoothing… GAM formulation has the advantage that it decomposes easily and accommodates new components as necessary, for instance when a new source of seasonality is identified.
Prophet is essentially “framing the forecasting problem as a curve-fitting exercise” rather than looking explicitly at the time based dependence of each observation.

### Trend
The procedure provides two possible trend models for g(t), “a saturating growth model, and a piecewise linear model.”

#### Saturating Growth Model
If the data suggests promise of saturation — i.e. one is wrestling constraints like: cubed footage, processing power, number of people w/ Internet access— setting ```growth='logistic'``` is the move.
Typical modeling of these nonlinear, saturating trends is basically accomplished:

![https://miro.medium.com/max/282/1*Y7bCUzRTaKsdPc1JGgdb2A.png](Figure 2)


