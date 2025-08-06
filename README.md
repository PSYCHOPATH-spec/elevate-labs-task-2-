# 📊 Superstore Sales Dashboard – Data Cleaning & Visualization

Hey there! 👋  
This project is built on the Superstore dataset and focuses on understanding business performance through data cleaning and a well-organized Power BI dashboard.

The goal was to explore sales, profit, product categories, and customer segments — all with simple, clear visuals and no DAX formulas used.

---

## 🧹 Task 1: Data Cleaning

Before building the dashboard, I cleaned the dataset to ensure it's consistent and ready for analysis.

### ✅ Key Cleaning Steps:
- 🔁 Removed duplicate records based on Order ID and Product Name
- ❌ Checked for and handled null values
- 🗂️ Renamed columns for better readability
- 📅 Converted Order Date and Ship Date to proper date formats
- 🧮 Created a `Month-Year` column for trend analysis
- 🧹 Removed unnecessary fields that weren’t useful for visualizations

---

## 📊 Task 2: Dashboard Creation (Power BI)

With the cleaned data, I built a clean and insightful Power BI dashboard that focuses on visual storytelling using simple visuals and filters.

### 🔍 Visuals Included:
- ✅ **KPI Cards**: Total Sales, Total Profit, Total Orders, Total Customers
- 📈 **Line Chart**: Monthly Sales Trend
- 📊 **Bar Charts**:
  - Profit by Region
  - Profit by Sub-Category
  - Top 10 Products by Profit
- 🥧 **Pie Chart**: Sales by Region
- 🧾 **Tables**:
  - Top 10 Customers by Sales
  - Segment-wise Sales

🎨 All visuals are interactive and respond to slicers for Region, Segment, and Date.

🧠 **Note**: No DAX measures or advanced visuals (Map, Gauge, Ribbon, etc.) were used in this version to keep it clean and beginner-friendly.

---

## 📦 Tools Used

- Power BI Desktop
- Power Query (for data shaping)
- Basic Visualizations (No DAX formulas used)

---

