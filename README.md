# medical-shop-sales-dashboard
An insights layer dashboard built in Google Sheets analyzing 30 days of pharmacy sales data (1,484 rows, ₹9.76L revenue).
# Medical Shop Sales Dashboard (Google Sheets)

## 📌 Project Overview
This project serves as a custom "insights layer" built on top of a standard pharmacy transaction log. Instead of looking at raw rows of invoices, this dashboard translates 30 days of operational data into clear, actionable business decisions for medical shop owners.

* **Dataset Size:** 1,484 rows | 579 unique invoices
* **Total Tracked Revenue:** ₹9,76,143
* **Tools Used:** Google Sheets, Pivot Tables, `QUERY` function, Data Visualization

---

## 📊 Key Business Insights Discovered
* **Payment Optimization:** Analyzed the split between Cash and UPI/Digital payments to help the store optimize cash drawer management and predict daily bank deposit needs.
* **Inventory Focus:** Identified the **Top 10 Medicines** driving the highest total revenue volume using the `SUMIF`/`QUERY` functionality, allowing the owner to prevent stockouts on high-demand products.
* **Category Performance:** Segmented sales by manufacturer and medical category to highlight which product lines are anchor brands for the store.

---

## 🛠️ Features & Formulas Used
* **Dynamic Top 10 List:** Built using `QUERY` and `SUMIF` to automatically isolate top products.
* **Interactive Visuals:** Clean, executive-ready pie charts for payment modes and horizontal bar charts for quick product comparisons.
* **Data Formatting:** Organized using standardized Indian Rupee (INR) currency formatting and distinct visual hierarchies.

---

## 🔗 Live Project Link
You can view the interactive dashboard and raw dataset structure here:
👉 https://docs.google.com/spreadsheets/d/1xSG5MIDcZ2LPGXBHBInISZd_ftcaNO7n5l0ENUlPOco/edit?usp=sharing

