# Swiggy Food Delivery Data Analysis

**Student:** Anusrita Das **|** **Organisation:** Sapphire IQ **|** **Project Type:** Exploratory Data Analysis and Business Performance Analysis **|** **Tools Used:** Python, Pandas, NumPy, Matplotlib, Seaborn **|** **Environment:** Jupyter Notebook

## 1. Project Overview

This project analyses Swiggy food delivery data to understand customer ordering behaviour, food preferences, restaurant performance, delivery efficiency and customer satisfaction.

The objective was to explore ordering patterns, compare business performance across cities and restaurants, identify popular food categories, examine peak ordering periods and investigate relationships between order value, delivery time and customer ratings.

The analysis was performed using Python, with data exploration, cleaning, statistical analysis and visualisation to identify meaningful business insights and practical recommendations.

## 2. Dataset

The dataset contains **15,000 records and 15 columns**, covering food delivery orders across multiple cities in India from January to December 2025.

The dataset includes information relating to:

- Order details and order status
- Food categories
- Restaurant names
- Customer locations and cities
- Order value
- Payment methods
- Delivery time
- Customer ratings
- Order dates and ordering hours
- Delivery distance and delivery fees
- Discounts and other order-related information

The analysis focused on:

- Overall order and customer patterns
- Food category and restaurant performance
- City-wise order distribution
- Payment method preferences
- Order value and delivery performance
- Customer ratings and satisfaction
- Ordering trends by day and hour
- Relationships between numerical variables

## 3. Data Preparation

The dataset was explored and prepared using Python and Pandas before conducting the analysis.

The workflow included:

- Inspecting the dataset structure, dimensions and column data types.
- Examining missing values and duplicate records.
- Reviewing numerical and categorical variables.
- Preparing date and time information for temporal analysis.
- Organising categorical variables for comparisons across cities, restaurants, food categories and order status.
- Preparing the dataset for statistical analysis and visualisation.

The complete data preparation and analysis workflow is documented in the Jupyter Notebook.

## 4. KPI Definitions

The following key performance indicators were used to summarise the dataset:

| **KPI** | **Definition** |
|---|---|
| Total Orders | Count of order records |
| Average Order Value | Mean of the Order Value column |
| Average Delivery Time | Mean of the Delivery Time column |
| Average Customer Rating | Mean of the Rating column |
| Delivered Orders | Count of orders with Delivered status |
| Returned Orders | Count of orders with Returned status |
| Cancelled Orders | Count of orders with Cancelled status |

**Key calculations:**

- Total Orders = `COUNT(Order ID)`
- Average Order Value = `MEAN(Order Value)`
- Average Delivery Time = `MEAN(Delivery Time)`
- Average Customer Rating = `MEAN(Rating)`
- Delivered Orders = `COUNT(Delivered orders)`
- Returned Orders = `COUNT(Returned orders)`
- Cancelled Orders = `COUNT(Cancelled orders)`

## 5. Dashboard Preview

The dashboard consolidates the major visualisations from the Python analysis into a single overview.
![Swiggy Food Delivery Dashboard](screenshots/Swiggy%20Food%20Delivery%20Dashboard.jpg)

**Dashboard highlights:**

- Order status distribution
- Order distribution by food category
- Order distribution by city
- Top 10 restaurants by number of orders
- Order distribution by payment method
- Distribution of customer ratings
- Average order value across cities and food categories
- Top 10 restaurant order distribution across cities
- Average food category ratings across cities
- Order value versus delivery time
- Delivery time versus customer rating
- Order distribution by day of the week
- Order distribution by hour

The dashboard also presents four key performance indicators: total orders, average order value, average delivery time and average customer rating.

## 6. Key Findings

The analysis revealed the following patterns:

1. **Overall order volume:** The dataset contains 15,000 orders, of which 14,083 were delivered, 697 were cancelled and 220 were returned.
2. **Food category preferences:** North Indian food recorded the highest number of orders, with 2,402 orders, followed by Biryani with 1,986 orders.
3. **Restaurant performance:** Punjabi Tadka recorded the highest number of orders among the restaurants, with 634 orders.
4. **Payment preferences:** UPI was the most frequently used payment method, accounting for 6,276 orders.
5. **Ordering patterns:** 8 PM was the peak ordering hour, with 1,886 orders.
6. **Average order value:** The overall average order value was ₹611.92.
7. **Delivery performance:** The average delivery time was 43.23 minutes.
8. **Customer satisfaction:** The average customer rating was 3.99.
9. **Delivery time and customer ratings:** A negative correlation of approximately -0.389 was observed between delivery time and customer ratings, suggesting that longer delivery times tend to be associated with lower ratings.
10. **Order value and delivery time:** The correlation was approximately 0.001, indicating virtually no linear relationship between order value and delivery time.
11. **Delivery distance and time:** Delivery distance and delivery time showed a strong positive correlation of approximately 0.84.

## 7. Recommendations

Based on the analysis, the following actions could be considered:

1. **Prioritise popular food categories:** Maintain availability and restaurant partnerships for high-demand categories such as North Indian food and Biryani.
2. **Support high-performing restaurants:** Evaluate the operational practices of restaurants with higher order volumes to identify opportunities for improving service consistency.
3. **Improve peak-hour delivery operations:** Consider allocating delivery resources more effectively during peak ordering hours, particularly around 8 PM.
4. **Improve delivery efficiency:** Examine delivery routes and distance-related factors to identify opportunities to reduce delivery times.
5. **Monitor customer satisfaction:** Pay attention to delayed deliveries, as longer delivery times were associated with lower customer ratings.
6. **Review city-wise performance:** Compare order volumes, average order values and delivery times across cities to identify areas for operational improvement.

## 8. How to Use the Dashboard

The dashboard presents a consolidated visual summary of the Swiggy Food Delivery Data Analysis.

The dashboard can be viewed through the dashboard image or PDF provided in the `screenshots` folder.

**KPI cards provide an overview of:**

- Total Orders
- Average Order Value
- Average Delivery Time
- Average Customer Rating

**Visual analysis areas allow users to explore:**

- Order status distribution.
- Order distribution by food category and city.
- Top 10 restaurants by number of orders.
- Order distribution by payment method.
- Distribution of customer ratings.
- Average order value across cities and food categories.
- Restaurant order distribution across cities.
- Relationships between order value, delivery time, and customer ratings.
- Ordering trends by day of the week and hour of the day.
- Food category preferences across different time periods.

Users can refer to the dashboard for an overview of key business metrics and visual findings. The Jupyter Notebook provides the complete Python workflow, data preparation, exploratory analysis, and individual visualisations.

## 9. Limitations

- The analysis is based on the available dataset and its recorded variables.
- The findings reflect the recorded orders from January to December 2025 and may not represent future ordering behaviour.
- Correlation analysis identifies associations between variables but does not establish causation.
- The analysis is limited to the information available in the dataset and does not include external business or operational data.

## Conclusion

This project provided an opportunity to apply Python-based data cleaning, exploratory data analysis, statistical analysis, correlation analysis and data visualisation to a food delivery dataset.

The findings highlight customer ordering preferences, restaurant performance, city-wise differences, peak ordering periods and relationships between delivery performance and customer satisfaction. These insights provide a foundation for understanding food delivery operations and making data-driven business recommendations.
