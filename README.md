# Retail Sales Analysis: Sales, Brand and Customer Behaviour Dashboard

A two-page Tableau dashboard built on SQL-aggregated retail data from five countries. It shows where sales come from, which brands and categories drive them, and how customers pay and ship.

![Sales page](images/sales_page.png)
![Customers and brands page](images/customers_brands_page.png)

## Business Problem

A retail manager needs answers to three questions:

1. Where do sales come from: which countries, categories, products, and months?
2. Which brands do customers prefer, and can the brand ratings be trusted?
3. Do payment and shipping habits differ enough by country, income, or age to justify targeted promotions or logistics changes?

## Dataset

[Retail analysis dataset](https://www.kaggle.com/datasets/sahilprajapati143/retail-analysis-large-dataset) (Kaggle). Retail transactions across five countries (USA, UK, Germany, Australia, Canada), with customer age, gender, and income, product brand and category, payment method, shipping type, and outlet data. The raw table totals $412.57M in sales over 12 months (March to February).

## Tools Used

- **SQL:** aggregation, data-quality checks, and validation queries
- **Tableau:** dashboard design, calculated fields, and dynamic text

## Data Preparation

The raw `retail_sales_data` table was aggregated with SQL into nine analysis tables, one per view:

- Sales by country
- Sales by month
- Sales by category and product type (units and sales)
- Brand preference by age and gender
- Brand performance (ratings)
- Payment method by country
- Payment method by income
- Payment method by age
- Shipping preference by location

**Validation performed before building any chart:**

- The raw total (`SUM(total_amount)`) is $412,565,648. The category table reconciles to it within rounding.
- Rows with a missing country (271) or missing date (273) were identified and quantified.
- Monthly row counts for September to December (about 18,000 to 19,000 each) confirmed those months are complete.
- Whirlpool's blank female count was traced to the source data: no female purchases are recorded for that brand.

See `/sql` for the full scripts.

## Dashboard

**Page 1: Sales.** KPI cards (sales, units sold, average brand rating, sales per outlet), sales over time, sales by country, top 10 products, sales by category, and a takeaways panel whose text is calculated in Tableau, so it updates with the data.

**Page 2: Customers and brands.** Brand preference by gender, brand volume against rating, payment method by country and by income, shipping method by country, and average shopper age by category and by payment method.

**Design decisions:**

- One purple palette, with the darkest shade marking the highest value.
- Bars start at zero. Non-zero axes are used only for dot plots with labelled values.
- Direct labels instead of legends wherever the space allows.
- Rankings and shares are calculated in Tableau, not typed in.

## Key Findings

**1. The USA generates almost a third of sales, 2.1x as much as Canada.**
- USA $129.7M (31.5%), UK $86.7M, Germany $72.1M, Australia $62.0M, Canada $61.7M.
- *So what:* market-level investment and promotions should weigh towards the USA. Australia and Canada are nearly identical and the smallest.

**2. Electronics and Grocery lead category sales, but Grocery's position rests on one product.**
- Electronics $97.5M, Grocery $91.2M, then Clothing, Books, and Home Decor at $74.4M to $74.9M.
- Water is the top product overall at $33.5M. Without it, Grocery would be about $57.7M, the smallest category.
- Revenue per unit is about $255 in every category, so category rankings follow unit volume.
- *So what:* protect Water's supply and pricing, since Grocery's ranking depends on it.

**3. Sales peak in April and January, with no holiday lift in November and December.**
- April is the high at $56.6M, January is about $50M, and February is the low at $25M. September to December stay flat at about $25M, with complete data in each month.
- *So what:* plan stock and staffing around the first-half spikes. With one year of data, seasonality cannot be separated from growth, so multi-year data is needed before forecasting.

**4. Brand ratings are almost uniform, and the highest-rated brands are among the least bought.**
- 14 of 18 brands sit at about 3.1 out of 5. BlueStar (4.4), Mitsubishi (3.9), and Whirepool (3.5) are based on only 12K, 36K and 40K units. Pepsi, the most popular brand, sells about 162K units and rates 3.3.
- *So what:* do not shift marketing or inventory spend on ratings alone. Collect more reviews for the low-volume brands first.

**5. Customers look alike: payment and shipping preferences differ by only a few points.**
- About 61% of units come from men in nearly every brand (for example about 60K male and 38K female). The exception is Whirlpool, with no female purchases recorded.
- Credit card is the most-used payment method in every country (28% to 32%). Credit-card share is 31% for low-income customers and 29% for high-income customers, and PayPal is 19% against 21%. PayPal users are the youngest (average age 33.6, against 36.8 for credit-card users).
- Shipping preference is Standard 31%, Same Day 35%, and Express 34%, within about one point in every country.
- *So what:* segment-specific payment or shipping offers would have little leverage. Offering all options is enough, and effort is better spent on brand and market levers (findings 1 and 2).

## Data Quality & Limitations

- **Missing values:** 271 rows have no country, and 273 have no date (about 0.1% of sales). They are excluded from the country and monthly views, which therefore total about $412.2M against $412.57M in the raw table.
- **One year of data:** trends and seasonality cannot be confirmed.
- **Near-uniform distributions:** many breakdowns are almost even, and revenue per unit is the same in every category. This pattern is typical of generated data, so treat the findings as illustrative of the method.
- **Ratings:** the 3.25 average rating is a simple average across brands. The median brand sits at 3.1 because three low-volume brands pull the average up.
- **Whirepool:** counted as zero female purchases, as no female rows exist.

## How This Was Built

This was my first Tableau project. I wrote the SQL myself to build my fundamentals, then rebuilt the dashboards with AI-assisted design feedback. Every figure was checked against queries on the raw database: totals, row counts, null counts, and reconciliations.

## Repository Structure

```
retail-sales-analysis/
├── sql/          aggregation and validation queries
├── data/         exported analysis tables (CSV)
├── images/       dashboard screenshots
├── tableau/      workbook (.twbx)
└── README.md
```
