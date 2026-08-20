# DecodeLabs Data Analytics Project 2 – Exploratory Data Analysis (EDA)

## Project Overview

This project was completed as part of the **DecodeLabs Data Analytics Internship – Project 2**.

The main objective of this project is to perform **Exploratory Data Analysis (EDA)** on the given dataset to understand patterns, trends, distributions, and outliers.

## Tool Used

* Microsoft Excel

## Dataset Overview

The dataset contains **1200 records** with multiple columns related to customer orders, products, quantity, pricing, payment methods, order status, referral sources, and total order value.

Important numerical columns analyzed:

* Quantity
* Unit Price
* Total Price

## Analysis Performed

The following EDA tasks were performed:

* Basic descriptive statistics
* Count calculation
* Mean calculation
* Median calculation
* Minimum and Maximum values
* First Quartile (Q1)
* Third Quartile (Q3)
* Standard Deviation
* Five Number Summary
* Total Price distribution analysis
* Frequency analysis
* Histogram visualization
* IQR-based outlier detection
* Correlation analysis
* Key observations and summary

## Basic Statistics

| Metric             | Quantity | Unit Price | Total Price |
| ------------------ | -------: | ---------: | ----------: |
| Count              |     1200 |       1200 |        1200 |
| Mean               |     2.95 |     356.41 |     1053.97 |
| Median             |        3 |     364.21 |      823.62 |
| Minimum            |        1 |      11.39 |       11.39 |
| Maximum            |        5 |     699.93 |     3456.40 |
| Q1                 |        2 |     186.06 |      410.52 |
| Q3                 |        4 |     521.57 |     1578.48 |
| Standard Deviation |     1.41 |     197.18 |      819.86 |

## Total Price Distribution

The Total Price values were grouped into different ranges to understand their frequency distribution.

| Total Price Range | Frequency |
| ----------------- | --------: |
| 0–500             |       383 |
| 500–1000          |       305 |
| 1000–1500         |       190 |
| 1500–2000         |       142 |
| 2000–2500         |        86 |
| 2500–3000         |        60 |
| 3000–3500         |        34 |

Most orders are concentrated in the lower Total Price ranges, while the frequency gradually decreases as the order value increases.

## Outlier Analysis

Outliers in the **Total Price** column were detected using the **IQR Method**.

* Q1 = 410.52
* Q3 = 1578.48
* IQR = 1167.96
* Lower Bound = -1341.42
* Upper Bound = 3330.41
* Total Outliers Detected = 8

Values below the Lower Bound or above the Upper Bound were considered outliers.

## Correlation Analysis

Correlation analysis was also performed to understand relationships between numerical variables.

Examples:

* Quantity vs Total Sales
* Unit Price vs Total Sales

This helped identify whether the variables had a positive, negative, or little/no linear relationship.

## Key Findings

* The mean Total Price is higher than the median, showing that some high-value orders increase the average.
* Most transactions fall within the lower Total Price ranges.
* The number of orders decreases as the Total Price range increases.
* A small number of high-value Total Price records were identified as outliers using the IQR method.
* Outliers were analyzed rather than automatically removed because they may represent valid high-value transactions.
* Descriptive statistics and visualizations helped provide a clearer understanding of the dataset.

## Skills Demonstrated

* Exploratory Data Analysis
* Microsoft Excel
* Descriptive Statistics
* Data Distribution Analysis
* Outlier Detection
* Correlation Analysis
* Data Visualization
* Analytical Thinking

## Project Files

* Original Dataset
* EDA Analysis Workbook
* Outlier Analysis
* Charts
* Summary Sheet

## Conclusion

This project provided hands-on experience in performing Exploratory Data Analysis using Microsoft Excel. The analysis helped identify important patterns, distributions, relationships, and outliers within the dataset and transformed raw data into meaningful analytical insights.
