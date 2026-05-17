# Final-Project

# 📊 Final Project – Sales & Customer Intelligence Dashboard

A complete **Power BI Business Intelligence Project** focused on analyzing **Sales, Returns, Customer Behavior, and Regional Performance** across the last three years.

This project demonstrates:

- ⭐ Data Modeling using Star Schema
- 📐 Advanced DAX Calculations
- 📅 Time Intelligence Analysis
- 📊 Interactive Dashboard Design
- 📱 Mobile Optimization
- 🔐 Row-Level Security (RLS)

---

# 🚀 Project Objectives

- Build a robust data model with Star Schema
- Create advanced DAX measures and KPIs
- Apply Time Intelligence functions
- Design an interactive multi-page dashboard
- Implement filtering, drillthrough, and navigation
- Optimize report for mobile devices
- Simulate Row-Level Security for regional managers

---

# 🗂 Dataset Tables

| Table Name | Description |
|---|---|
| Date_Dim | Date and calendar details |
| Customer_Dim | Customer information |
| Product_Dim | Product details |
| Sales_Fact | Sales transaction records |
| Returns_Fact | Returned product records |
| Region_Dim | Regional information |

---

# ⭐ Data Modeling

Implemented a clean **Star Schema** model.

## Relationships

- Sales_Fact ↔ Customer_Dim
- Sales_Fact ↔ Product_Dim
- Sales_Fact ↔ Date_Dim
- Sales_Fact ↔ Region_Dim
- Returns_Fact ↔ Sales_Fact

---

# 📐 DAX Measures & Calculated Columns

## Measures Created

### Total Sales

```DAX
Total Sales = SUM(Sales_Fact[TotalAmount])
```

### Total Profit

```DAX
Total Profit = SUM(Sales_Fact[Profit])
```

### Average Sales

```DAX
Average Sales = AVERAGE(Sales_Fact[TotalAmount])
```

### Total Orders

```DAX
Total Orders = COUNTX(Sales_Fact,Sales_Fact[SaleID])
```

### Unique Customers

```DAX
Unique Customers = DISTINCTCOUNT(Sales_Fact[CustomerID])
```

---

# 🧠 DAX Functions Used

Implemented:

- CALCULATE()
- FILTER()
- ALL()
- SUMX()
- COUNTX()
- AVERAGEX()
- SWITCH()
- RELATED()
- IF()
- DISTINCTCOUNT()
- CONCATENATE()
- YEAR()
- MONTH()
- EOMONTH()

---

# 🧾 Calculated Columns

## Profit Classification

```DAX
Profit Category = SWITCH(TRUE(),Sales_Fact[Profit]<100,"Low",Sales_Fact[Profit]<300,"Medium","High")
```

## Customer Full Name

```DAX
Customer Full Name = Customer_Dim[FirstName] & " " & Customer_Dim[LastName]
```

## Year-Month Format

```DAX
Year Month = FORMAT(Date_Dim[Date],"YYYY-MM")
```

---

# 📅 Time Intelligence

Implemented:

- Year-over-Year (YOY)
- Month-over-Month (MOM)
- Year-to-Date (YTD)
- Running Totals
- Forecasting & Trend Analysis

## Time Intelligence Functions

```DAX
TOTALYTD()
```

```DAX
SAMEPERIODLASTYEAR()
```

```DAX
DATESINPERIOD()
```

```DAX
DATESBETWEEN()
```

---

# 📊 Dashboard Pages

## 1️⃣ Main Dashboard

Includes:

- KPI Cards
- Sales Trends
- Regional Performance
- Product Analysis
- Matrix Summary

---

## 2️⃣ Sales Detail Page

Includes:

- Monthly Sales Trends
- Category Performance
- Forecast Analysis
- Regional Comparisons

---

## 3️⃣ Customer Detail Page

Includes:

- Customer Segmentation
- Top Customers
- Profitability Analysis
- Return Behavior

---

## 4️⃣ Drillthrough Page

Detailed customer and product level analysis using drillthrough functionality.

---

# 📈 Dashboard Visuals Used

- KPI Cards
- Line Charts
- Clustered Bar Charts
- Clustered Column Charts
- Donut Charts
- Matrix Visuals
- Slicers

---

# 🎯 Advanced Features

## ✔ Trend Lines & Forecasts

Implemented forecasting and trend analysis for sales patterns.

---

## ✔ Top N Analysis

Created:

- Top N Products by Sales
- Top N Customers by Profit

---

## ✔ Conditional Formatting

Applied:

- Data Bars
- Icons
- Dynamic Background Colors

---

# 🔎 Filtering & Interaction

Added slicers for:

- Product
- Customer Segment
- Region
- Date

Implemented:

- Drill Up/Down
- Drillthrough Pages
- Numeric Range Parameters

---

# 🧭 Navigation & UX

Implemented:

- Custom Navigation Buttons
- Bookmarks
- Collapsible Slicer Panel
- Interactive Tooltips
- Advanced Matrix Formatting

---

# 📱 Mobile Layout

Dashboard optimized for mobile devices with:

- Responsive KPI Layout
- Compact Visual Placement
- Mobile-friendly Navigation

---

# 🔐 Security (RLS)

Implemented Row-Level Security for regional managers.

## Example Role

```DAX
[RegionName] = "East"
```

---

# 🛠 Tools & Technologies

- Power BI
- Power Query
- DAX
- Excel
- Data Modeling
- Business Intelligence

---

# 📂 Project Structure

```text
📁 Sales-Customer-Intelligence-Dashboard
 ┣ 📄 README.md
 ┣ 📄 Final_Project.pbix
 ┣ 📁 Dataset
 ┃ ┣ 📄 Date_Dim.xlsx
 ┃ ┣ 📄 Customer_Dim.xlsx
 ┃ ┣ 📄 Product_Dim.xlsx
 ┃ ┣ 📄 Sales_Fact.xlsx
 ┃ ┣ 📄 Returns_Fact.xlsx
 ┃ ┗ 📄 Region_Dim.xlsx
```

---

# 📸 Dashboard Preview

(Add dashboard screenshots here)

---

# 📌 Key Learnings

- Star Schema Data Modeling
- Advanced DAX Calculations
- Time Intelligence Functions
- Interactive Dashboard Design
- Power BI UX Optimization
- Forecasting & KPI Analysis
- Row-Level Security Implementation

---

# 👨‍💻 Author

**Anupam Mohan**

Power BI Developer | Data Analyst | Dashboard Designer

---

# ⭐ Support

If you found this project helpful, give this repository a ⭐ on GitHub.
