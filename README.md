# Retail Revenue Leakage & Recovery Dashboard

An interactive Power BI dashboard that identifies hidden revenue leakage in retail sales — from discount overrides and stockouts — and simulates recovery potential through a live What-If parameter.

![Dashboard Preview](dashboard.png)

## 🔍 Problem
Surface-level sales reporting often hides where a business is actually losing money. This dashboard goes beyond "what sold" to answer "where are we bleeding revenue, and what happens if we fix it?"

## 🛠️ What I Built
- **Star-schema data model** — fact table (Sales) + dimension tables (Date, Region/Category discount thresholds, Stockout log)
- **Custom DAX measures** — Discount Leakage, Stockout Loss, Total Leakage %, Recovery Potential, and more
- **Interactive What-If Parameter** — simulate the impact of capping discount policy and fixing stockouts, with Recovery Potential updating live
- **Custom dark-themed UI** — designed from scratch for clarity and a decision-oriented narrative

## 📊 Key Insight
Leakage runs at roughly 15% of gross revenue, spread fairly evenly across regions. Fixing discount overrides and top stockout SKUs recovers an estimated ₹128K this quarter.

## 🧰 Tools Used
Power BI Desktop · Power Query (M) · DAX · Excel

## 📁 Files
- `Retail_Revenue_Leakage.pbix` — full Power BI file
- `dashboard.png` — preview image

## 📌 Note
Base sales data sourced from the public Superstore dataset. The leakage framework, discount-threshold and stockout-log tables, and recovery model are original analysis built on top of it.
