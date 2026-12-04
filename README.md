# Statistical-Analysis-of-Sales-Data
Sales data analysis using Python and Pandas. Includes data exploration, missing value handling, data transformation, statistical analysis, grouping, aggregation, and merging.

## Project Overview
This project focuses on analyzing sales data using Python and the Pandas library. The main purpose of this project is to understand the sales dataset, identify missing values, perform data cleaning, apply data transformation techniques, and generate statistical summaries.

## Project Objectives
- To explore and understand the sales dataset.
- To identify missing values in the dataset.
- To perform basic data cleaning and data transformation.
- To calculate statistical summaries.
- To analyze sales based on products and coupon types.
- To understand DataFrame grouping, aggregation, merging, and joining.

## Tools and Technologies
- Python
- Pandas
- Jupyter Notebook
- CSV Dataset

## Dataset Description
The project uses a dataset named `SalesData.csv`.

- Total Records: 4,275
- Total Columns: 13

The dataset contains Transaction Date, Customer Age, Coupon Type, Payment Method, Sales Person, Country, City, Product, Price, Units, Sales, and Profit.

## Project Explanation

### 1. Data Loading and Exploration
Loaded the sales dataset using Pandas `read_csv()` function. Used `head()`, `tail()`, and `shape` to understand the dataset structure.

### 2. Missing Values Analysis
Identified missing values using `isnull()` and `isnull().sum()`. Checked missing values in individual columns and rows.

### 3. Data Cleaning
Demonstrated handling missing values using `fillna()`. Created a new column named `Sales_fillNA` by filling missing Sales values with the mean Sales value.

### 4. Data Transformation
Converted the Units column into an integer data type after filling missing values with its mean. Created a new column called `New Price` by multiplying the original Price by 2.

### 5. Grouping and Aggregation
Used `groupby()` and aggregation functions to calculate average and total sales based on Product and Coupon Type. Also calculated mean, sum, and count for different coupon categories.

### 6. Merging and Joining
Practiced different types of DataFrame joins using sample datasets:
- Inner Join
- Outer Join
- Left Join
- Right Join

## Conclusion
This project helped me understand the fundamentals of data analysis using Python and Pandas. I practiced data exploration, missing value identification, data transformation, statistical analysis, grouping, aggregation, and joining techniques.


- `SalesData.csv` – Dataset used for analysis.
- `README.md` – Project documentation.
- `Statistical_Analysis_of_Sales_Data_Report.pdf` – Project report.
