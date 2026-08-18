# Eurostat-Monthly-Expense-Calculator-
Power BI dashboard comparing student cost of living across 17 EU cities using Numbeo &amp; Eurostat data — benchmarks part-time income against real rent, grocery, and living expenses to flag which cities are actually affordable.
# 🇪🇺 Eurostat Monthly Expense Calculator

A Power BI dashboard that estimates and compares the true monthly cost of living for students across major European cities, combining Numbeo and Eurostat data to answer one question: **can a student actually afford to live here on a part-time income?**

## 📌 Overview

This dashboard consolidates cost-of-living data across **7 countries and 17 cities** to benchmark part-time income against real living expenses — rent, groceries, transport, and other recurring costs. Each city is flagged as **affordable** or **borderline**, giving a quick, data-backed answer for students planning where to study or relocate.

**Live snapshot:** Lille is the cheapest student city (€661/month) vs. Amsterdam as the most expensive (€2,027/month).

## ✨ Key Features

- **KPI summary cards** — total affordable vs. borderline cities, countries/cities considered, cheapest and most expensive city, refreshed with a live "date updated" stamp
- **Part-Time Income vs. Living Cost Gap** — dual bar chart per city with dynamic data labels calling out exact shortfall/surplus (e.g. "-883 shortfall", "+342 affordable")
- **Rent vs. Total Budget** — combo chart (clustered columns + line) comparing rent in-center vs. outside-center against a Rent Premium % trend line
- **Grocery Breakdown matrix** — expandable/collapsible category hierarchy (Utilities, Food & Dining, Groceries, Transport, Domestic Beer) with per-country columns and conditional formatting highlights
- **Average Other Expense donut chart** — country-level breakdown of miscellaneous costs
- **Country slicer** — filters every visual on the page simultaneously
- **Dark/Light theme toggle** for presentation flexibility
- **Drill-through, export, and filter controls** on core visuals for deeper exploration

## 🛠️ Tech Stack

- **Power BI Desktop** — data modeling, DAX measures, report design
- **Power Query** — data cleaning and transformation
- **DAX** — calculated shortfall/surplus measures, conditional formatting logic, dynamic labels
- **Data Sources:** [Numbeo](https://www.numbeo.com/) (cost of living, rent) and [Eurostat](https://ec.europa.eu/eurostat) (income/price benchmarks)

## 📊 Data Model

The report is built around a fact table of city-level expense line items (rent, groceries, utilities, transport, etc.) joined to dimension tables for city, country, and expense category, with a calculated **Part-Time Income** benchmark used to derive the affordability gap per city.

## 🚀 How to Use

1. Clone/download this repo
2. Open `Eurostat_Monthly_Expense_Calculator.pbix` in Power BI Desktop
3. Use the **Country** slicer (top right) to filter to a specific market, or leave on "All" for the full EU comparison
4. Toggle **Dark/Light** mode based on your presentation context

## 📈 Key Insight

Across the cities considered, most part-time student incomes fall short of total living costs — only a handful of cities (including Lille) offer a genuine affordability surplus, underscoring the gap between typical part-time earnings and real cost of living for students in Western/Northern Europe.

## 🔗 Connect

Built as part of an ongoing series of cost-of-living and labor market dashboards. Feedback and forks welcome.

---
*Data as of the date shown on the dashboard (24-05-2026). Numbeo figures are crowd-sourced and Eurostat figures reflect the latest published release at time of build — treat as directional estimates rather than official statistics.*
