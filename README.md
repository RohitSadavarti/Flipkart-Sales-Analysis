# Flipkart Sales Analysis

## Project Overview
This project performs an Exploratory Data Analysis (EDA) on a sample dataset of Flipkart e-commerce products. The analysis aims to uncover insights regarding product pricing, discount trends, category distributions, brand presence, customer ratings, and temporal changes in the product catalog.

## Dataset Information
The dataset contains **20,000 product entries** with **15 columns**, encompassing various attributes of e-commerce listings:
* `uniq_id`, `pid`, `product_url`: Product identifiers and links.
* `crawl_timestamp`: The date and time the product data was crawled.
* `product_name`, `product_category_tree`, `brand`: Product descriptions and categorizations.
* `retail_price`, `discounted_price`: Pricing information.
* `image`, `description`, `product_specifications`: Media and detailed product text.
* `is_FK_Advantage_product`: Boolean indicator for Flipkart Advantage products.
* `product_rating`, `overall_rating`: Customer ratings.

## Technologies Used
* **Python**
* **Pandas** (Data manipulation and cleaning)
* **NumPy** (Numerical operations)
* **Matplotlib & Seaborn** (Data visualization)

## Data Cleaning & Preprocessing
To prepare the dataset for analysis, the following data cleaning steps were performed:
1. **Handling Missing Prices:** Missing values in `retail_price` and `discounted_price` were imputed using their respective column means.
2. **Datetime Conversion:** The `crawl_timestamp` column was converted to standard datetime objects (UTC).
3. **Rating Standardization:** Replaced string placeholders like 'No rating available' with standard numerical nulls and then filled missing ratings with the column means.
4. **Categorical Imputation:** Handled remaining missing values in text/categorical columns (`brand`, `image`, `description`, `product_specifications`) by filling them with 'Unknown Brand' or 'Not available'.

## Exploratory Data Analysis (EDA)
The analysis explores several key aspects of the Flipkart data:

### 1. Price and Discount Distribution
* Visualized the frequency distribution of retail and discounted prices.
* Created a derived metric, `discount_percentage`, to analyze how heavily products are typically discounted across the platform.

### 2. Category Insights
* Extracted the root main categories from the `product_category_tree`.
* Identified the Top 10 product categories by volume (e.g., Clothing, Jewellery, Footwear, Mobiles & Accessories).
* Compared average retail and discounted prices across these top categories.

### 3. Brand Analysis
* Identified the Top 10 brands by product count (e.g., Allure Auto, Regular, Voylla, Slim, Karatcraft).
* Analyzed the pricing strategies of these top brands by comparing their average retail and discounted prices.

### 4. Rating Analysis
* Plotted the distributions of `product_rating` and `overall_rating`.
* Investigated the relationship between product ratings and average pricing to see if higher-rated products command higher prices.

### 5. Flipkart Advantage Product Analysis
* Evaluated the proportion of products flagged as `is_FK_Advantage_product`.
* Compared the average pricing of Flipkart Advantage products versus standard products.

### 6. Temporal Analysis
* Extracted the month from `crawl_timestamp` to observe trends over time.
* Visualized the total number of products crawled per month and tracked how average prices fluctuated between late 2015 and mid-2016.
README.md
Displaying README.md.
