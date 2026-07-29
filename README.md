# IMDB-movies-insights
# IMDb Movies Dataset – Data Cleaning Report

## Overview

This project focuses on cleaning and preparing an IMDb movies dataset for analysis. The original dataset contained missing values, inconsistent data types, duplicate records, and formatting issues. The objective was to transform the raw dataset into a clean, consistent, and analysis-ready DataFrame.

## Dataset

The dataset contains information about movies, including:

* Title
* Summary
* Director
* Writer
* Main Genres
* Motion Picture Rating
* Release Year
* Runtime (Minutes)
* Rating (Out of 10)
* Number of Ratings (in thousands)
* Budget (in millions)
* Gross in US & Canada (in millions)
* Gross Worldwide (in millions)
* Opening Weekend in US & Canada
* Gross Opening Weekend (in millions)

## Data Cleaning Steps

The following cleaning tasks were performed:

1. Loaded the dataset using Pandas.
2. Examined the dataset structure using `.info()`, `.shape()`, and `.head()`.
3. Checked for missing values using `.isna().sum()`.
4. Removed rows containing missing values where appropriate.
5. Removed duplicate records.
6. Corrected data types of numeric columns.
7. Standardized text columns by removing extra spaces.
8. Renamed columns where necessary for consistency.
9. Verified that all remaining columns had the correct data types.
10. Confirmed that the cleaned dataset contained no missing values.


## Problem

A huge amount of gross data, budget and ratings were missing.

## Approach

I created a missing-value report to identify which columns contained missing information and how much data was unavailable in each column so that data shoudl be reliable because the missing data was huge. I calculated both the number of missing values and the percentage of missing values to understand the impact of missing data on the dataset. After identifying important columns with missing values, such as budget, gross earnings, ratings, writers, and opening weekend information, I analyzed their importance and decided how they should be handled.

I also cleaned the dataset by standardizing column names, removing extra spaces, converting data types (such as dates and numeric values), and handling missing values where appropriate. Finally, I performed basic analysis using statistics and charts to understand movie characteristics, including runtime, ratings, release trends, and financial performance.

## Results

1. The graph shows the movies usually were R rated and then PG-13 but alarming is that on 4th number we can see unknown rated movies so one cannot judge the movie.
2. The presence of extreme values (minimum $0M and maximum $30,000M) suggests that some budget records may require further validation.
3. There are few movies which are top in the list mentioned above and In 2023, the most movies were released and in 1975 only 1 was released.

## Tools

Python, pandas

## What I learned

Most people dont believe in the ratings of IMDB and the reason is above well Data accuracy is very important as well as knowing about missing values. I learned that data cleaning is an essential step before analysis. Handling missing values, standardizing data, and checking for outliers helped me improve data quality.

clone this repository
https://github.com/bihakhan1-spec/IMDB-movies-insights.git
