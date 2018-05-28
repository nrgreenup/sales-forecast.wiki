# Loan Default Analyses

## Contents
_Introductory Information_    
[Introduction](#introduction)   
[Data Sources](#data-source)   

_Data Cleaning and Analysis_   
   
_Concluding Remarks and Information_   

## Introduction 
In this report, I examine the characteristics of monthly time series data on national retail sales (in the US). I then split the time series into training and testing subsets and evaluate six forecasting models: naive, Holt-Winters exponential smoothing, ETS, ARIMA, dynamic harmonic regression, and TBATS.

NOTE: The following report provides a detailed description of my analyses. To obtain the files used for analysis, see the repository home page.

## Data source
Data for these analyses are taken from the [US Census Bureau](https://www.census.gov/econ/currentdata/dbsearch?program=MRTS&startYear=1992&endYear=2018&categories=44000&dataType=SM&geoLevel=US&notAdjusted=1&submit=GET+DATA&releaseScheduleId=). Values are national monthly sales for all retail trade, beginning in January 1992 and ending in December 2017. The minimum monthly sales was $131B and the maximum was $502B.