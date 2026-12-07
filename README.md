# Amazon_Products_Sales_Analysis
Interactive Power BI dashboard analysing Amazon product sales from 2019–2022. Tracks YTD Sales, QTD Sales, Products Sold and Reviews, with monthly and weekly trends, category-wise heat map, and Top 5 products by sales and reviews. Built with Power BI, DAX and Power Query. Filter by product category and quarter. Ideal for sales insights.

## 📌 Project Overview
This project analyzes Amazon product sales data using **Power BI** for data modeling and visualization.
The source data is an Excel file (`Amazon_Combined_Data.xlsx`, ~89K records) loaded into Power BI, cleaned in Power Query, and modeled for analysis.
The dashboard gives a clear view of sales trends, product category performance, top-selling products, and customer review activity.

---

## 🧩 Problem Statement
Businesses collect large volumes of sales and review data but often lack a single analytical view to:

- Track revenue performance over time (YTD / QTD)
- Identify seasonal patterns and short-term sales fluctuations
- Compare product categories by their contribution to sales
- Find top-performing products by sales and by customer reviews

This project turns raw Excel data into interactive, decision-ready insights using Power BI.

---

## 🛠 Tools & Technologies Used
- **Microsoft Excel** – Raw data source
- **Power Query** – Data cleaning and transformation
- **Power BI Desktop** – Data modeling, DAX and dashboard development
- **DAX** – Measures for YTD/QTD sales, products sold, reviews and percentages

---

## 🔄 Data Flow
1. Raw sales data stored in Excel (`Amazon_Combined_Data.xlsx`)
2. Data imported into Power BI
3. Data cleaned and transformed in Power Query
4. Date table created and relationships built
5. DAX measures created for KPIs
6. Interactive dashboard built for insights

---

## 📂 Dataset Description
The dataset (`Amazon_Data` sheet, 89,082 rows) 


## 🔍 Key Analysis Performed
- YTD and QTD sales calculation
- Total products sold (YTD)
- Total customer reviews (YTD)
- Monthly and weekly sales trend analysis
- Category-wise sales and % contribution to YTD sales
- Ranking of top 5 products by sales and by reviews

---

## 📊 KPI Requirements
| KPI | Purpose |
|---|---|
| **YTD Sales** | Monitor overall revenue performance over time |
| **QTD Sales** | Track quarterly trends and fluctuations |
| **YTD Products Sold** | Understand product movement |
| **YTD Reviews** | Assess customer feedback and satisfaction |

---

## 📈 Power BI Dashboard Features
- **KPI cards:** YTD Sales, QTD Sales, YTD Products Sold, YTD Reviews
- **Sales by Month** – Line chart showing seasonality and growth
- **Sales by Week** – Column chart for short-term fluctuations
- **Sales by Product Category** – Heat map table with YTD Sales, QTD Sales and % YTD Sales
- **Top 5 Products by YTD Sales** – Bar chart
- **Top 5 Products by YTD Reviews** – Bar chart
- **Interactive slicers:** Product Category and Quarter
- Dark-themed, clean and professional dashboard UI

---

## 💡 Key Insights
- YTD sales reached **$2.18M**, with **$811.09K** in the latest quarter
- Sales rise sharply from **September onward**, peaking in Q4
- **Men Shoes** (~43%) and **Camera** (~23%) contribute the largest share of sales
- **SanDisk** products dominate the top 5 by reviews

---

## 📐 Sample DAX Measures
```DAX
Total Sales = SUMX('Amazon_Data', 'Amazon_Data'[Price(Dollar)])

YTD Sales =
TOTALYTD([Total Sales], 'Calendar'[Date])



## 🚀 How to Use
1. Clone or download this repository
2. Open the `.pbix` file in Power BI Desktop
3. Update the data source path to `Amazon_Combined_Data.xlsx` if needed
4. Click **Refresh** and use the slicers to explore

---

## 📁 Repository Structure

├── Amazon_Combined_Data.xlsx
├── Amazon_Sales_Dashboard.pbix
├── dashboard_screenshot.png
└── README.md


---

## 👤 Author
**Swarup Bhosale**
