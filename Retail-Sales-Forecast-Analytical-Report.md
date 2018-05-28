# Loan Default Analyses

## Contents
_Introductory Information_    
[Introduction](#introduction)   
[Data Sources](#data-source)   

_Data Cleaning and Analysis_   
[Preliminary Analyses: Retail Sales Time Series](#preliminary-analyses)

_Concluding Remarks and Information_   

## Introduction 
In this report, I examine the characteristics of monthly time series data on national retail sales (in the US). I then split the time series into training and testing subsets and evaluate six forecasting models: naive, Holt-Winters exponential smoothing, ETS, ARIMA, dynamic harmonic regression, and TBATS.

NOTE: The following report provides a detailed description of my analyses. To obtain the files used for analysis, see the repository home page.

## Data source
Data for these analyses are taken from the [US Census Bureau](https://www.census.gov/econ/currentdata/dbsearch?program=MRTS&startYear=1992&endYear=2018&categories=44000&dataType=SM&geoLevel=US&notAdjusted=1&submit=GET+DATA&releaseScheduleId=). Values are national monthly sales for all retail trade, beginning in January 1992 and ending in December 2017. The minimum monthly sales was $131B and the maximum was $502B.

## Data Cleaning and Analysis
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
ggsave("plot_sales.png")

seasonplot_colors <- brewer.pal(9, "Reds")
seasonplot_colors <- colorRampPalette(seasonplot_colors)(26)
plot_seasonality <- ggseasonplot(ts[,"SALES"], col = seasonplot_colors) +
                    labs(title = "Seasonality in Monthly Retail Sales",
                         x = "Month", 
                         y = "Monthly Retail Sales (in billions)") + 
                    theme(plot.title = element_text(hjust = 0.5)) 
plot_seasonality
```
<img src="https://github.com/nrgreenup/sales-forecast/blob/master/graphs/plot_sales.png" width="700"><img src="https://github.com/nrgreenup/sales-forecast/blob/master/graphs/plot_seasonality.png" width="700">

** MORE COMING SOON ** 