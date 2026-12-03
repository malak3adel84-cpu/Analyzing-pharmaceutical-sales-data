# Pharmaceutical Sales Data Analysis

## Project Overview

This project focuses on analyzing pharmaceutical sales data using Python. The goal is to explore sales patterns across different drug categories (ATC codes), identify top-performing categories, and investigate seasonal trends in respiratory drug sales.

## Dataset

The dataset was obtained from Kaggle:

[Pharma Sales Data – Kaggle](https://www.kaggle.com/milanzdravkovic/pharma-sales-data)

The analysis uses the `salesdaily.csv` file, which contains daily pharmaceutical sales records.

### Dataset Features

- `datum`: Date of sales.
- `M01AB`, `M01AE`, `N02BA`, `N02BE`: Drug categories.
- `N05B`, `N05C`: Drug categories.
- `R03`, `R06`: Drug categories.
- `Year`: Year of the record.
- `Month`: Month of the record.
- `Hour`: Hour-related feature provided in the dataset.
- `Weekday Name`: Day of the week.

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- NumPy

## Analysis Questions

The project investigates the following questions:

1. What are the total sales quantities for each drug category (ATC code)?
2. Which individual drug brands have the highest total sales?
3. Which three drug categories have the highest sales in January 2015, July 2016, and September 2017?
4. Which drug category recorded the highest total sales in 2017?
5. Which drug category has the highest average daily sales?
6. Are respiratory drugs (R03) sold more during specific months?

## Key Findings

- N02BE recorded the highest overall sales, with approximately 63,005.40.
- N02BE ranked first in all three selected months.
- N02BE had the highest total sales in 2017, reaching approximately 9,258.80.
- N02BE also recorded the highest average daily sales, at approximately 29.92.
- R03 sales showed a seasonal pattern, with December recording the highest average daily sales (7.92) and July the lowest (2.96).

## Data Limitations

The available dataset contains aggregated daily sales by ATC drug categories rather than individual drug brand names.

Therefore, the analysis cannot identify the highest-selling individual drug brands without an additional dataset containing brand-level information.

## Project Structure

```text
Analysing-pharmaceutical-sales-data/
│
├── data/
│   └── salesdaily.csv
│
├── notebooks/
│   └── pharmaceutical_sales_analysis.ipynb
│
├── images/
│   └── charts/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation

Install the required libraries:

```bash
pip install pandas matplotlib numpy jupyter
```

## How to Run

1. Clone this repository.
2. Install the required libraries.
3. Open Jupyter Notebook.
4. Run `pharmaceutical_sales_analysis.ipynb`.

## Author

Data Analysis Project – Pharmaceutical Sales Analysis
## Dataset License and Attribution

The dataset used in this project is provided under the **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** license.

- Source: [Pharma Sales Data – Kaggle](https://www.kaggle.com/datasets/milanzdravkovic/pharma-sales-data)
- License: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)
- Changes: The original dataset was used for exploratory data analysis. No changes were made to the original CSV file.

This project is for educational and non-commercial purposes only.

Project URL: https://github.com/malak3adel84-cpu/Analyzing-pharmaceutical-sales-data
