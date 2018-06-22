# Loan Default Analyses

## Contents
_Introductory Information_    
[Introduction](#introduction)   
[Data Sources](#data-source)   

_Data Cleaning and Analysis_   
[Data Import](#data-import)    
[Preliminary Analyses: Retail Sales Time Series](#preliminary-analyses)   
[Naive Forecast](#naive-forecast)

_Concluding Remarks and Information_   

## Introduction 
In this report, I examine the characteristics of monthly time series data on national retail sales (in the US). I then split the time series into training and testing subsets and evaluate six forecasting models: naive, Holt-Winters exponential smoothing, ETS, ARIMA, dynamic harmonic regression, and TBATS.

NOTE: The following report provides a detailed description of my analyses. To obtain the files used for analysis, see the repository home page.

## Data source
Data for these analyses are taken from the [US Census Bureau](https://www.census.gov/econ/currentdata/dbsearch?program=MRTS&startYear=1992&endYear=2018&categories=44000&dataType=SM&geoLevel=US&notAdjusted=1&submit=GET+DATA&releaseScheduleId=). Values are national monthly sales for all retail trade, beginning in January 1992 and ending in December 2017. The minimum monthly sales was $131B and the maximum was $502B.

## Data Cleaning and Analysis
### Data Import

### Preliminary Analyses
I begin by visually examining characteristics of the monthly retail sales time series. The time series plot indicates a clear upward trend and seasonality in the series. The seasonal plot indicates that retail sales are highest in December and November and lowest in January and February. Forecasting models must account for both the apparent trend and seasonality. In addition, there is a clear dip in sales corresponding with the late-2000s financial crisis, though sales steadily rebound in the 2010s.
```{r}
plot_sales <- autoplot(ts[,"SALES"], ts.colour = "black") + 
  labs(title = "Monthly Retail Sales (in billions)",
       x = "Year", 
       y = "Monthly Retail Sales (in billions)") + 
  theme_bw() +
  theme(plot.title = element_text(hjust = 0.5)) 
print(plot_sales)
```
<img src="https://github.com/nrgreenup/sales-forecast/blob/master/graphs/plot_sales.png" width="500">

``` {r}
seasonplot_colors <- brewer.pal(9, "Reds")
seasonplot_colors <- colorRampPalette(seasonplot_colors)(26)
plot_seasonality <- ggseasonplot(ts[,"SALES"], col = seasonplot_colors) +
                    labs(title = "Seasonality in Monthly Retail Sales",
                         x = "Month", 
                         y = "Monthly Retail Sales (in billions)") + 
                    theme(plot.title = element_text(hjust = 0.5)) 
print(plot_seasonality)
```

<img src="https://github.com/nrgreenup/sales-forecast/blob/master/graphs/plot_seasonality.png" width="500">

### Naive Forecast
I begin with the most simplistic forecasting method for these data: the naive forecast. Where Y<sub>t</sub> is the final observation in the training data, the naive method forecasts all future values of the series to be Y<sub>t</sub>. Because this method simply sets all forecast values to the value of the last observed point in the series, it should miss out on the observed trend and seasonality in the retail sales series. 

Before fitting and evaluating the naive forecast, I specify the Box-Cox lambda parameter that will be used in many of the forecasting models. The time series plot clearly shows that the variance increases with the level of the series; in such cases, a transformation is often useful to stabilize the variation in the series. Box-Cox transformations perform this task well. Of course, when forecasting, we must back-transform the data so that the forecasts are on the scale of the original data. Thankfully, the `forecast` package handles these back-transformations easily. For more detail on Box-Cox transformations, see [Hyndman and Athanasopoulos'](https://www.otexts.org/fpp/2/4) exceptional text on time series forecasting. 
``` {r}
sales_lambda <- BoxCox.lambda(ts[,"SALES"])
```
With the transformation specified, I can now implement the naive forecast. I use data from 1992 to 2012 to train all models and reserve observations from 2013 to 2017 for testing the accuracy of each forecasting method. I implement the naive forecast as follows.
``` {r}
naiveSALES <- naive(train[,"SALES"], h = 60, lambda = sales_lambda)
naive_plot <- autoplot(naiveSALES) + 
              forecast::autolayer(test[,"SALES"], series = "Test data") +
              labs(title = "Naive Forecast",
                   x = "Year" , 
                   y = "Retail Sales (in billions)", 
                   fill = "confidence interval") +
              test_xlim +
              title_center 
print(naive_plot)

accuracy(naiveSALES, test[,"SALES"])
```
As seen in the forecast plot below, the naive forecast expectedly performs poorly, as it misses the seasonal variation and trend in the series (Note: For all forecast plots, the black line is the forecast and the red line is the observed test data). To quantify this inaccuracy, I examine the forecast's mean absolute error (MAE), which (as the name suggests) takes the mean of the absolute value of the forecast errors. MAE is a common method for evaluating forecast accuracy because of its interpretability, but it should be noted that other valuable metrics also exist (such as RMSE, root mean squared error). The MAE for the naive forecast is 32.29. On average, the forecast errs from the observed test data by $32.29B. This is not ideal; a better forecasting model needs to account for the peculiarities of the time series that the naive method fails to account for. 

<img src="https://github.com/nrgreenup/sales-forecast/blob/master/graphs/plot-naive_forecast.png" width="500">

Lastly, it is important to note that the traditional training/test split is not the only way to evaluate forecasting methods. Time-series cross-validation (TSCV) also provides a robust method for evaluating a foreast. TSCV uses multiple one-observation test sets, where forecast accuracy is computed by averaging over the test sets. For instance, we would use:
 - Observation 1 to forecast Observation 2
 - Observations 1 and 2 to forecast Observation 3
 - Observation 1, 2, and 3 to forecast Observation 4
 - And so on...

Of course, we could also examine forecasts that are more than one step ahead. 6-step forecast, for instance, would follow the following pattern:
 - Observation 1 to forecast Observation 7
 - Observations 1 and 2 to forecast Observation 8
 - And so on...

I use training/test sets for these analyses instead of TSCV because TSCV is computationally intensive, especially on long time series. Further, because the retail time series is rather lengthy, training/test sets perform well. Here, I can train the models using 20 years of monthly data and still have 5 years of data to evaluate forecasts. Nonetheless, TSCV could be implemented for the above series. For instance, using the aforementioned RMSE for evaluating forecast accuracy:
```{r}
ROOTsq <- function(u){sqrt(u^2)}
for (h in 1:12) {
     ts[,"SALES"] %>% tsCV(forecastfunction = naive, h = h) %>%
     ROOTsq() %>% mean(na.rm = TRUE) %>% print()
}
```

*** MORE COMING SOON ***