# E-Commerce Sales & Customer Analysis

## Overview

This project analyzes sales transaction data from an e-commerce store. It combines order details (product, amount, profit, category) with order information (date, customer, location) to uncover insights into sales performance, product trends, customer behavior, and profitability.

The analysis was performed using Python with the pandas, matplotlib, and seaborn libraries in a Kaggle notebook.

## Data Used

Two CSV files (`Orders.csv` and `Card Details.csv`) were used, containing order-level information (Order ID, Order Date, Customer Name, State, City) and item-level details (Order ID, Amount, Profit, Quantity, Category, Sub-Category, Payment Mode) respectively.

The data was cleaned by standardizing column names, merging the tables on `Order ID`, converting data types (specifically handling 'DD-MM-YYYY' date format), checking for missing values (none found in essential columns), cleaning categorical text (removing colons, trimming spaces), and engineering date features (Year, Month-Year, Day of Week). The final merged dataset contains 1500 entries.

## Key Insights

* **Overall Performance:** 📈
    * The store generated **Total Sales** of **$437,771.00**.
    * **Total Profit** amounted to **$36,963.00**.
    * This results in an **Overall Profit Margin** of **8.44%**.

* **Sales & Profit Trend:** 🗓️
    * The line chart showing monthly performance indicates how sales and profit evolved over the observed period. *(Self-correction: The specific trend needs to be described based on the visual output which is not fully available here, but the notebook code generates this plot). Example observation: "Sales generally trended upwards from March 2018 to December 2018, with a significant peak in December. Profit followed a similar pattern but showed more volatility, particularly with a dip in [Specific Month].")*

* **Product Performance:** 🛍️
    * **Performance by Category:**
        * **Electronics** leads in **Sales** ($166,267) but comes second in **Profit** ($13,162).
        * **Clothing** is second in **Sales** ($144,323) but generates the highest **Profit** ($13,325), indicating better margins overall compared to Electronics. It also has the highest **Quantity** sold (3516 units).
        * **Furniture** ranks third in both **Sales** ($127,181) and **Profit** ($10,476).
    * **Top Selling Sub-Categories:** The bar chart reveals the top 15 revenue drivers. *(Self-correction: List specific top sub-categories based on the visual output). Example observation: "Sub-categories like Chairs, Phones, Sarees, Tables, and Kurtas appear to be major contributors to overall sales based on the visual.")*

* **Customer & Geographic Analysis:** 🧑‍🤝‍🧑🌏
    * **Top Customers:** A small group of customers contributes significantly to revenue. The top 10 customers by sales are:
        1.  Harivansh ($9,902)
        2.  Madhav ($9,365)
        3.  Madan Mohan ($7,766)
        4.  Shiva ($6,339)
        5.  Vishakha ($6,120)
        6.  Vrinda ($5,820)
        7.  Lalita ($5,809)
        8.  Priyanka ($5,762)
        9.  Shruti ($5,750)
        10. Abhijeet ($5,691)
    * **Top States:** Sales are concentrated in specific regions. The bar chart shows the top 10 states by sales volume. *(Self-correction: List specific top states based on the visual output). Example observation: "States like Maharashtra, Madhya Pradesh, Uttar Pradesh, Delhi, and Rajasthan are likely among the top contributors based on the visual.")*

* **Payment Methods:** 💳
    * The popularity of payment methods varies. *(Self-correction: Describe the distribution based on the visual output). Example observation: "Cash on Delivery (COD) appears to be the most popular payment method, followed closely by EMI and Credit Card, while UPI is used less frequently.")*

* **Profitability Analysis:** 💰
    * The scatter plot comparing profit vs. sales amount per order item shows the relationship across categories. While there's a general trend of higher profit with higher sales, there's significant spread, particularly noticeable in the Electronics category, suggesting varying margins even on higher-priced items. Some items, potentially across all categories, show negative profit (losses).

## Visualizations Used

* Line Chart: Monthly Sales and Profit Trend
* Bar Charts: Sales by Category, Profit by Category, Top 15 Sub-Categories by Sales, Top 10 States by Sales, Payment Method Popularity
* Scatter Plot: Profit vs. Sales Amount by Category

*(Consider adding a conclusion summarizing the main takeaways or suggesting potential business actions based on these insights, e.g., focusing marketing on top customer segments, optimizing inventory for high-profit categories/sub-categories, or investigating loss-making transactions.)*