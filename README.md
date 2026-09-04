# Supply Chain Delivery & Profitability Analysis

## Project Overview

This project analyzes supply chain order data to understand delivery performance, sales, profitability and customer and product trends.

The analysis focuses on identifying delivery delays, evaluating shipping modes, comparing markets and customer segments, and understanding how delivery performance is related to profitability.

The project uses Python for data cleaning and analysis and Tableau for interactive dashboard development. The goal is to turn the raw supply chain data into useful business insights and recommendations.

---

## Dataset Summary

The dataset contains order-level supply chain data with information about customers, products, orders, sales, profit, shipping, delivery status, markets, and customer segments.

### Dataset Size

- Initial dataset: 180,519 rows and 53 columns
- Final analysis dataset: 172,765 rows and 34 columns

### Key Features

Some of the important fields used in the analysis include:

- Order Date
- Order Status
- Delivery Status
- Shipping Mode
- Days for Shipping (Real)
- Days for Shipment (Scheduled)
- Sales
- Order Profit Per Order
- Customer Segment
- Market
- Category Name

---

## Data Cleaning

The following steps were performed to prepare the dataset for analysis:

### Data Loading
Loaded the supply chain dataset into Python using Pandas.

### Initial Exploration
Reviewed the dataset structure, dimensions, columns, data types, and basic statistical information.

### Missing Data Handling
Identified missing values and removed columns that were fully missing, redundant, or contained no useful variation for the analysis.

### Duplicate Check
Checked the dataset for duplicate records and ensured the data was suitable for further analysis.

### Removing Cancelled Orders and Shipments
Cancelled orders and cancelled shipments were removed because they were not relevant to the delivery performance analysis.

### Data Type Correction
Corrected the data types of relevant columns, including converting order dates into datetime format for time-based analysis.

---

## Feature Engineering

New features were created to support delivery and time-based analysis.

### Shipping Delay

Shipping delay was calculated as:

Shipping Delay = Actual Shipping Days - Scheduled Shipping Days

### Is Delayed

A binary feature was created to identify whether an order was delayed.

- `True` → Order was delayed
- `False` → Order was delivered on time

### Order Date Features

Additional time-based features were created:

- Order Year
- Order Month
- Order Month Name

These features were used for analyzing sales and delivery trends over time.

---

## Exploratory Data Analysis

The dataset was explored across several business areas.

### KPI Analysis

Key performance indicators were analyzed, including:

- Total Orders
- Total Sales
- Total Profit
- Late Deliveries
- Late Delivery Rate
- Average Shipping Delay

### Delivery Analysis

Analyzed delivery status to understand the overall distribution of late deliveries, advance shipments, and on-time shipments.

### Shipping Mode Analysis

Compared shipping modes based on:

- Delivery delay rate
- Number of delayed deliveries
- Sales
- Profit
- Profit margin

### Geographic Analysis

Analyzed supply chain performance across different markets using:

- Orders by Market
- Sales by Market
- Profit by Market
- Average Order Value by Market

### Product Analysis

Analyzed product categories using:

- Sales
- Profit
- Profit Margin
- Order Volume

### Customer Analysis

Compared customer segments based on:

- Sales
- Profit
- Order Volume

### Sales & Time Analysis

Analyzed sales and order trends over time using:

- Sales by Year
- Sales by Month
- Orders by Month

### Profitability Analysis

Evaluated profitability through:

- Profit Outcome
- Profit by Year
- Loss Impact

### Delivery × Profitability Analysis

Examined the relationship between delivery performance and profitability using:

- Profit by Delivery
- Profit by Delivery Status
- Profit Margin by Shipping Mode
- Delay Rate by Shipping Mode

---

## Key Analysis & Insights

The analysis was used to answer important business questions related to supply chain performance, including:

- Which market performs strongest overall based on sales and profitability?
- Which markets experience higher delivery delays?
- How do shipping modes compare in terms of delays and profitability?
- Which customer segments experience higher delays and how does their profitability compare?
- Which product categories have higher delivery delays?
- When do delivery delays occur most frequently?
- Do periods with higher delivery delays also show lower profitability?
- Which shipping modes contribute the most delayed deliveries?

The analysis revealed that delivery delays are a significant issue across the supply chain, with some shipping modes and markets showing considerably higher delay rates than others.

---

## Tableau Dashboards

Two interactive Tableau dashboards were created to present the analysis visually.

### Dashboard 1 — Supply Chain Overview

The first dashboard provides an overall view of:

- Total Orders
- Total Sales
- Total Profit
- Late Deliveries
- Late Delivery Rate
- Average Shipping Delay
- Delivery Status Distribution
- Profit Margin by Shipping Mode
- Sales & Profit by Market

  ![Dashboard](https://github.com/itsdiksha20/Supply-Chain-Delivery-Profitability-Analysis/blob/main/Dashboard%201.png)

### Dashboard 2 — Delivery & Delay Analysis

The second dashboard focuses on delivery performance and includes:

- Delay Rate by Shipping Mode
- Delayed Deliveries by Shipping Mode
- Top 10 Categories by Delayed Deliveries
- Market, Shipping Mode, and Customer Segment filters

---

## Tools & Technologies

- **Python**
- **Pandas**
- **Jupyter Notebook**
- **Tableau**
- **GitHub**

---


## Business Recommendations

### **1. Improve Delivery Performance**

The overall late delivery rate is high so delivery operations should be reviewed to identify the main causes of delays. Improving scheduling, shipment planning, and coordination with logistics partners can help reduce late deliveries.

### **2. Review First Class and Second Class Shipping**

First Class has a **100% delay rate**, while Second Class has a delay rate of **79.83%**. These shipping modes should be investigated to understand whether scheduling, capacity, or operational issues are contributing to their poor delivery performance.

### **3. Monitor High-Delay Markets**

**Europe has the highest market-level delay rate at 57.69%.** Since Europe also contributes the highest total sales and profit, maintaining reliable delivery performance in this market should be a priority.

### **4. Reduce Loss-Making Orders**

The analysis identified **33,784 loss-making records**, with a total loss impact of approximately **₹3.88M**. The business should investigate the products, markets, shipping methods, or order characteristics associated with these losses and take steps to improve margins.

### **5. Monitor High-Delay Product Categories**

Categories with unusually high delay rates, such as **Golf Bags & Carts, Lacrosse, and Pet Supplies**, should be monitored more closely. Delivery performance should be considered alongside sales and profitability when deciding which categories require operational attention.

---

## Project Outcome

This project demonstrates an end-to-end data analytics workflow, from raw data cleaning and feature engineering to exploratory analysis, business insights, dashboard development, and recommendations.

The project highlights how data can be used to identify supply chain inefficiencies and support better operational and business decisions.
