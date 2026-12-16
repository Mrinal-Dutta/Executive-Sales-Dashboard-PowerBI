# 📊 Executive Sales Dashboard | Power BI

An interactive **Executive Sales Dashboard** built using Microsoft Power BI to analyze sales performance, revenue trends, profitability, product categories, sales channels, and country-wise performance.

This dashboard provides business insights through interactive visualizations and KPI cards, helping users understand sales performance and identify top-performing and low-performing areas.

## 📌 Project Overview

The objective of this project is to create an interactive sales dashboard that transforms raw sales data into meaningful business insights.

The dashboard allows users to monitor key performance indicators, analyze monthly revenue and profit trends, compare sales channels, and evaluate country-wise and product-wise performance.

## 📸 Dashboard Preview

![Executive Sales Dashboard](images/dashboard.png)

## 🎯 Key Performance Indicators (KPIs)

The dashboard tracks the following business metrics:

| KPI | Value |
|---|---:|
| Total Revenue | 645.22K |
| Total Gross Profit | 296.38K |
| Gross Margin | 45.94% |
| Total Quantity | 6,698 |
| Total Orders | 2,707 |

*Note: Values represent the dashboard snapshot with all filters selected as All.*

## 📈 Dashboard Features

### 1. Monthly Revenue & Profit Analysis
- Month-wise revenue and gross profit trends.
- Comparison of revenue and profitability.
- Identification of monthly performance patterns.

### 2. Country-wise Sales Analysis
- Top 5 countries by revenue.
- Bottom 5 countries by revenue.
- Geographical sales distribution using a map visualization.

### 3. Sales Channel Analysis
- Revenue contribution from different sales channels.
- Online Store
- Corporate
- Retail Partners
- Marketplace

### 4. Product Category Analysis
- Revenue contribution by product category.
- Hiking
- Camping
- Travel
- Cycling
- Fitness

### 5. Interactive Filters (Slicers)

Users can dynamically filter the dashboard using:

- Quarter
- Month Name
- Product Category
- Country

All visualizations update according to the selected filters.

## 🛠️ Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Data Visualization
- Data Modeling

## 📊 Key Business Insights

Based on the displayed dashboard:

- Total revenue stands at 645.22K.
- Total gross profit is 296.38K.
- Gross margin is approximately 45.94%.
- Online Store contributes the highest revenue share among the displayed sales channels.
- United Kingdom ranks first among the displayed top five countries by revenue.
- Belgium appears among the bottom five countries by revenue.
- Hiking has the highest revenue contribution among the displayed product categories.

## 🧮 DAX Measures

The dashboard uses DAX measures to calculate important business metrics, including:

- Total Revenue
- Total Gross Profit
- Gross Margin
- Total Quantity
- Total Orders

Example:

```dax
Total Orders = DISTINCTCOUNT(Sales_data[ID])
```

## 🚀 How to Use

1. Download or clone this repository.
2. Download and install Microsoft Power BI Desktop.
3. Open the `.pbix` project file.
4. Explore the dashboard using the interactive slicers.
5. Analyze sales performance across different dimensions.

## 💡 Learning Outcomes

Through this project, I practiced:

- Creating interactive Power BI dashboards.
- Writing DAX measures.
- Designing KPI cards.
- Building different types of visualizations.
- Analyzing sales and profitability.
- Using slicers for dynamic filtering.
- Presenting business data through visual storytelling.

## 👨‍💻 Author

**Mrinal Dutta**

Aspiring Data Analyst | Power BI | SQL | Python | Advanced Excel

---

⭐ If you find this project useful, feel free to star this repository!
