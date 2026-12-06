# 🇺🇿 Uzbekistan Trade Analytics Dashboard — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-Analytics-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Data%20Analysis-0078D4?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge)
![Custom Visuals](https://img.shields.io/badge/Custom-Visuals-0D9488?style=for-the-badge)

## 📌 Project Overview

The **Uzbekistan Trade Analytics Dashboard** is an interactive business intelligence solution developed using Microsoft Power BI to provide comprehensive insights into Uzbekistan's foreign trade performance.

The dashboard transforms trade data into meaningful analytical insights, enabling users to monitor export and import activities, evaluate international trading partners, analyze product categories, and explore regional trade performance through interactive visualizations.

The project combines data modeling, advanced DAX calculations, custom visuals, geographical analysis, and a modern dark-themed interface to support data-driven decision-making.

---

## 🎯 Project Objectives

- Monitor Uzbekistan's foreign trade performance.
- Analyze export and import trends over time.
- Evaluate trade turnover and trade balance.
- Identify leading international trading partners.
- Analyze product-level trade performance.
- Compare trade activities across administrative regions.
- Identify growth opportunities and trade imbalances.
- Present complex trade data through intuitive, interactive visualizations.

---

## 📊 Dashboard Preview

The dashboard consists of four interconnected analytical pages.

### 01 — Trade Overview

Provides a comprehensive overview of Uzbekistan's foreign trade performance and key economic indicators.

**Key features:**

- Total export and import values
- Total trade turnover
- Trade balance analysis
- Year-over-year performance comparison
- Monthly trade dynamics
- Export and import distribution
- Dynamic KPI cards

![Trade Overview Dashboard](assets/overview.jpg)

---

### 02 — Countries Analysis

Analyzes Uzbekistan's international trading relationships and identifies its most significant trading partners.

**Key features:**

- Leading international trading partners
- Country-level export and import analysis
- Trade turnover rankings
- Trade balance by country
- Trading partner concentration
- Detailed country-level performance analysis

![Countries Analysis Dashboard](assets/countries.jpg)

---

### 03 — Products Analysis

Provides detailed insights into traded products and their contribution to Uzbekistan's foreign trade.

**Key features:**

- Total traded products
- Exported and imported product counts
- Leading export and import products
- Export composition by product
- Custom export-import comparison visual
- Year-over-year product growth matrix
- Conditional formatting and growth indicators

![Products Analysis Dashboard](assets/products.jpg)

---

### 04 — Regions Analysis

Explores geographical trade distribution across Uzbekistan's 14 administrative regions through a dedicated custom map visualization.

**Key features:**

- Interactive Uzbekistan regional map
- Active trading regions
- Leading regions by trade turnover
- Top exporting regions
- Dynamic regional trade rankings
- Regional export and import dynamics
- Regional trade balance analysis
- Metric-based geographical visualization

![Regions Analysis Dashboard](assets/regions.jpg)

---

## 🗺️ Custom Uzbekistan Map

One of the main features of this project is a dedicated custom map visualization designed specifically for Uzbekistan.

The map enables geographical analysis across 12 regions, the Republic of Karakalpakstan, and Tashkent City.

Users can explore regional trade performance using four dynamically selectable metrics:

| Metric | Description |
|---|---|
| Export | Total regional export value |
| Import | Total regional import value |
| Turnover | Combined export and import value |
| Balance | Difference between exports and imports |

The custom map integrates regional trade measures, dynamic coloring, and interactive filtering within a unified analytical interface.

---

## 📈 Key Performance Indicators

| KPI | Description |
|---|---|
| Total Export | Total value of exported goods and services |
| Total Import | Total value of imported goods and services |
| Trade Turnover | Combined export and import value |
| Trade Balance | Difference between exports and imports |
| YoY Growth | Percentage change compared with the previous year |
| Trading Partners | Number of active international trading partners |
| Traded Products | Number of active traded product categories |
| Exported Products | Number of exported product categories |
| Imported Products | Number of imported product categories |
| Active Regions | Number of regions with recorded trade activity |

---

## 🛠️ Technical Stack

| Technology | Purpose |
|---|---|
| Microsoft Power BI Desktop | Dashboard development and visualization |
| DAX | Advanced calculations and analytical measures |
| Power Query | Data transformation and preparation |
| Data Modeling | Fact and dimension table architecture |
| HTML & CSS | Custom analytical visualizations |
| SVG | Geographical map visualization |
| Custom Visuals | Enhanced analytical and interactive features |
| GitHub | Version control and project documentation |

---

## 🗃️ Data Model

The project uses a fact-and-dimension data modeling approach to support efficient filtering, calculations, and analytical consistency.

### Fact Tables

- `fact_national_trade` — National-level trade statistics.
- `fact_country_trade` — International trading partner statistics.
- `fact_product_trade` — Product-level trade statistics.
- `fact_region_trade` — Regional trade statistics.

### Dimension Tables

- `DIM_DATE` — Centralized date dimension for time intelligence.
- `DIM_Metric` — Dynamic trade metric selection.

The data model supports year, quarter, month, and regional filtering, along with period-based calculations and dynamic visual interactions.

---

## 🧮 DAX Measures

The dashboard incorporates DAX calculations for trade performance analysis, time intelligence, dynamic rankings, and conditional formatting.

**Trade Turnover**

```dax
Region Turnover =
[Region Export] + [Region Import]
```

**Trade Balance**

```dax
Region Balance =
[Region Export] - [Region Import]
```

**Year-over-Year Growth**

```dax
Product Turnover YoY =
VAR PreviousValue = [Product Turnover PY]
VAR CurrentValue = [Product Turnover]
RETURN
    IF(
        PreviousValue > 0,
        DIVIDE(
            CurrentValue - PreviousValue,
            PreviousValue
        )
    )
```

**Dynamic Metric Selection**

```dax
Map Value =
SWITCH(
    [Selected Metric],
    "Export", [Region Export Bn],
    "Import", [Region Import Bn],
    "Turnover", [Region Turnover Bn],
    "Balance", [Region Balance Bn],
    [Region Turnover Bn]
)
```

---

## ⚡ Interactive Features

- Dynamic KPI calculations
- Interactive page navigation
- Year, quarter, and month filtering
- Country and region-level analysis
- Dynamic metric selection
- Top N rankings
- Year-over-year comparisons
- Conditional formatting
- Interactive tooltips
- Custom HTML and SVG visualizations
- Filter-responsive analytical charts

---

## 🎨 Dashboard Design

The dashboard features a modern dark-themed interface designed to ensure visual consistency, readability, and an intuitive analytical experience.

**Design specifications:**

- Canvas resolution: 1980 × 1080 px
- Consistent four-page navigation
- Responsive analytical components
- Custom KPI cards
- Rounded visual containers
- Dynamic color indicators
- Animated custom visualizations
- Uzbekistan-inspired visual identity

### Color Palette

| Element | Color |
|---|---|
| Main Background | `#080F20` |
| Visual Background | `#131F35` |
| Export / Positive Performance | `#2DD4BF` |
| Import | `#60A5FA` |
| Trade Turnover | `#38BDF8` |
| Negative Performance | `#FB7185` |
| Primary Text | `#F8FAFC` |
| Secondary Text | `#94A3B8` |
| Accent Color | `#FBBF24` |

---

## 📂 Repository Structure

```text
Uzbekistan-Trade-Analytics/
│
├── assets/
│   ├── overview.jpg
│   ├── countries.jpg
│   ├── products.jpg
│   └── regions.jpg
│
└── README.md
```

---

## 💡 Business Value

This dashboard demonstrates how business intelligence technologies can transform complex international trade data into actionable insights.

It supports:

- Economic performance monitoring
- International market analysis
- Export development strategies
- Import dependency assessment
- Regional economic comparisons
- Product portfolio analysis
- Data-driven strategic planning

The project highlights the practical application of data analytics and visualization in foreign trade and economic intelligence.

---

## 👨‍💻 Author

**Doniyor Roziqulov**

Data Analyst | Power BI Developer

Passionate about data analytics, business intelligence, interactive dashboards, and transforming complex datasets into meaningful business insights.

[![GitHub](https://img.shields.io/badge/GitHub-Doniyor--Roziqulov-181717?style=for-the-badge&logo=github)](https://github.com/Doniyor-Roziqulov)

---

## ⭐ Support

If you find this project useful or interesting, consider giving the repository a star.

**Built with Power BI, DAX, and a passion for data-driven insights.**

power-bi data-analytics data-analysis business-intelligence dax power-query uzbekistan trade-analytics foreign-trade data-visualization interactive-dashboard custom-visuals economic-analysis data-modeling dashboard-design
