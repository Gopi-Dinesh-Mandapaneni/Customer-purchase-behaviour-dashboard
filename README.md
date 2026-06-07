# Customer Purchase Behavior - Power BI Dashboard

## What is this project about?

This is a Power BI report that looks at how customers are buying things. The main goal is to understand customer purchase patterns, how much revenue is coming in, and who the customers actually are. It helps answer basic business questions like — which product categories are selling the most? which age groups spend more? how many customers are subscribed?

The report was built using Power BI Desktop (version 2025.11) and the data comes from a table called `coustomer_purchase_behavior customer`.

---

## What's inside the report?

The report has one main page (Page 1) with several visuals. Here's a quick breakdown of what each one shows:

**KPI Cards (top section)**
These are the summary numbers at a glance:
- Total number of customers
- Average purchase amount
- Average review rating
- Total purchase amount (sum)

**Charts**
- **Revenue by Category** — a column chart showing how much money each product category is bringing in
- **Sales by Category** — similar to the above but shows number of sales instead of revenue
- **Revenue by Age Group** — a bar chart breaking down revenue across different age groups
- **Sales by Age Group** — same thing but for number of sales

**Pie Chart**
- **Percentage of Subscription Status** — shows what portion of customers are subscribed vs not

**Filters / Slicers**
Users can filter the whole report using these:
- Subscription Status
- Gender
- Age Group
- Shipping Type

---

## Data fields used

The dataset has fields like:
- `customer_id`
- `purchase_amount`
- `review_rating`
- `category`
- `age_group`
- `gender`
- `subscription_status`
- `shipping_type`

---

## How to open this file

1. Make sure you have **Power BI Desktop** installed (free download from Microsoft)
2. Open Power BI Desktop
3. Go to **File > Open** and select the `customer_purchase_behavior.pbix` file
4. The report should load with all the visuals

> Note: The data is embedded inside the file so you don't need any separate database connection to view it.

---

## How to use the dashboard

- Use the slicers on the right side to filter by gender, age group, subscription status, or shipping type
- The charts will update automatically when you apply filters
- Hover over bars or pie slices to see exact numbers

---

## File info

| Item | Detail |
|------|--------|
| File name | customer_purchase_behavior.pbix |
| File size | ~108 KB |
| Created with | Power BI Desktop 2025.11 |
| Data source | Embedded (no external connection needed) |
| Number of pages | 1 |

---

## Notes

- All visuals are on a single page, so everything is visible at once without navigating between tabs
