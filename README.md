#  Markov Chain Monte Carlo algorithm and Flight Data Analysis (ST2195)

## Overview
This repository contains the coursework for ST2195 - Programming for Data Science.
The project is divided into two main components:
1. Markov Chain Monte Carlo (MCMC) – implementing the Random Walk Metropolis–Hastings algorithm.
2. Flight Data Analysis – large-scale analysis of US commercial flight records (1998–2007) from the ASA Data Expo.

Both parts use Python and R, following reproducible data science practices

## Part 1 - Markov Chain Monte Carlo (MCMC)

**Objective:**  
To implement the Random Walk Metropolis–Hastings algorithm in order to generate samples from a specified target probability density function. The quality of the generated samples is evaluated using graphical diagnostics, Monte Carlo estimates of summary statistics, and convergence assessment based on the R-hat convergence statistic.

**Key outcomes:**
- Histogram and kernel density estimates of the generated samples
- Visual comparison with the true target density function
- Monte Carlo estimates of the sample mean and sample standard deviation
- R-hat diagnostic analysis across different proposal variances
- Convergence evaluation using multiple Markov chains

## Part 2: Flights Data Analysis (1998–2007)
Data sourced from the ASA Statistical Computing and Graphics Data Expo, consisting of over 120 million US commercial flight records.

A subset of 10 consecutive years (1998–2007) is used for analysis.

### Data Cleaning & Preprocessing
- Chunk-based data loading for memory efficiency
- Type conversion based on provided variable descriptions
- Removal of duplicates and invalid records
- Handling of missing values (delays, cancellations, diversions)
- Creation of delayed-flights-only datasets

### Exploratory Data Analysis (EDA)
- Yearly trends of total flights and delays
- Comparison of average arrival and departure delays
- Distribution of delay reasons
- Cancellation trends and causes

### Research Questions
(a) What are the best times and days of the week to minimise delays each year?
- Best time: Morning (05:00 – 12:00)
- Best day: Saturday

(b) Evaluate whether older planes suffer more delays on a year-to-year basis.
-  No consistent pattern supports that older planes are delayed more often.

(c) Logistic regression for flight diversion probability
- Flight distance has the strongest positive effect
- Coefficients visualized across years

## Tools Used
- Programming Languages: Python, R
- Python Libraries: pandas, numpy, matplotlib, scikit-learn
- R Libraries: data.table, dplyr, tidyr, magrittr, ggplot2

## Skills Demonstrated
- MCMC Simulation & Monte Carlo Estimation
- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Data Visualization 
- Machine Learning Model Development and Evaluation
