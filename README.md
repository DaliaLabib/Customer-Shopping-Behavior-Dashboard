🛍️ Customer Shopping Behavior Dashboard

An interactive Power BI dashboard that analyzes customer shopping behavior across 3,900 transactions, helping a retail business understand who buys, what they buy, and how much they spend.

<img width="1204" height="667" alt="image" src="https://github.com/user-attachments/assets/392a55d9-1100-4d3c-bdf9-ffe849eebd56" />


Dashboard Preview

📌 Table of Contents

Project Overview

Business Questions

Dataset

Dashboard Features

Key Insights

Recommendations

Tools & Skills

How to Use

Repository Structure

Author

🎯 Project Overview

Retail teams often have transaction data but no quick way to see what drives revenue. This project turns a raw customer shopping dataset into a single-page, filterable dashboard that answers common questions around customer segments, product categories, and purchasing patterns.

Objective: Provide a clear view of customer demographics, category performance, and subscription behavior to support marketing and merchandising decisions.

❓ Business Questions
How many customers do we have, and what is the average purchase value and review rating?

Which product categories generate the most revenue and the most purchases?

Which age groups contribute the most revenue, and which are the largest customer segments?

What share of customers are subscribed, and do subscribers behave differently?

Do gender and shipping type affect spending?

📂 Dataset

File: customer_shopping_behavior.csv

Size: 3,900 rows × 18 columns

Grain: One row per customer purchase

Column	Description

Customer ID	Unique customer identifier

Age, Gender	Customer demographics

Item Purchased, Category	Product bought and its category (Clothing, Accessories, Footwear, Outerwear)

Purchase Amount (USD)	Value of the purchase

Location	US state of the customer

Size, Color, Season	Product attributes and season of purchase

Review Rating	Customer rating (1–5)

Subscription Status	Whether the customer is subscribed (Yes/No)

Shipping Type	Shipping method used

Discount Applied, Promo Code Used	Promotion flags

Previous Purchases	Number of earlier purchases

Payment Method	Payment type used

Frequency of Purchases	How often the customer buys

Data quality note: Review Rating has 37 missing values (about 1%). These are excluded from the average rating calculation.

📊 Dashboard Features

KPI cards

Number of Customers: 3,900

Average Purchase Amount: $59.76

Average Review Rating: 3.75

Visuals

Donut chart: % of customers by subscription status

Column charts: purchase amount and number of purchases by category

Bar charts: revenue and number of customers by age group

Interactive slicers

Subscription Status

Gender

Category

Shipping Type

All visuals update together when a slicer is selected.

🔍 Key Insights
Clothing leads: it generates the most revenue (about $104.3K) and the most purchases (1,737), followed by Accessories (about $74.2K).

Outerwear is the smallest category: about $18.5K in revenue from 324 purchases.

Subscriptions are low: only 27% of customers (1,053) are subscribed, while 73% (2,847) are not.

Spending is similar across age groups: the 50–59 group has the highest revenue (about $50.2K) and the most customers (836), while under-20s are a very small segment (150 customers, about $9.1K).

Average order value is stable: it stays close to $60 across subscription status, gender, and shipping type, so growth is more likely to come from volume than from order size.

💡 Recommendations

Promote Accessories and Footwear alongside Clothing to grow cross-category sales.

Launch targeted subscription offers, since 73% of customers are not yet subscribed.

Run campaigns for the under-20 and 60+ segments to broaden the customer base.

Focus on purchase frequency and retention, since order value is consistent across segments.

🛠️ Tools & Skills
Power BI Desktop: data modeling, DAX measures, interactive visuals
Power Query: data cleaning and transformation (age grouping, null handling)
DAX: measures for customer count, average purchase amount, and average rating
Data storytelling: KPI cards, slicers, and a clear layout
