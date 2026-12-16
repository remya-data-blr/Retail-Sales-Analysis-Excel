# Retail Sales Analysis | 1 Lakh Transactions

## 📊 Project Overview
Analyzed 1,00,000 retail transactions (2023-2024) using Excel, Power Query, and Pivot Tables to find sales trends, top categories, and payment preferences.

## 🛠️ Tools Used
- Microsoft Excel
- Power Query (ETL)
- Pivot Tables & Pivot Charts
- Interactive Dashboard

## 🧹 Data Cleaning (Power Query)
- Fixed mixed Date formats using Change Type > Using Locale (English US)
- Split DateTime into Date & Time columns
- Rounded Total Amount to 0 decimals
- Trim + Clean on Category & Payment Method
- Removed Duplicates & Errors
- Added Gross Sales, Discount Amount, Year & Month columns

## 📈 Dashboard
- Bar Chart: Revenue by Category
- Line Chart: Monthly Revenue Trend
- Donut Chart: Revenue by Payment Method
- Combo Chart: Sales Performance by Category (Revenue + Quantity Sold)
- KPI Cards: Total Revenue, Total Sales, Total Discount, Average Order Value, Top Category, Top Month, Top Payment Method

## 💡 Key Insights
- **Total Revenue:** ₹2.48 Cr | **Total Orders:** 1,00,000 | **Avg Order Value:** ₹248
- **Top Category:** Books - ₹62.5 Lakh (25.2%)
- **Top Payment Method:** Paypal - ₹62.19 Lakh (25.1%)
- **Best Month:** May 2023 - ₹18.44 Lakh
- **2023 vs 2024:** 2023 - ₹1.67 Cr | 2024 - ₹80.88 Lakh
- All 4 Categories (Books, Clothing, Electronics, Home Decor) contribute equally ~25% each
- All 4 Payment Methods (Cash, Credit Card, Debit Card, Paypal) contribute equally ~25% each
- Revenue jumped in May 2023 to ~18L/month, stable till Apr 2024, then dropped to ~4L/month in May 2024 - needs investigation

## 📁 Files
- `Sample cleaned data.xlsx` - Cleaned data + 4 Pivots + Dashboard
- `Retail_Transaction_Dataset.csv` - Raw dataset
- `Dashboard Screenshot.png` - Dashboard preview
