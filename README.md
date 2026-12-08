# Ecommerce-Analytics-Portfolio
This project presents an end-to-end e-commerce performance analysis using the [Brazilian E-Commerce Public Dataset by Olist]([url](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)). By examining over 100,000 orders placed between 2016 and 2018, this analysis evaluates sales trends, order fulfillment efficiency, and customer satisfaction. The primary goal is to uncover operational bottlenecks, particularly around shipping delays, and measure how logistics performance directly impacts customer review scores.

## Business questions
1. How is the overall sales performance?
2. Which months generate the highest revenue?
3. What percentage of orders are delivered late?
4. Does delivery delay affect customer satisfaction?
5. Which product categories receive the lowest reviews?
6. Which sellers have the worst delivery performance?
7. Which regions experience the most delivery issues?
8. What business improvements should management prioritize?

## About Dataset
The data used in this analysis is sourced from the[ Brazilian E-Commerce Public Dataset by Olist on Kaggle]([url](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)). Provided by Olist, the largest department store in Brazilian marketplaces, the dataset comprises approximately 100k anonymized orders from 2016 to 2018.

Key Features:
- Order & Logistics: Order timestamps, fulfillment status, freight costs, and delivery performance.
- Financials: Product prices, payment types, and installment details.
- Customers & Sellers: Geolocation data (Brazilian zip codes mapped to latitude/longitude coordinates) and merchant details.
- Products & Reviews: Product dimensions, categories, and post-purchase customer satisfaction scores and comments.

## Key Performance Indicators (KPIs)
To evaluate overall business health and operational efficiency, the analysis tracks the following core metrics across three dimensions:
1. Sales & Revenue Performance
   - Total Orders: Measures overall transaction volume and platform demand.
   - Total Revenue: Tracks gross merchandise value generated across completed orders.
   - Average Order Value (AOV): Evaluates the average monetary spend per transaction.
2. Logistics & Fulfillment Efficiency
   - On-Time Delivery Rate: Measures the percentage of orders delivered on or before the estimated delivery date.
   - Late Delivery Rate: Tracks the proportion of orders experiencing shipping delays to identify fulfillment bottlenecks.
   - Average Delivery Time: Measures the average end-to-end duration (in days) from order purchase to customer delivery.
3. Customer Satisfaction
   - Average Review Score: Evaluates overall post-purchase customer sentiment on a 1-to-5 scale.
   - Low Review Rate: Measures the proportion of negative reviews (1–2 stars) to pinpoint drivers of customer dissatisfaction.
