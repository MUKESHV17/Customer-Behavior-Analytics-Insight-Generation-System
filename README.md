# Customer-Behavior-Analytics-Insight-Generation-System
Data Analysis Key Findings
Dataset Overview: The dataset initially contained 9800 rows and 18 columns.
Data Quality:
Initially, 11 missing values were identified in the 'Postal Code' column; these were imputed with 0 and the column type was converted to integer.
No duplicate rows were found in the dataset.
Data Type Conversion: 'Order Date' and 'Ship Date' columns were successfully converted from object to datetime objects, enabling time-series analysis.
Feature Engineering: New features such as 'Order Year', 'Order Month', 'Order Day of Week', and 'Ship Duration' were created, enriching the dataset for deeper analysis.
Sales Distribution & Outliers:
Sales data showed a significant right-skewness, with a mean of $230.77 and a median of $54.49, indicating the presence of many small sales and a few very large transactions (maximum sale: $22,638.48).
Outliers were observed in 'Sales' and 'Ship Duration' through box plots, suggesting extreme values for both high sales amounts and extended shipping times.
Regional Performance:
The West region had the highest total sales ($710,219.68), followed by East ($669,518.73), Central ($492,646.91), and South ($389,151.46).
California emerged as the top-performing state by sales ($446,306.46), with New York ($306,361.15) and Texas ($168,572.53) also being significant contributors.
Product Performance:
Technology was the highest-grossing product category with total sales of approximately $827,455.87, followed by Furniture ($728,658.58) and Office Supplies ($705,422.33).
Phones ($327,782.45) and Chairs ($322,822.73) were the leading sub-categories in terms of sales.
Fasteners had the lowest total sales, amounting to approximately $3,001.96.
Customer Segmentation:
The Consumer segment generated the highest total sales (approximately $1.15 million) and the most orders (2537 unique orders).
The Home Office segment showed the highest average order value (approximately $243.40), despite having fewer total sales and orders compared to Consumer and Corporate segments.
Time-Series Trends:
Yearly sales showed a slight dip from 2015 to 2016, followed by significant growth in 2017 and 2018. 2018 recorded the highest total sales ($722,052.02).
Monthly sales trends exhibited seasonal patterns across years.
Correlation Analysis: A correlation matrix was successfully generated for numerical variables such as 'Sales', 'Order Year', 'Order Month', 'Order Day of Week', 'Ship Duration', and 'Postal Code', providing insights into their linear relationships.
Insights or Next Steps
Strategic Resource Allocation: Given the significant sales performance of the West and East regions, and specific states like California and New York, focus marketing efforts and optimize logistics in these high-performing areas to maximize revenue.
Product Portfolio Optimization: Leverage the success of 'Technology' products, particularly 'Phones' and 'Chairs', while investigating the underperformance of 'Fasteners' to determine if product improvements, targeted promotions, or discontinuation are necessary.
Tailored Customer Engagement: Develop differentiated strategies for customer segments: encourage repeat purchases and loyalty among the high-volume 'Consumer' segment, and focus on upselling or cross-selling high-value items to the 'Home Office' segment to capitalize on their higher average order value.
