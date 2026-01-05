# Automotive Sales Analytics (BMW-Style Business Analysis)

This project analyzes automotive sales data to identify key drivers of high sales performance using Python, pandas, and NumPy.  
The analysis focuses on pricing efficiency, vehicle characteristics, and regional trends, inspired by real-world automotive business scenarios.

## Problem Statement

Automotive companies operate in highly competitive markets where pricing, vehicle features, and regional preferences directly impact sales performance.

The goal of this project is to:
- Understand what differentiates high-selling vehicles from low-selling ones
- Identify key performance indicators (KPIs) that drive sales volume
- Provide data-driven insights that can support business and strategic decisions
- 
## Dataset Overview

The dataset contains automotive sales information across different vehicle models and regions.

Key columns include:
- Model: Vehicle model name
- Year: Manufacturing year
- Region: Sales region
- Fuel_Type: Petrol, Diesel, or Hybrid
- Transmission: Manual or Automatic
- Engine_Size_L: Engine size in liters
- Mileage_KM: Vehicle mileage
- Price_USD: Sale price
- Sales_Volume: Units sold
- Sales_Classification: High or Low sales category

## Tools & Skills Used

- Python
- pandas
- NumPy
- Data Cleaning & Validation
- Feature Engineering
- KPI Definition & Analysis
- Business-Oriented Data Analysis

## Methodology

1. Data loading and validation
2. Exploratory data analysis
3. Feature engineering (Car Age, Price per KM)
4. KPI definition and computation
5. Comparative analysis between High and Low sales
6. Regional and model-level performance analysis
7. Business insight generation

## Key Performance Indicators (KPIs)

- Average Sales Volume
- High Sales Rate
- Average Price per KM (Value Efficiency)
- Average Car Age
- Average Engine Size

## Key Insights

- Value efficiency (Price per KM) is the strongest driver of high sales performance.
- Vehicle age and engine size show minimal impact on sales classification.
- Sales performance varies significantly across regions.
- A small subset of models contributes disproportionately to total sales volume.

## Business Recommendations

- Optimize pricing strategies around value-per-usage metrics.
- Emphasize ownership economics in marketing campaigns.
- Apply region-specific sales and pricing strategies.
- Focus investment and promotions on top-performing models.

## Project Structure

Automotive-Sales-Analytics/
│
├── data/
│   └── BMW.csv
│
├── notebooks/
│   └── automotive_sales_analysis.ipynb
│
├── README.md
└── requirements.txt
