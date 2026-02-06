# Power BI – Nordic Retail Dashboard

## Project Overview
This project is an interactive Power BI dashboard built as part of a Business Intelligence assignment.
The goal was to design a decision-ready report that supports both executive management and operational users.

The report follows the full BI workflow:
**Data preparation → Data modeling → DAX measures → Visualization & interactivity**

---

## Target Users
- **Executive Management** – high-level overview of sales performance, profitability, and trends.
- **Operations / Regional Managers** – detailed analysis of regions and stores to identify performance deviations.

---

## Key KPIs
- Total Sales  
- Sales YoY %  
- Profit  
- Gross Margin %  
- Quantity Sold  

All KPIs are implemented as DAX measures and support filtering by date, region, store, and product.

---

## Report Pages

### Executive Overview
- KPI overview for current year performance
- Year-over-year sales comparison
- Sales and profit trends over time
- Top-performing stores and product categories

![Executive Overview](images/executive_overview.png)

---

### Operations & Analysis
- Store and region performance analysis
- Top and bottom stores by profit
- Profit comparison across regions
- Interactive filtering for operational insights

![Operations & Analysis](images/operations_analysis.png)

---

## Data & Modeling
- Star schema with FactSales at the center
- Separate Date dimension used for time intelligence
- Product hierarchy denormalized in Power Query (Category & Subcategory)
- Cleaned and standardized data (types, null handling, text normalization)

---

## Tools & Skills
- Power BI Desktop
- Power Query (data cleaning & transformation)
- DAX (measures & time intelligence)
- Data modeling (star schema)
- Dashboard design & UX

---

## Notes
The PBIX file is not included due to size and compatibility.
This repository focuses on showcasing the analytical approach and dashboard design.
📄 [Download full report (PDF)](./Nordic_Retail_PowerBI_Report.pdf)


