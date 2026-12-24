# 📊 Power BI Learning Lab

A structured collection of hands-on exercises, DAX formulas, Power Query transformations, and UI experiments as I build my Power BI skills.

---

## 🎯 Learning Roadmap

- [x] **Power Query (ETL):** Connecting data, handling nulls, unpivoting columns, and appending tables
- [ ] **Data Modeling:** Building Star Schemas, managing 1-to-many relationships, and creating Date tables
- [ ] **DAX Fundamentals:** Implicit vs. explicit measures, `CALCULATE`, `FILTER`, and `DIVIDE`
- [ ] **Time Intelligence:** `TOTALYTD`, `SAMEPERIODLASTYEAR`, and rolling averages
- [ ] **Report Design:** KPI cards, dropdown slicers, custom themes, and drill-through pages

---

## 📂 Repository Guide

| Folder | Focus Area | Key Concepts Practiced |
| :--- | :--- | :--- |
| `01-power-query` | Data Preparation | Data types, conditional columns, merge/append queries |
| `02-data-modeling` | Architecture | Fact vs. Dimension tables, active/inactive relationships |
| `03-dax-formulas` | Calculations | Row vs. filter context, safe division, time intelligence |
| `04-visuals-and-ui` | Visualization | Visual hierarchy, card padding, conditional formatting |

---

## 📝 Useful DAX & M Snippets

*(Add your favorite formulas here as you learn them)*

```dax
// Safe Profit Margin %
Profit Margin % = DIVIDE([Total Profit], [Net Sales], 0)
```

---

## 🛠️ Tools Used
* **Power BI Desktop** (Saved as `.pbip` for version control)
* **Git & GitHub** for tracking daily progress
