# Customer Shopping Behavior Analysis

**What customer purchases reveal about revenue, discounts, subscriptions and loyalty, and what the business should do next.**

An end-to-end analytics project: Python for cleaning and feature engineering, PostgreSQL for business analysis, and Power BI for an interactive dashboard.

![Power BI Dashboard](images/dashboard.png)

---

## Business Problem

A retail company noticed that buying patterns were changing across demographics, product categories and sales channels. Management could not tell which levers (discounts, reviews, seasons, subscriptions, shipping) were actually driving purchases and repeat buying.

**Key question:**
> How can the company use its shopping data to spot trends, improve customer engagement, and sharpen its marketing and product strategy?

I broke this into six business questions:

| # | Business question | What was analysed |
|---|---|---|
| 1 | Who drives revenue? | Revenue by gender and age group |
| 2 | What sells? | Revenue by category and top products in each category |
| 3 | Are discounts helping or hurting? | High-value discount users and discount-heavy products |
| 4 | Is the subscription program working? | Spend and revenue of subscribers vs non-subscribers, plus repeat-buyer conversion |
| 5 | How loyal is the customer base? | New, Returning and Loyal segments |
| 6 | Do ratings and shipping matter? | Top-rated products and average spend by shipping type |

---

## Dataset

- **Rows:** 3,900 purchases
- **Columns:** 18
- **Customer demographics:** Age, Gender, Location, Subscription Status
- **Purchase details:** Item Purchased, Category, Purchase Amount, Season, Size, Color
- **Shopping behavior:** Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases, Review Rating, Shipping Type
- **Missing data:** 37 values in Review Rating

---

## Tech Stack

| Stage | Tool |
|---|---|
| Data cleaning and feature engineering | Python (pandas) |
| Data storage and business queries | PostgreSQL |
| Dashboard | Power BI |

---

## Workflow

### 1. Data Preparation (Python)
- Loaded the dataset with pandas and explored it with `df.info()` and `df.describe()`
- Filled the 37 missing review ratings with the **median rating of each product category**
- Renamed columns to snake_case
- Engineered new features: `age_group` (binned ages) and `purchase_frequency_days`
- Found that `discount_applied` and `promo_code_used` held the same information, so dropped `promo_code_used`
- Loaded the cleaned DataFrame into PostgreSQL

### 2. Business Analysis (PostgreSQL)
I wrote 10 queries to answer the business questions:
1. Revenue by gender
2. Customers who used a discount and still spent above the average
3. Top 5 products by average rating
4. Average purchase amount: Standard vs Express shipping
5. Subscribers vs non-subscribers: customers, average spend, total revenue
6. Top 5 products by share of discounted purchases
7. Customer segmentation into New, Returning and Loyal
8. Top 3 products per category
9. Subscription status of repeat buyers (more than 5 purchases)
10. Revenue by age group

### 3. Dashboard (Power BI)
An interactive dashboard with:
- KPI cards: number of customers, average review rating, average purchase amount
- Subscription split, revenue and orders by category, revenue and customers by age group
- Filters for subscription status, gender, category and shipping type

---

## Key Findings

| Area | Finding | What it means |
|---|---|---|
| Revenue | Men generate **$157.9K (68%)** of the $233K total. Female customers generate $75.2K | Female shoppers are the biggest untapped growth pool |
| Age | Age groups are nearly equal, from $55.8K (Senior) to $62.1K (Young Adult) | Age does not need special targeting |
| Categories | Clothing ($104K) and Accessories ($74K) make up about **76%** of revenue | These two categories should anchor campaigns and inventory |
| Discounts | **839** customers used a discount and still spent above the $59.76 average | Discounts can attract high-value buyers when targeted |
| Discount dependence | Hat (50%), Sneakers (49.7%), Coat (49.1%), Sweater (48.2%) and Pants (47.4%) are bought at a discount about half the time | Customers are learning to wait for a deal, which hurts margins |
| Subscription | Subscribers spend **$59.49** per order vs **$59.87** for non-subscribers. Only 27% of customers subscribe | The subscription gives no spending lift |
| Repeat buyers | **2,518** customers with more than 5 purchases are not subscribed (72% of repeat buyers) | These are the easiest customers to convert |
| Loyalty | Loyal 3,116 (80%), Returning 701 (18%), New 83 (**2%**) | Retention is strong, but very few new customers are coming in |
| Ratings | Top-rated products (Gloves 3.86, Sandals 3.84, Boots 3.82) are barely above the 3.75 average | No product truly stands out with customers |
| Shipping | Express orders average **$60.48** vs $58.46 for Standard | Express users are a slightly higher-value segment |

---

## Recommendations

1. **Redesign the subscription:** add perks that raise spend, and target the 2,518 frequent buyers who have not subscribed.
2. **Build loyalty tiers:** reward repeat purchases so the 701 Returning customers move into the Loyal segment.
3. **Tighten discount policy:** aim offers at high-value customers and cap discounts on heavily discounted items like Hat, Sneakers and Coat.
4. **Invest in acquisition:** only 2% of customers are new, so fund referral and first-order offers.
5. **Lead with proven products:** feature best sellers and top-rated items in campaigns.
6. **Target marketing:** grow female shoppers and upsell Express shipping users as a premium segment.

---

## Repository Structure

```
customer-shopping-behavior-analysis/
├── data/
│   └── customer_shopping_behavior.csv
├── notebooks/
│   └── data_cleaning_and_eda.ipynb
├── sql/
│   └── business_queries.sql
├── dashboard/
│   └── customer_behavior_dashboard.pbix
├── reports/
│   ├── Customer_Shopping_Behavior_Analysis.pdf
│   └── Customer_Shopping_Behavior_Analysis.pptx
├── images/
│   └── dashboard.png
└── README.md
```

---

## How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/shouryapd2002/customer-shopping-behavior-analysis.git
   cd customer-shopping-behavior-analysis
   ```
2. **Install Python dependencies**
   ```bash
   pip install pandas sqlalchemy psycopg2-binary jupyter
   ```
3. **Set up PostgreSQL:** create a database and update the connection details in the notebook.
4. **Run the notebook** in `notebooks/` to clean the data and load it into PostgreSQL.
5. **Run the queries** in `sql/business_queries.sql`.
6. **Open the dashboard** in `dashboard/` with Power BI Desktop.

---

## Next Steps

- A/B test new subscription perks and track how many repeat buyers convert
- Track the share of discounted sales for each product every month in the dashboard
- Add margin and acquisition-channel data to measure profit, not just revenue

---

## Author

**Shourya Prasad**, Data Analyst
[LinkedIn](https://www.linkedin.com/in/shourya-prasad-b0288b22b) · [GitHub](https://github.com/shouryapd2002)
