# 📊 Power BI MCP Modeling Using Claude

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Claude%20AI-MCP-blueviolet?style=for-the-badge" />
  <img src="https://img.shields.io/badge/DAX-Advanced-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Dashboards-6-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Schema-Star%20Model-green?style=for-the-badge" />
</p>

> An end-to-end **AI-assisted Power BI Business Intelligence solution** — integrating Claude AI via the Power BI Modeling MCP Server to design a Star Schema data model, build advanced DAX measures, and deliver 6 interactive executive dashboards covering Sales, Products, Customers, Stores, and KPIs.

---

## 🚀 Project Overview

This project demonstrates how **modern BI development combines traditional data modeling with AI tooling** to accelerate the analytics workflow. Using **Claude AI + Power BI Modeling MCP Server**, complex DAX measures were generated through natural language, while the data model, dashboard design, and business logic were crafted manually for full control and accuracy.

The result is a complete **Business Analytics Dashboard Suite** — ready for real executive and operational use.

---

## 🤖 AI Integration — Claude + Power BI MCP Server

This project uses **Claude AI** connected via the **Power BI Modeling MCP Server** to supercharge the BI development workflow.

| What Claude MCP Did | Benefit |
|---|---|
| Natural language interaction with the Power BI semantic model | No need to manually write every DAX expression from scratch |
| AI-generated complex DAX measures | Faster and more accurate formula building |
| Organized and structured measure tables | Cleaner, maintainable report architecture |
| Rapid iteration on KPI logic | Reduced development time significantly |

> The data modeling, dashboard design, visual layout, and analytical structure were all built and validated manually — Claude MCP accelerated the workflow, not replaced it.

---

## 🏗️ Data Model — Star Schema

The project uses a **Star Schema** for high-performance aggregations and scalable analytics.

```
                        ┌─────────────────┐
                        │   fact_sales    │  ← Central Fact Table
                        └────────┬────────┘
            ┌───────────┬────────┼────────┬───────────┐
            ▼           ▼        ▼        ▼           ▼
     dim_customers  dim_products dim_date dim_stores  dim_sales_reps
```

### Dimension Tables

| Table | Description |
|---|---|
| `dim_customers` | Customer profiles, segments, and demographics |
| `dim_products` | Product categories, names, and pricing |
| `dim_date` | Date intelligence — year, month, quarter, week |
| `dim_stores` | Store details, regions, and branch info |
| `dim_sales_reps` | Sales representative profiles and regions |

### Fact Table

| Table | Description |
|---|---|
| `fact_sales` | Transaction-level sales data — revenue, quantity, profit |

---

## 📐 Dashboards — 6 Interactive Views

### 1️⃣ Sales Analysis Dashboard
Analyze revenue trends, profit margins, and overall sales performance over time with time intelligence filters.

### 2️⃣ Product Analysis Dashboard
Evaluate product categories, quantities sold, top-performing SKUs, and product-level profitability.

### 3️⃣ Customer Analysis Dashboard
Understand customer behavior, segmentation, revenue contribution, and retention patterns.

### 4️⃣ Sales Executive Dashboard
Track performance of individual sales representatives, regional contributions, and target vs. actuals.

### 5️⃣ Store Performance Dashboard
Monitor store-level performance, branch comparisons, and regional distribution of sales.

### 6️⃣ KPI Analysis Dashboard
A consolidated executive view of all critical business KPIs in a single command-center layout.

---

## 📈 Key DAX Metrics Implemented

| Metric | Category |
|---|---|
| Total Revenue | Sales |
| Total Sales | Sales |
| Total Profit | Profitability |
| Profit Margin % | Profitability |
| Average Order Value | Sales |
| Revenue per Customer | Customer |
| Profit per Store | Store |
| Revenue per Product | Product |
| Transactions per Sales Rep | Executive |
| Customer Segmentation Insights | Customer |
| Product Category Performance | Product |

> All metrics were built as reusable **DAX measures** in structured measure tables for clean, maintainable report architecture.

---

## 🎨 Dashboard Features

- ✅ Interactive filters and slicers across all 6 dashboards
- ✅ Time intelligence — YTD, MTD, MoM, YoY comparisons
- ✅ Multi-level drill-through analysis
- ✅ KPI cards with conditional formatting
- ✅ Region, product, and customer segmentation views
- ✅ Executive-level summary and operational-level detail views
- ✅ Cross-filtering and dynamic visuals

---

## 🗂️ Project Files

| File | Description |
|---|---|
| `dim_customers.csv` | Customer dimension dataset |
| `dim_products.csv` | Product dimension dataset |
| `dim_date.csv` | Date dimension dataset |
| `dim_stores.csv` | Store dimension dataset |
| `dim_sales_reps.csv` | Sales rep dimension dataset |
| `Sales_Report_MCP_Modeling.pdf` | Full project report with dashboard insights |
| `README.md` | Project documentation |

---

## 🛠️ Tools & Technologies

<p align="left">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/DAX-Data%20Analysis%20Expressions-orange?style=flat" />
  <img src="https://img.shields.io/badge/Star%20Schema-Data%20Modeling-green?style=flat" />
  <img src="https://img.shields.io/badge/Claude%20AI-MCP%20Integration-blueviolet?style=flat" />
  <img src="https://img.shields.io/badge/Power%20BI%20MCP%20Server-AI%20Assisted-blue?style=flat" />
  <img src="https://img.shields.io/badge/CSV-Data%20Sources-lightgrey?style=flat" />
</p>

---

## 💡 Key Learnings

- How to design a **production-grade Star Schema** for scalable Power BI analytics
- Building **advanced DAX measures** for time intelligence, segmentation, and KPI tracking
- Integrating **Claude AI via MCP** into a real BI development workflow for faster iteration
- Structuring a multi-dashboard BI suite for both **executive and operational audiences**
- How AI-assisted development can **accelerate BI delivery** without compromising quality

---

## 👤 Author

**Hari Ganesh S A**
- GitHub: [@HariGanesh2003](https://github.com/HariGanesh2003)

---

<p align="center">
  <i>Built with Power BI + Claude AI MCP — where Business Intelligence meets Artificial Intelligence ⚡</i>
</p>
