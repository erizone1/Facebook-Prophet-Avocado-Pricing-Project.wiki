# Welcome to the Facebook-Prophet-Avocado-Pricing-Project wiki!

## Facebook Prophet


2) How does it work? Prophet Equation
The procedure makes use of a decomposable time series model with three main model components: trend, seasonality, and holidays.

Similar to a generalized additive model (GAM), with time as a regressor, Prophet fits several linear and non-linear functions of time as components. In its simplest form:

y(t) = g(t) + s(t) + h(t) + e(t)
where:
* g(t)   trend models non-periodic changes (i.e. growth over time)
* s(t)   seasonality presents periodic changes (i.e. weekly, monthly, yearly)
* h(t)   ties in effects of holidays (on potentially irregular schedules ≥ 1 day(s))
* e(t)   covers idiosyncratic changes not accommodated by the model