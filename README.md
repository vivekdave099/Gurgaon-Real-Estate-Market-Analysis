# Gurgaon Real Estate Market Analysis

## 1. Project Overview

This project focuses on Exploratory Data Analysis (EDA) of residential properties in Gurgaon using Python.

The objective is to analyze real estate pricing patterns, identify premium localities, compare property configurations, and understand the factors influencing property prices.

## 2. Objectives

The project aims to answer the following 10 business questions:

1. Which is the costliest flat in the dataset?
2. Which locality has the highest average price?
3. Which locality has the highest rate per square foot?
4. Do ready-to-move properties cost more than under-construction properties?
5. Do RERA-approved properties command a price premium?
6. How does area impact property price?
7. Which BHK configuration is the most expensive on average?
8. Which property type is the costliest?
9. Do certain builders or companies consistently price higher?
10. Are larger homes more expensive per square foot?

## 3. Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn

## 4. Dataset Description

The dataset contains residential property listings from different localities in Gurgaon.

It includes information such as:

- Property price
- Area (sq ft)
- Rate per square foot
- Locality
- BHK configuration
- Property type
- Builder/company name
- RERA approval status
- Property status
- Society name

## 5. Data Cleaning and Preparation

The following data cleaning operations were performed:

- Standardized column names.
- Removed duplicate records.
- Converted price, area, and rate per square foot into numeric data types.
- Cleaned categorical columns.
- Standardized property status and flat type values.
- Corrected inconsistent company names.
- Converted RERA approval values into Boolean values.

## 6. Exploratory Data Analysis

The analysis includes:

- Locality-wise average property price.
- Locality-wise average rate per square foot.
- Ready-to-move vs under-construction price comparison.
- RERA-approved vs non-approved property price comparison.
- Area vs property price relationship.
- BHK-wise property price analysis.
- Property-type price comparison.
- Builder-wise pricing analysis.
- Area vs rate per square foot relationship.

## 7. Visualizations

The project uses Seaborn and Matplotlib to visualize relationships between:

- Property area and total price.
- Property area and rate per square foot.

## 8. Key Learnings

- Data cleaning is essential before performing analysis.
- GroupBy operations help compare property prices across different categories.
- Visualization helps identify trends and relationships.
- Property area does not necessarily determine the rate per square foot.
- Locality and property characteristics are important factors in real estate pricing.

## 9. Project Structure

```text
Gurgaon-Real-Estate-Market-Analysis/
│
├── main.py
├── data.csv
├── README.md
├── requirements.txt
│
├── documentation/
│   └── Gurgaon_Real_Estate_Market_Analysis_Report.pdf
│
└── images/
    ├── area_vs_price.png
    └── area_vs_rate.png
```

## 10. Installation and Execution

### Step 1: Clone the repository

```bash
git clone https://github.com/vivekdave099/Gurgaon-Real-Estate-Market-Analysis.git
```

### Step 2: Navigate to the project folder

```bash
cd Gurgaon-Real-Estate-Market-Analysis
```

### Step 3: Install required libraries

```bash
pip install -r requirements.txt
```

### Step 4: Run the Python script

```bash
python main.py
```

## 11. Conclusion

This project demonstrates the use of Python for real-world data cleaning, exploratory data analysis, statistical comparisons, and data visualization.

It provides insights into Gurgaon residential real estate listings and demonstrates how data analysis can support better understanding of property pricing patterns.

## 12. Author

**Vivek Dave**

Data Analysis | Python | SQL | Power BI