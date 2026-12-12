# Retail Sales Analysis | 1 Lakh Transactions

## 📊 Project Overview
Analyzed 1,00,000 retail transactions (2023-2024) using Excel, Power Query, and Pivot Tables to find sales trends, top categories, and payment preferences.

## 🛠️ Tools Used
- Excel
- Power Query (ETL)
- Pivot Tables & Pivot Charts
- Dashboard

## 🧹 Data Cleaning (Power Query)
- Fixed mixed Date formats using Change Type > Using Locale (English US)
- Split DateTime into Date & Time columns
- Rounded Total Amount to 0 decimals
- Trim + Clean on Category & Payment Method
- Removed Duplicates & Errors
- Added Year & Month columns

## 📈 Dashboard
- Bar Chart: Revenue by Category
- Line Chart: Monthly Revenue Trend
- Pie Chart: Revenue by Payment Method

## 💡 Key Insights
- **Total Revenue:** ₹2.48 Cr | **Total Orders:** 1,00,000
- All 4 Categories (Books, Clothing, Electronics, Home Decor) contribute equally ~25% each
- All 4 Payment Methods (Cash, Credit Card, Debit Card, Paypal) contribute equally ~25% each
- Revenue jumped in May 2023 to ~18L/month, stable till Apr 2024, then dropped to ~4L/month in May 2024 - needs investigation

## 📁 Files
- `Retail_Sales_Dashboard.xlsx` - Cleaned data + 3 Pivots + Dashboard
