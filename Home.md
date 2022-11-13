# Welcome to the Superstore_2015 wiki!
# Superstore Case Study
## Introduction
Superstore is seeking expertise to determine what works best for them in light of the market's intensifying competition and rising demand. They want to know which items, geographies, categories, and consumer groups to target and which to avoid. It is necessary to develop a regression model in order to forecast sales and profits and get insights on how to enhance operations in general.

### Objectives
The purpose of this analysis is to determine the impact of sales and profit in each category of the dataset. This will advise the shop on how to enhance delivery of orders and what goods to carry.

# ASK
The project aims to analyze the collected data to provide insight into the delivery schedule and locations with the greatest sales and profits. I will provide advice for establishing a business strategy based on the results.

# PREPARE
Data
The data includes 3 data sets which includes orders, users and returns. We have reduced the dataset's complexity to a single data file.

## Metadata
Row ID => Unique ID for each row. Order ID = unique order ID for each customer. Order Date = Order Date of the product. Ship Date => Shipping Date of the Product Ship Mode: Shipping Mode specified by the Customer Customer ID: A unique ID to identify each customer. Customer Name = "Name of the Customer." Segment: The segment to which the customer belongs. Country => Country of residence of the customer. city = "city of residence" of the customer. State = state of residence of the customer. Postal Code: The postal code of every customer. Region: The region to which the customer belongs. Product ID is the unique ID of the product. Category: Category of the product ordered. Sub-Category: The category of the product ordered. Product Name = "Name of the Product" Sales = Sales of the Product. Quantity = quantity of the product. Discount provided. Profit = Profit/Loss incurred.

# PROCESS
It will be used since it can handle massive amounts of data. Moreover, data may be readily cleansed and displayed, facilitating analysis. The data were collected in a zip file before being converted to excel and submitted to R. The materials were submitted for additional review. \ The information is presented in a tabular format with consistent column titles. Additionally, some column names were changed since they were unclear. The data type in the dates is inconsistent; the data appears in the wrong date format, which is "dd/mm/yy," but is really a character and in "mm/dd/yy" format. As a result, the data type is modified to remedy the issue. In addition, the data types of the "started at" and "ended at" columns are specified.
