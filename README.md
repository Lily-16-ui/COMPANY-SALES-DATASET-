# COMPANY-SALES-DATASET-

## TABLE OF CONTENT

- [Project Overview](#project-overview)
- [Data Sources](#data-sources)
- [Tools](#tools)
- [Data Cleaning](#data-cleaning)
- [Exploratory Questions](#exploratory-questions)
- [Insights](#insights)
- [Recommendations](#recommendations)
- [References](#references)

### PROJECT OVERVIEW 

This dataset contains sales record ranging from product lines, customer data, deal size, pricing, and geographic distribution. It gives a comprehensive view of a company’s sales performance across regions, countries and categories.

### DATA SOURCES

Kaggle.com 

### TOOLS

Excel

### DATA CLEANING 

This is a detailed step by step process:
- Duplicated the dataset
- Auto fitted rows and columns
- Removed duplicate values (of which none was found)
- Replaced blank cells with N/A
- Deleted ‘Address Line 2’ and ‘State’ columns (decided they weren’t necessary)
- Under the ‘City’ column, I replaced NYC with New York City
- Under the ‘Order date’ column, I separated the time from the date and deleted the
time.
- Under ‘territory’ column: replaced NA with North America; EMEA with Europe,
Middle East, Africa; APAC with Asia Pacific.
- Under ‘Country’ column, replaced USA with United States of America; UK with
United Kingdom.
- Under ‘Months’ column, replaced the digits 1-12 with their respective months.
- Under ‘Quarter’, changed 1 to First, 2 to Second, 3 to Third, 4 to Fourth.
- Changed QTR_ID to Quarter
- Changed Month ID to Month
- Changed Year ID to Year
- Changed MRSP to Manufacturer’s suggested retail price
- Changed Price each to Price each / Retail Price
- Changed Sales to Total sales

### EXPLORATORY QUESTIONS 

We were aiming to know:
- What product line had the highest total sales and in what year?
- The country with the highest and lowest sales.
- Who the top 10 customers are, and what they purchase frequently.

### INSIGHTS

- Classic cars had the highest total sales in the year 2004.
- The United States of America has the highest sales.
- Ireland has the lowest sales.
- The top 10 customers are: Anna’s Decorations Ltd., Australian Collectors Co., AV stores Co., Dragon Souvenirs Ltd., Euro Shopping Channel, La Rochelle Gifts,
Land of Toys Inc., Mini Gifts Distributors Ltd. Muscle Machine Inc., The Sharp
Gifts Warehouse. They all mostly purchase classic cars.
- There were zero sales in the third and fourth quarters of 2005.
- There is a consistent fluctuation in sales through 2003-2005.
- There was a drop in sales in 2005.

### RECOMMENDATIONS 

- More advertising power should be put in the other product lines.
- I would recommend reviewing sales strategies to boost sales in the coming
years.

### REFERENCES

Kaggle.com 
