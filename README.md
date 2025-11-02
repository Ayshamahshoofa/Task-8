# Task-8
## 📊 Superstore Sales Dashboard — Power BI

### 🎯 Objective

Build a simple interactive dashboard to analyze sales by **Month**, **Region**, and **Category**.

---

### 🧠 Tools Used

| Tool     | Purpose            |
| -------- | ------------------ |
| Power BI | Dashboard creation |
| CSV File | Sales dataset      |

---

### ⚙️ Steps Performed

1. Imported CSV into Power BI
2. Converted Order Date to **Date** format
3. Created Month-Year column:

```DAX
MonthYear = FORMAT([Order Date], "MMM yyyy")
```

4. Built visuals:

   * Line Chart — Sales by Month-Year
   * Bar Chart — Sales by Region
   * Donut Chart — Sales by Category
5. Added Region Slicer

---

### 📈 Dashboard Features

* Monthly Sales Trend
* Regional Sales Performance
* Category-wise Sales Distribution
* Interactive Filtering

---

### ✅ Key Insights

* The **West region** had the highest sales
* **Technology** category generated maximum revenue
* Sales **increased in Q3 months** (Jul–Sep)
* **Furniture** category had lower sales compared to others

---

### 📂 Repository Files

```
📁 Task8_SalesDashboard
|-- dashboard.pbix
|-- Sample-Superstore.csv
|-- dashboard.png
|-- README.md
```

---

### 🚀 Outcome

A clean, interactive dashboard for understanding sales trends and business performance.

---

