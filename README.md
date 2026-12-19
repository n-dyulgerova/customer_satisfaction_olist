# Customer Satisfaction Analysis | Olist Store

This project looks at customer satisfaction in the Brazilian eCommerce marketplace Olist. The aim was to understand which factors have the greatest influence on customer reviews and whether delivery performance, product characteristics, price or other order-related variables affect the customer experience.

The project was completed as a team-based final assignment during my Data Analyst course.

## Goal

Identify the main factors influencing customer satisfaction and explore how eCommerce businesses can use this information to improve their delivery processes and customer experience.

## Data Preparation

The analysis uses Olist's public Brazilian eCommerce dataset, which contains information about orders, customers, sellers, products, payments and reviews from 2016 to 2018.

The original data was provided in several related tables. The relevant tables were joined in SQL and then imported into Python for further preparation and analysis.

The preparation included:
- Reviewing missing and inconsistent values
- Checking order status timestamps and data formats
- Removing fields that were not relevant to the analysis
- Replacing missing product categories with "other"
- Creating a final dataset from the orders, order items, customers, products, category translations, reviews and sellers tables

Payment data was also analysed separately.

## Methodology

The analysis combined descriptive statistics and predictive modelling.

Several time-related variables were created to examine the different stages of the order process:
- Order approval time
- Time from approval to carrier
- Carrier-to-customer delivery time
- Total delivery time
- Order delay compared with the estimated delivery date

Other factors were also tested, including freight value, product dimensions and weight, product photos and description, price, payment installments, distance between buyer and seller, order size, seller performance and product category performance.

Customer reviews were analysed in two ways:
- The original review score, from 1 to 5
- A binary satisfaction variable, where scores of 4 or 5 were treated as positive reviews

The predictive analysis included:
- Linear regression
- Logistic regression
- Multiple linear regression
- Multiple logistic regression
- Random Forest Regressor
- Random Forest Classifier

K-means clustering was also used for customer segmentation.

## Results

The analysis highlighted **order delay and total delivery time** as the two main factors influencing customer satisfaction.

The Random Forest Classifier was also used to assess the relative importance of the other variables included in the analysis.

The findings point to delivery performance as an important area for eCommerce businesses to monitor when working to improve customer experience.

## Dashboard

The project also includes a Power BI dashboard presenting the analysis.

[Olist Power BI Dashboard (PDF)](https://github.com/NellyDyulgerova/Power-BI-Dashboard/blob/eab8e47b89fdabc567575c76dd2a73e89e70ff22/Olist%20Dashboard_3.pdf)

## Tools

SQL, Python, Pandas, Seaborn, Matplotlib, Scikit-learn, Statsmodels, Power BI

## Dataset

The project uses the public datasets provided by Olist:

- [Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- [Olist Marketing Funnel Dataset](https://www.kaggle.com/datasets/olistbr/marketing-funnel-olist)

## Project Files

- [Python Analysis](Technical_Submission_Final.ipynb)
