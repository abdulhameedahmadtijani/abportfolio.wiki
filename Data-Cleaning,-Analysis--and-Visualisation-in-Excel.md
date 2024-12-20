### Project Overview

This data analysis project focused on providing valuable insights into Vrinda Sales Store's performance for the year 2022. The primary objective is to generate a comprehensive annual sales report that will enable Vrinda to understand its customers better and strategically drive sales growth in 2023.

In this analysis, I identified key trends, offered data-driven recommendations and gained a deeper understanding of the store's sales data. Specifically, I examined the channels through which customers make purchases, determined which channels contribute the most to sales, and identified areas for improvement. Additionally, I analysed the regions with the highest purchase activity, tracked the number of sales made over time, and assessed which products drive sales and where the customers are located across India.

### Data Sources 

- **Sales Data:** The main dataset used for this analysis is the "Vrinda Store Data Analysis," which contains detailed records of each sale made by the company throughout the year 2022. 

Check out the original Dashboard by **Rishabh Mishra**  [here](https://www.youtube.com/watch?v=gTK5rNhWJyA)

### Data Cleaning 

- **Data Sorting and Correction:** The data was meticulously sorted to ensure accuracy. The **FIND and REPLACE** tools were utilized to detect and correct any discrepancies or inconsistencies within the dataset.

### Data Processing

- **Age Categorization:** The customers' ages were grouped into categories using the **IF** function. This allowed for the classification of customers into three distinct age groups: Teenagers, Adults, and Older Adults.

  ```excel
  =IF(E2>=50,"Older Adults",IF(E2>=30,"Adults","Teenagers"))
  ```

- **Month Extraction:** The **TEXT** function was employed to extract the month from the date data provided, enabling the analysis of sales trends on a monthly basis.

  ```excel
  =TEXT(G3,"mmm")
  ```


### Data Analysis

- **Pivot Tables:** Pivot tables were created to summarize the data effectively, allowing for a deeper analysis of sales performance across various dimensions such as region, product, gender, and sales channels.


### Interactive Dashboard

- **Dashboard Creation:** An interactive dashboard was developed to visually present the key findings and insights from the data. This dashboard provides a dynamic view of sales trends, customer demographics, and other critical metrics, enabling stakeholders to make informed decisions.

### Results/Findings – Insights

- **Gender Analysis:** Women are more likely to purchase products from the store, accounting for 65% of total sales, compared to 36% by men.
- **Regional Analysis:** Maharashtra, Karnataka, and Uttar Pradesh emerged as the top three states with the highest number of sales, contributing to 70% of the total sales.
- **Age Group Analysis:** The Adult age group (30-50 years) is the highest contributor to sales, making up approximately 50% of total sales.
- **Sales Channel Analysis:** Amazon, Flipkart, and Myntra are the top three sales channels through which customers purchase their products, collectively accounting for around 80% of total sales.



### Recommendations to Improve Vrinda Store Sales

- **Targeted Marketing:** Focus on women customers aged 30-40 years residing in Maharashtra, Karnataka, and Uttar Pradesh by offering targeted ads, discounts, or coupons available on Amazon, Flipkart, and Myntra. This strategy is likely to increase engagement and drive sales through these channels.
