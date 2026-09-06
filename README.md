# 📦 Logistics and Revenue Operations Dashboard

An advanced, data-driven Excel dashboard designed to track, monitor, and analyze end-to-end logistics performance, shipping metrics, and revenue profitability across multiple regions and product categories.

---

## 🚀 Project Overview
This project provides a centralized command center for operations and finance teams. Built entirely within Microsoft Excel, it processes 300+ shipment transactions, evaluating financial health, delivery efficiency, regional target attainment, and employee performance.

---

## ✨ Key Features & Functionality

* **Executive KPI Summary Cards:** Instant visibility into core metrics including Total Revenue (Shipping Fees), Total Shipments, Net Profit, and Average Delivery Days against established monthly targets.
* **Regional Performance Tracking:** Evaluates regional revenue generation, shipment volume, and operational costs across North, South, East, and West zones.
* **Product Category Analysis:** Breaks down net profitability and shipping dynamics across sectors like Healthcare, E-commerce, Retail, Industrial Goods, Food, and Pharmaceuticals.
* **Delivery & Operational Efficiency:** Monitors delivery turnaround times (identifying on-time vs. delayed shipments) and calculates handling costs, tax rates, and discounts.
* **Employee & Customer Segmentation:** Tracks logistics management performance by staff and analyzes shipping volume across top corporate clients (e.g., Apollo Hospitals, Reliance Retail, Tata Steel, Flipkart).

---

## 📊 Dashboard Structure & Data Architecture

The workbook is structured into interconnected relational tables and analytical sheets:
1. **Dashboard:** The visual command center featuring high-level KPIs and executive charts.
2. **Shipments:** Transactional master table capturing 300+ records (Shipping IDs, dates, distances in KM, weight in KG, shipping fees, costs, net profit, and payment/delivery status).
3. **Customers:** Master directory of corporate clients, industry verticals, cities, and operating regions.
4. **Employees:** Staff directory outlining logistics managers, operations analysts, and regional assignments.
5. **Categories & Targets:** Lookup tables defining product categories, tax rates, handling costs, and regional revenue/shipment targets.
6. **Pivot / Calculation Sheets (`calc_sheet`):** Aggregated data models powering dynamic summaries.

---

## 🛠️ Tools & Technologies Used
* **Microsoft Excel:** Advanced Formulas & Functions, Data Validation, Conditional Formatting, Pivot Tables, and Interactive Charts.
* **Data Modeling:** Relational data structuring connecting customers, employees, shipments, and targets.
