# Sales Performance Dashboard

## Overview
This project analyzes sales data to identify trends, top-performing products, regions, and other key metrics.
The goal is to provide actionable insights for improving sales performance and profitability.
The final deliverable is an interactive dashboard that visualizes the data and highlights key findings.

## Dataset
The dataset used for this project is the Superstore Dataset, which contains sales, profit, and customer data for a fictional retail store.
It includes the following columns:
- Order ID
- Product Name
- Category
- Sub-Category
- Sales
- Profit
- Region
- State
- Customer Segment
- Order Date

The dataset can be downloaded from Kaggle: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

## Tools Used
- Data cleaning and analysis: Python (pandas)
- Charts: Matplotlib, Seaborn
- Dashboard: Flask and Chart.js


## Key Metrics
The dashboard focuses on the following metrics:
1. Total Sales: Sum of all sales.
2. Total Profit: Sum of all profits.
3. Profit Margin: (Total Profit / Total Sales) * 100.
4. Sales by Region: Breakdown of sales across different regions.
5. Sales by Product Category: Breakdown of sales by product category (e.g., Furniture, Office Supplies, Technology).
6. Monthly/Quarterly Sales Trends: Line chart showing sales over time.
7. Top-Performing Products: List of top 5 products by sales.
8. Customer Segmentation: Sales by customer segment (e.g., Corporate, Home Office, Consumer).

## Steps
1. Data Cleaning:
   - Handled missing values and removed duplicates.
   - Formatted columns (e.g., dates, currency).
   - Created additional columns for analysis (e.g., Month, Quarter, Profit Margin).

2. Data Analysis:
   - Calculated key metrics (e.g., total sales, profit margin).
   - Identified trends and patterns (e.g., seasonality, regional performance).

3. Visualization:
   - Created charts and graphs to represent the data.
   - Combined visualizations into an interactive dashboard.

4. Dashboard Creation:
   - Built the dashboard with Flask and Chart.js.

## Insights
- Top-Performing Region: The West region generated the highest sales ($725K).
- Lowest Profit Margin: The Furniture category had the lowest profit margin (2.5%).
- Seasonality: Sales were highest in Q4.
- Customer Segment: Consumer customers contributed the most to total sales ($1.16M).

## How to Use the Dashboard
```bash
pip install flask flask-cors pandas openpyxl
python app.py
```

Open http://127.0.0.1:5000 and hover over the charts for details.


## Files in This Repository
- Superstore.xlsx: the dataset
- app.py: Flask app that calculates the metrics
- index.html: the dashboard page
- sales_analysis.py: data cleaning and charts


## Future Improvements
- Incorporate real-time data for live updates.
- Add predictive analytics to forecast future sales.
- Include more granular customer insights (e.g., customer lifetime value).

## Author
Long Hoang Khang Bi
longkhang1106@gmail.com

## License
This project is licensed under the MIT License. See the LICENSE file for details.
