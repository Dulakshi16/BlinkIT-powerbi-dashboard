# 📊 BlinkIT Grocery Sales Analysis — Power BI Dashboard

An end-to-end interactive Power BI dashboard analyzing sales performance, customer satisfaction, and outlet distribution for BlinkIT — Sri Lanka's last-minute grocery delivery app.


## 📌 Project Overview

This project presents a comprehensive Power BI dashboard built on 8,500+ grocery transaction records. The dashboard enables data-driven decision-making by surfacing sales trends, outlet performance, product category breakdowns, and customer ratings through an interactive, filter-driven interface.



## 🎯 Business Questions Answered

- Which outlet type and location tier drives the most revenue?
- What product categories sell the most units?
- How does fat content preference vary across outlet tiers?
- How has outlet establishment and sales grown over the years?
- How do outlet size, type, and location compare on key KPIs?


## 📈 Key KPIs

 Metric                  Value 
 Total Sales            $1.20M 
 Average Sales per Item   $141 
 Average Customer Rating   3.9 
 Total Items Analyzed    8,523 

---

## 🗂️ Dataset

| Field | Description |
|-------|-------------|
| Item Fat Content | Fat category of the product (Low Fat / Regular) |
| Item Identifier | Unique product ID |
| Item Type | Product category (16 categories) |
| Outlet Establishment Year | Year the outlet was opened |
| Outlet Identifier | Unique outlet ID |
| Outlet Location Type | City tier (Tier 1 / 2 / 3) |
| Outlet Size | Store size (Small / Medium / High) |
| Outlet Type | Store format (Grocery Store / Supermarket Type 1–3) |
| Item Visibility | % shelf visibility of the item |
| Item Weight | Weight of the item in kg |
| Sales | Sales revenue generated |
| Rating | Customer satisfaction rating |


## 🧹 Data Cleaning (Power Query)

- Standardized `Item Fat Content` column — resolved 5 inconsistent labels (`Low Fat`, `low fat`, `LF`, `Regular`, `reg`) into 2 clean categories
- Verified and handled 1,463 missing values in `Item Weight`
- Trimmed whitespace and corrected text casing across categorical fields

---

## 📊 Visualizations Built

| Visual | Insight |
|--------|---------|
| KPI Cards (4) | Total Sales, Avg Sales, Avg Rating, No. of Items |
| Line Chart | Sales trend by Outlet Establishment Year |
| Donut Chart | Sales split by Fat Content |
| Stacked Bar Chart | Fat Content sales by Outlet Location Tier |
| Horizontal Bar Chart | Item count by Product Category |
| Donut Chart | Sales by Outlet Size |
| Bar Chart | Sales by Outlet Location Tier |
| Matrix Table | Outlet Type comparison — Sales, Items, Avg Sales, Rating, Visibility |
| Dynamic Buttons | Toggle KPI metric across all visuals (Total Sales / Avg Sales / No. of Items / Avg Rating) |
| Slicers (3) | Filter by Outlet Location Type, Outlet Size, Item Type |

---

## 🔢 DAX Measures

```dax
Total Sales = SUM('BlinkIT Grocery Data'[Sales])

Avg Sales = AVERAGE('BlinkIT Grocery Data'[Sales])

No of Items = COUNTROWS('BlinkIT Grocery Data')

Avg Rating = AVERAGE('BlinkIT Grocery Data'[Rating])
```

---

## 💡 Key Insights

- **Tier 3 locations** generate the highest revenue at **$472K**, outperforming Tier 1 and Tier 2
- **Supermarket Type1** accounts for the majority of total sales at **$787.5K (65%)**
- **Fruits & Vegetables** and **Snack Foods** are the top-selling categories by item count
- **Medium-sized outlets** drive the highest sales volume at **$507.9K**
- **Grocery Stores** have the highest item visibility (0.10) despite lower total sales
- Sales peaked at outlets established in **2018 ($205K)**, indicating a significant growth phase

---

## 🛠️ Tools & Technologies

- Power BI Desktop — Dashboard design and publishing
- Power Query — Data transformation and cleaning
- DAX — Calculated measures and KPIs
- Microsoft Excel— Source data format (.xlsx)

## 👤 Author

Madhusanki K.D.P.
Second year Data Science Student
dulakshiprobodha@gmail.com

## 📁 Repository Contents


📦 blinkit-powerbi-dashboard
 ┣ 📊 BlinkIT_Grocery_Data.xlsx       # Raw dataset
 ┣ 📄 BlinkIT_Dashboard.pbix          # Power BI project file
 ┣ 🖼️ dashboard_screenshot.png        # Dashboard preview image
 ┗ 📖 README.md                       # Project documentation
