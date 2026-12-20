# Blinkit_sales-Dashboard
Interactive Blinkit Sales Analysis Dashboard built using Microsoft Power BI. This project explores sales performance, product category comparisons, outlet performance, and statistical analysis using data visualization, DAX measures, and interactive slicers.

Student: Kedar Satish Pawashe
Tool Used: Microsoft Power BI

1. Project Overview
This project focuses on analyzing Blinkit's sales data to understand product performance, outlet performance and overall sales trends. An interactive Power BI dashboard was developed to help business analysts and management make data-driven decisions through visual insights.

2. Dataset
Total Rows: 8,523
Total Columns: 12
Dataset: Cleaned_Data.xlsx
Data Type: Retail Sales Dataset
Dataset Fields:
Item Identifier
Item Fat Content
Item Type
Item Visibility
Item Weight
Outlet Establishment Year
Outlet Identifier
Outlet Location Type
Outlet Size
Outlet Type
Rating
Sales

Analysis Covered:
Overall Sales Performance
Product Category and Sales Comparison
Outlet Performance and Sales Relationships
Statistical Analysis of Sales

3. Data Preparation
Identified missing (null) values in the dataset.
Replaced missing values in the Item Weight column with the mean value.
Checked for duplicate records.
Verified column data types.
Reviewed product categories and outlet information.
Used Power Query for data cleaning and transformation.
Created DAX measures for sales calculations and statistical analysis.

Fields Created:
Total Sales
Average Sales
Median Sales
Minimum Sales
Maximum Sales
Sales Variance
Sales Standard Deviation

Top 4 Category Sales Percentage
Cancelled and Returned Orders: Not applicable because the dataset does not contain dedicated order cancellation or return status fields.

4. KPI Definitions
Total Sales = SUM(Sales)
Average Sales = AVERAGE(Sales)
Median Sales = MEDIAN(Sales)
Minimum Sales = MIN(Sales)
Maximum Sales = MAX(Sales)
Sales Variance = VAR.P(Sales)
Standard Deviation = STDEV.P(Sales)
Profit Margin % and Return Rate % were not calculated because the dataset does not contain profit, cost or return information.

5. Dashboard Preview
provided in Blinkit_dashBoard.pdf




7. Key Findings

Total sales recorded approximately ₹1.20M.
Average sales were ₹140.99, with a median sales value of ₹143.01.
Fruits and Vegetables generated the highest category sales, while Seafood generated the lowest.
Supermarket Type1 contributed the largest share of total sales.
The top four product categories contributed approximately 50.60% of total sales.
Sales variation was analyzed using variance and standard deviation.
Product visibility was examined to understand its relationship with sales.

7. Recommendations
Focus on high-performing product categories to maintain strong sales performance.
Analyze lower-performing categories to identify opportunities for improvement.
Evaluate outlet-wise sales performance to improve business strategies.
Monitor product visibility and its relationship with sales.
Use statistical analysis to identify unusual sales patterns and support better decisions.

8. How to Use the Dashboard
The dashboard contains four main analysis sections:
Overall Sales Performance
Product Category and Sales Comparison
Outlet Performance and Sales Relationships
Statistical Analysis of Sales

Interactive Slicers:
Outlet Type
Outlet Location Type
Outlet Size
Item Type
Item Fat Content
Users can select different slicer values to filter the visualizations and explore specific sales patterns.

9. Limitations
The analysis is based on the available dataset.
Transaction dates are not available for time-based sales trend analysis.
Profit margins cannot be calculated because cost and profit information is unavailable.
Return rates cannot be calculated because return records are unavailable.
Findings are limited to the available product and outlet attributes.
