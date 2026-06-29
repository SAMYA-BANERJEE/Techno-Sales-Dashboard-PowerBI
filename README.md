📊 Techno Sales Dashboard | Power BI

Project Overview:
This project presents an interactive Sales Dashboard built using Microsoft Power BI. The dashboard analyzes sales performance across multiple business dimensions including supervisors, brands, product categories, states, revenue, cost, and profit.

The dashboard enables users to filter data dynamically by supervisor while monitoring important business KPIs and sales trends.

Dashboard Preview:

<img width="1334" height="746" alt="Screenshot 2026-06-28 120446" src="https://github.com/user-attachments/assets/4d830a69-9ed7-4ddf-ae67-b085dcb451c4" />


Features:
Interactive Supervisor Image Slicer
Total Sales KPI
Total Cost KPI
Total Profit KPI
Total Quantity Sold
Transaction Count
Category-wise Quantity Sold
Brand-wise Sales Distribution
State-wise Sales Map
Dynamic Cross Filtering
Clean Modern UI Design

Dataset:
The dataset contains sales transaction records including:
Supervisor
Product
Brand
Category
State
Quantity
Sales
Cost
Profit
Customer Details

Power BI Skills Used:
Data Modeling
Relationships
Star Schema
DAX Measures
SUMX
CALCULATE
COUNTROWS
Interactive Slicers
Card Visuals
Pie Charts
Clustered Column Charts
Map Visual
Custom Dashboard Design

DAX Measures:
Example:
Total Sales =
SUM(Sales_Data[Total_Sales])

Total Cost =
SUM(Sales_Data[Total_Cost])

Total Profit =
SUMX(
Sales_Data,
Sales_Data[Total_Sales]-Sales_Data[Total_Cost]
)

Transactions =
COUNTROWS(Sales_Data)

Tools Used:
Microsoft Power BI Desktop
Power Query
DAX
Excel
Project Outcome

This dashboard helps businesses monitor:
Sales Performance
Profitability
Product Demand
Brand Performance
Geographic Sales Distribution
Supervisor-wise Performance

Skills Demonstrated:
✔ Data Cleaning
✔ Data Modeling
✔ DAX
✔ Dashboard Design
✔ Business Intelligence
✔ Data Visualization
