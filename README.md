# Fruit Sales Data Analysis Dashboard

## 📊 Project Overview

This project presents an interactive Power BI dashboard designed to analyze fruit sales performance across stores, customers, and product categories. Built using a star schema model, the dashboard allows users to explore sales from multiple perspectives with dynamic visuals and intuitive navigation.

## 🎯 Key Features

Star Schema Design: Central Sales Fact Table linked to dimension tables — Product, Brand, Category, Customer, and Store.

Dynamic Bookmarks: Switch instantly between Total Sales and Average Sales views.

YTD & Running Sales Tracking: Analyze sales trends over time with smooth cumulative comparisons.

Customer Insights: Understand buying behavior through Average Sales per Customer.

Top 5 Stores Visualization: Identify the best-performing outlets by revenue contribution.

Clean Layout & Theming: Lavender-inspired design with organized KPI cards and smooth transitions for professional presentation.

## 📈 KPIs Displayed

Total Sales

Average Sales per Customer

YTD Sales

Previous Year Sales

Unique Customers

Sales Growth Trend

![Sales Analysis](https://i.ibb.co/k2dNWCRH/Fruits-Sale-Data-analysis-page-0003.jpg)

## 📁 Data Model

![Data Model](https://i.ibb.co/Q7yMCSy7/Datamodel.png)
Fact Table:
Sales – contains transaction details such as date, amount, product, customer, and store.

Dimension Tables:

Dim_Product – product and category information

Dim_Brand – brand hierarchy

Dim_Customer – customer demographics

Dim_Store – store and location details

This star schema structure ensures high performance and easy filtering across all metrics.

## 📊 Visuals Included

KPI Summary Cards (Sales, Average, Growth)

Total & Running YTD Sales by Date

Average Sales by Customer

Top 5 Stores by Sales

Year-Month Trend Chart for Total Sales

## ⚙️ Tools & Technologies

Power BI Desktop – Dashboard creation and data modeling

DAX – Used for calculated measures like YTD, Average Sales, and Running Total

Excel / CSV – Source data files

Power Query – For data transformation and cleaning

## 🚀 Insights

Bookmarks enhance the storytelling experience by letting users toggle between different perspectives of the same data.

The YTD visuals and top-store comparison give a quick overview of performance trends and business strengths.

The model supports scalability for additional product lines or regions.

