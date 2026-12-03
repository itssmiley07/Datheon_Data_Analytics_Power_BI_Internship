# Superstore Sales Analysis Dashboard – Power BI

## Project Overview

This project focuses on developing an interactive Power BI dashboard to analyze Superstore sales performance and provide meaningful business insights.

The dashboard helps management understand sales trends, profitability, regional performance, and product category performance through interactive visualizations, filters, and KPIs.

## Project Objectives

- Analyze overall sales and profit performance.
- Track important business KPIs.
- Identify monthly sales trends and patterns.
- Compare sales performance across different regions.
- Analyze category and sub-category performance.
- Build an interactive dashboard using Power BI.
- Support data-driven business decision-making.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel
- Data Visualization

## Dataset

The project uses Superstore sales data containing information about customer orders, products, sales, profits, regions, categories, and order dates.

The dataset is used for data cleaning, transformation, analysis, and dashboard development.

## Dashboard Features

### 1. Executive Overview
- Total Sales KPI
- Total Profit KPI
- Total Orders KPI
- Profit Margin KPI
- Monthly Sales Trend
- Sales by Region
- Sales by Category
- Interactive Date and Region slicers

### 2. Sales & Product Analysis
- Category-wise sales analysis
- Sub-category performance
- Product profitability analysis
- Comparison of sales and profit

### 3. Interactive Dashboard Functionality
- Dynamic slicers and filters
- Drill-down analysis
- Drill-through functionality
- Interactive charts and visualizations
- Cross-filtering between visuals

## Key DAX Measures

The following DAX measures are used to calculate important business metrics:

**Total Sales**
```dax
Total Sales = SUM(Orders[Sales])
```

**Total Profit**
```dax
Total Profit = SUM(Orders[Profit])
```

**Total Orders**
```dax
Total Orders = DISTINCTCOUNT(Orders[Order ID])
```

**Profit Margin**
```dax
Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)
```

## Project Structure

```text
Task_2_Superstore_PowerBI_Dashboard/
│
├── Dataset/
│   └── Sales_Dataset.xlsx
│
├── PowerBI/
│   └── Superstore_Sales_Dashboard.pbix
│
├── Screenshots/
│   └── Dashboard_Screenshot.png
│
└── README.md
```

## Business Value

This dashboard helps business stakeholders:

- Monitor overall business performance.
- Identify profitable and underperforming product categories.
- Understand regional sales performance.
- Track monthly sales trends.
- Make informed business decisions using interactive reports.

## How to Run the Project

1. Download or clone this repository.
2. Open the `Task_2_Superstore_PowerBI_Dashboard` folder.
3. Navigate to the `PowerBI` folder.
4. Open `Superstore_Sales_Dashboard.pbix` using Power BI Desktop.
5. Refresh the dataset if required.
6. Explore the dashboard using slicers, filters, and interactive visuals.

## Project Deliverables

- Power BI dashboard (`.pbix`)
- Dashboard PDF export (if included)
- Dashboard screenshots
- Project documentation

## Author

**Datheon Data Analytics & Power BI Internship**

