                   power BI Assignment Data Transformation & Data modeling                         


Project: Power BI - Sales Data Analysis

Files Included:
     1. Sales http://Dashboard.pbix - Power BI Dashboard File
     2. Sales http://Analysis.pdf - Report with Screenshots, DAX Formulas and Explanations

Dataset Used:
     1. List of Orders
     2. Order Details
     3. Sales Target
 
Calculated Columns Created:
     1. Category Type = Category & " - " & Sub-Category
     2. Revenue per Order = Amount * Quantity
     3. Sales Category = IF(Amount > Average Amount, "Above Average", "Below Average")

Measures Created:
     1. Order Count = COUNTROWS('Order Details')
     2. Average Profit in Delhi = CALCULATE(AVERAGE(Profit), State = "Delhi")
     3. YTD Sales = TOTALYTD(SUM(Amount), Order Date)

Visualizations Created:
     1. Clustered Column Chart - Sales Target Achievement by Category
     2. Donut Chart - Max Profit Margin by Sub-Category
     3. Line Chart - Monthly Sales Trend
     4. Scatter Chart - Profit vs Quantity by Sub-Category
     5. Cards - Total Sales, Total Target, Min Target
     6. Matrix - Sales Performance
     7. Map - Geographic Sales by City
     8. Treemap - Sales by Sub-Category
     9. Funnel Chart - Order Count by State

 Open:
    Open . Assignment 02.pbix file in Power BI .
    Open .Sales Analysis pdf file in any PDF Reader.


