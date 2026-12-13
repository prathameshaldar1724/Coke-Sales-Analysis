# Coke-Sales-Analysis
 
## Project Overview
This project analyzes Coca-Cola beverage sales across U.S. regions for the year 2021. It includes the sales data, basic data cleaning steps, and an analysis of sales by month, region, retailer and brand, along with a few simple business insights.
 
The main question is: what affects Coca-Cola's sales, and where should the focus be to sell more?
 
## Dataset Summary
- 3,888 sales records from 2 Jan 2021 to 25 Dec 2021
- 4 retailers: Sodapop, FizzySip, BevCo, DreamCo
- 5 regions and 50 states
- 6 brands: Coca-Cola, Diet Coke, Sprite, Fanta, Powerade, Dasani Water
 
## Project Structure
The Excel workbook contains the following sheets:
 
**Data**
Cleaned sales data including:
- Retailer details
- Invoice date, region, state, city
- Beverage brand
- Price per unit, units sold, total sales
- Operating profit and margin
- Helper columns: month, month number, quarter, weekday
 
**Pivot Tables**
Pivot tables and charts for sales by month, region, retailer, brand and state, plus units vs average price by month and a region-by-month heatmap.
 
**Analysis**
Short summary tables: brand ranking, best and worst months, and April vs July comparison.
 
**Dashboard**
One-page view with KPIs (total sales, units sold, average price), charts and slicers for region, brand and retailer.
 
## Data Cleaning Steps
1. Removed the title rows and the empty first column
2. Converted the data into an Excel Table
3. Removed extra formula cells that were not part of the data
4. Checked data types (dates, prices, units and sales are in the correct format)
5. Checked for blank cells and duplicate rows (none found)
6. Checked text columns for extra spaces and spelling differences (none found)
7. Added month, month number, quarter and weekday columns from the invoice date
8. Kept 2 rows with zero units sold because they add $0 to the totals
 
## Key Insights
- Total sales were $8,684,028 from 17,148,250 units, at an average price of $0.51
- Coca-Cola is the top brand with about $2.02M (23% of sales)
- The West is the biggest region with $2.84M, and Sodapop is the biggest retailer with $4.40M
- December, July, August and June bring about 45% of the yearly sales
- From April to July, units sold rose about 50% and average price rose about 40%, so sales more than doubled
