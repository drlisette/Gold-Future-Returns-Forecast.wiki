Welcome to the Gold-Future-Returns-Forecast wiki! This page 
1. briefly describes the theoretic analysis of Gold Future returns forecast
2. shows example function calls. 
***
# Problem Description
Given a time series X = x<sub>t</sub> , t=1,2,...,T modelling Gold future returns, predict x<sub>t+1</sub>, x<sub>t+2</sub>,...,x<sub>t+k</sub> (k-step ahead). Denote &theta; to be the parameter (set) for each model.

The project deals with **rolling forecast**. In other words, each forecast covers the same amount of time. Model performance is evaluated by mean square error (MSE) and mean absolute error (MAE).

# Forecast Methods
## Constant Mean Model
A simplest linear regression model suitable for data with a quasi-normal distribution, &theta;=&mu;:

x<sub>t</sub> = &mu; + &epsilon;<sub>t</sub> 

with &mu; a constant to be determined and &epsilon;<sub>t</sub>s errors assumed to be a white noise series with an i.i.d mean of zero.

By ordinary least square (OLS) method, 

&theta; <sup>&ast;</sup> = &mu; <sup>&ast;</sup> = 1/T &Sigma;<sup>T</sup><sub>t=1</sub> x<sub>t</sub>

Examples: 

    # load the data
    pxs = ROC(getBB("GC", start = "2019-09-01", end = "2019-10-31"), type ="continuous", na.pad = FALSE)
    # 1-day ahead forecast (forecastStep=1, rolling window size = 5)
    res = getForecastCsteMean(pxs, trainDataLen = 5, forecastStep = 1, rollStep = 1,showGraph = FALSE)
    # 2-day ahead forecast (forecastStep=2, rolling window size = 5)
    res = getForecastCsteMean(pxs, trainDataLen = 5, forecastStep = 2, rollStep = 2, showGraph = TRUE) 


## Autoregressive Model
### First-order Auto-Regressive Model -- AR(1)
A widely-used time series forecast model suitable for stationary series. For a stationary, non-zero mean time series X, &theta; = (&alpha;, &beta;).

  x<sub>t</sub> = &alpha; x<sub>t-1</sub>+&beta;+&epsilon;<sub>t</sub>

with &alpha;,&beta; 2 constant coefficients to be determined and &epsilon;<sub>t</sub>s errors assumed to be a white noise series with an i.i.d mean of zero and a constant variance &sigma; = &epsilon;<sup>2</sup>.

By OLS or by Yule-Walker (YW) method, 

&alpha;<sup>*</sup> = **Cov**(X<sub>t</sub>, X<sub>t-1</sub>)/**Var**(X<sub>t-1</sub>) 

&beta;<sup>&ast;</sup> = 1/(T-1) &sigma;<sup>T</sup><sub>t=2</sub>(x<sub>t</sub> - &alpha;<sup>*</sup> x<sub>t-1</sub>)

Note that &alpha;<sup>*</sup> is X's first-order ACF/PACF coefficient.

Examples:

    # load the data
    pxs = ROC(getBB("GC", start = "2019-09-01", end = "2019-10-31"), n = 1, type ="continuous", na.pad = FALSE)
    # 1-day ahead forecast (k=1, rolling window size = 5)
    res = getForecastAR(pxs, lags = 1,  trainDataLen = 5, forecastStep = 1, rollStep = 1, showGraph = FALSE)
    # 2-day ahead forecast (k=2, rolling window size = 5)
    res = getForecastAR(pxs, lags = 1,  trainDataLen = 5, forecastStep = 2, rollStep = 2, showGraph = FALSE)

### Second-order Auto-Regressive Model -- AR(2)
For a stationary, non-zero mean time series X, &theta; = (&alpha;, &beta;, &omega;):

x<sub>t</sub> = &alpha; x<sub>t-1</sub>+&beta; x<sub>t-2</sub>+&omega;+&epsilon;<sub>t</sub> 

with &alpha;,&beta;,&omega; 3 constant coefficients to be determined and &epsilon;<sub>t</sub>s errors assumed to be a white noise series with an i.i.d mean of zero and a constant variance &sigma; = &epsilon;<sup>2</sup>.

&omega; is the intercept. By YW method,

&alpha;<sup>*</sup> = **[**&rho;(1)(1-&rho;(2))**]** / (1-&rho;(1)^2) 

&beta;<sup>*</sup> = **[**&rho;(2)-&rho;(1)<sup>2</sup>**]** / (1-&rho;(1)^2) 

Note that &beta;<sup>*</sup> is X's second-order PACF coefficient.

Examples:

    # load the data
    pxs = ROC(getBB("GC", start = "2019-09-01", end = "2019-10-31"), n = 1, type ="continuous", na.pad = FALSE)
    # 1-day ahead forecast (k=1, rolling window size = 5)
    res = getForecastAR(pxs, lags = 2,  trainDataLen = 5, forecastStep = 1, rollStep = 1, showGraph = FALSE)
    # 2-day ahead forecast (k=2, rolling window size = 5)
    res = getForecastAR(pxs, lags = 2,  trainDataLen = 5, forecastStep = 2, rollStep = 2, showGraph = FALSE)

## PCA Multiple Regression Model
For a stationary time series X, the multiple regression model is:

x<sub>t</sub> = &mu;<sub>t</sub> + &epsilon;<sub>t</sub> = &mu; + &sigma;<sup>n</sup><sub>i=1</sub>&alpha;<sub>i</sub> y<sub>it</sub> + &sigma;<sup>p</sup><sub>j=1</sub>&beta;<sub>j</sub>x<sub>t-j</sub> + &epsilon;<sub>t</sub> 

n, p are positive integers and &mu;, &alpha;<sub>i</sub>, &beta;<sub>j</sub> constant coefficients to be determined and &epsilon;<sub>t</sub>s errors assumed to be a white noise series with an i.i.d mean of zero and a constant variance &sigma; = &epsilon;<sup>2</sup>.

PCA analysis is performed before multiple regression to avoid the possible multicollinearity between explanatory variables x<sub>t-j</sub>s and y<sub>it</sub>s. PCA generates new explanatory variables z<sub>it</sub>s:

x<sub>t</sub> = &mu; + &sigma;<sup>m</sup><sub>i=1</sub>&omega;<sub>i</sub> z<sub>it</sub> + &epsilon;<sub>t</sub> 

The optimal coefficients can be obtained by OLS method.

Example:
    
    # 1-day ahead forecast (k=1, p=2, n=ncol(pxs), rolling window size = 20)
    res = getForecastPCA(pxs, maxLagOrder = 2, windowSize = 20, forecastHorizon = 1, level = 0.8, showGraph = TRUE)

# Investment Strategy Building
Build the simplest strategy based on the forecasts: all-in or all-out without leverage. For strategy mechanism details, please check Alphien's [payout strategy](https://wiki.alphien.com/ALwiki/Guide_to_lag_in_Alphien) wikipage section "what is lag?" and "lag in computing returns" (lag=1).

Example:

    # build strategy
    algoEngine("GC",type = "MM") %>%
    payout(SomePayout,model="PCA-LR",window=20) -> strategy
    # evaluate strategy and visualize performance
    strategy = evaluate(strategy)
    backtest(strategy)
