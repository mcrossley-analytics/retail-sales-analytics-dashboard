Retail Sales Analytics Dashboard

<img width="957" height="505" alt="executive-dashboard" src="https://github.com/user-attachments/assets/ae543d22-895c-497c-b949-a1bebf029d95" />

Project Overview
  This project analyzes more than 50,000 retail transaction records using Microsoft Excel.
  
  The objective was to transform a large transactional dataset into a structured business analysis that could help management understand:
  
    - Overall sales and profitability
    - Monthly performance patterns
    - Product and category contribution
    - Regional and state-level performance
    - Customer segment behavior
    - Loss-making transactions and discount risk
    - The statistical distribution of sales and profit
  
  The final deliverable combines an interactive executive dashboard, supporting PivotTable analysis, and a statistical investigation of order-line Sales and Profit.
  
    Reporting scope: United States | 2014
    Comparison period: 2013
    Data type: Historical retail transaction data

Executive Dashboard

<img width="957" height="505" alt="executive-dashboard" src="https://github.com/user-attachments/assets/151f27c8-76d4-4941-8793-bd437d29561b" />

  The dashboard was designed to provide a high-level view of business performance while allowing users to explore the data through interactive Excel slicers.
  
  Headline KPIs
    KPI	            2014 Result
  Total Sales	         $733,947
  Total Profit	        $93,508
  Total Quantity  	     12,503
  Distinct Orders	        1,692
  Average Sales	         $58.70
  Profit Margin	          12.7%
  
  Sales increased by 20.6% compared with 2013, while Profit increased by 14.4%. However, Profit Margin declined from 13.4% to 12.7%, indicating that Profit did not grow as quickly as revenue.

Business Questions
  The analysis was developed to answer the following questions:
  
    1. How did the business perform throughout the year?
    2. What trends or patterns appeared in monthly Sales?
    3. Which categories and products contributed most to revenue?
    4. Which regions, states, and customer groups stood out?
    5. Where did the business perform strongly or weakly?
    6. What risks, concerns, and growth opportunities should management investigate?

Key Findings
  Annual Performance
    - United States Sales reached $733,947 in 2014, representing 20.6% growth compared with 2013.
    - Profit reached $93,508, an increase of 14.4%.
    - The business processed 1,692 distinct orders, containing 3,319 order lines and 12,503 units.
    - Profit Margin declined despite strong revenue growth, suggesting a need to protect profitability while increasing Sales.
  
  Monthly Trends
    
    - November generated the highest monthly Sales at $112,326.
    - February generated the lowest monthly Sales at $20,284.
    - The fourth quarter contributed 38.2% of annual revenue.
    - Ten of the twelve months exceeded their equivalent 2013 Sales results.
    - November produced peak Sales but a Profit Margin of only 8.6%.
    - March generated the highest monthly Profit at $12,958.
  
  Category Performance
    
    - Technology was the strongest category, producing $272,033 in Sales and $50,707 in Profit at an 18.6% margin.
    - Office Supplies generated $246,527 in Sales and $39,782 in Profit at a 16.1% margin.
    - Furniture generated $215,387 in Sales, but only $3,018 in Profit, resulting in a margin of just 1.4%.
    - Tables recorded an $8,141 loss, while Machines recorded a $2,869 loss.
  
  Products and Revenue Drivers
  
    - Technology contributed 37.1% of total revenue.
    - Office Supplies contributed 33.6%.
    - Furniture contributed 29.3%.
    - Phones led subcategory Sales at $105,643, followed by Chairs at $95,554.
    - The Canon imageCLASS 2200 Advanced Copier was the highest-revenue individual product, generating $35,700 across three order lines.
    - The second-ranked product by revenue, the Martin Yale letter opener, generated $11,826 in Sales but recorded a $1,233 loss, demonstrating why revenue rankings should be evaluated alongside Profit.
  
  Regional and Customer Performance
  
    - The West was the strongest region, producing $250,633 in Sales and $43,901 in Profit.
    - The Central region recorded a Profit Margin of only 5.1%.
    - California was the strongest state, generating $146,729 in Sales and $29,403 in Profit.
    - Texas recorded an $8,839 loss.
    - Illinois recorded a $6,746 loss.
    - The Consumer segment contributed 45.3% of revenue.
    - Raymond Buch was the highest-revenue customer, producing $14,203 in Sales.

Statistical Analysis

  The project extends beyond dashboard reporting by examining the distribution of order-line Sales and Profit.
  
  Measures of Central Tendency
  Measure	                  Result
  Mean Order-Line Sales	   $229.86
  Median Order-Line Sales	  $54.49
  Mode Order-Line Sales	    $12.96
  Mean Order-Line Profit	  $28.66
  Median Order-Line Profit	 $8.67
  
  Mean Sales were substantially higher than median Sales, indicating that a relatively small number of large transactions increased the average.
  
  The same pattern appeared in Profit, where high-profit transactions pulled the mean above the median.

Distribution Analysis

  - Approximately 62.9% of order lines generated Sales of $100 or less.
  - Approximately 89.2% generated Sales of $500 or less.
  - Sales skewness was 12.97, confirming a strongly right-skewed distribution.
  - Profit skewness was 7.56, also indicating a strong positive skew.
  - High-value and high-profit transactions occurred much less frequently than lower-value transactions.
  
  IQR Outlier Analysis
  The interquartile range method was used to identify potential outliers.
  
  Sales
    - First Quartile: $17.03
    - Third Quartile: $204.99
    - Upper Outlier Boundary: $486.93
    - Potential Sales Outliers: 366 order lines
    - Outlier Share: 11.0%
  All identified Sales outliers occurred above the upper boundary, reinforcing the conclusion that a smaller number of unusually high-value transactions extended the upper tail of the distribution.
  
  Profit
    - First Quartile: $1.76
    - Third Quartile: $28.26
    - Lower Outlier Boundary: -$37.99
    - Upper Outlier Boundary: $68.01
    - Potential Profit Outliers: 639 order lines
    - Outlier Share: 19.3%
  Profit outliers occurred on both sides of the distribution, including unusually large losses and unusually high profits.
  
Statistical Analysis Screenshots

<img width="959" height="505" alt="statistical-analysis 1" src="https://github.com/user-attachments/assets/eb06838a-3ab3-4b33-956e-3685bb685b07" />
<img width="959" height="503" alt="statistical-analysis 2" src="https://github.com/user-attachments/assets/e3b3fcf4-450c-4137-b43e-8d86b3f6def5" />
<img width="959" height="503" alt="statistical-analysis 3" src="https://github.com/user-attachments/assets/2f0bcaf0-b594-47e3-8ab9-94838b392893" />
<img width="959" height="395" alt="statistical-analysis 4" src="https://github.com/user-attachments/assets/e2c4f185-3685-4bc0-984a-c600ce444379" />

Risks and Opportunities
  Risks
  
    - Approximately 18.7% of order lines were loss-making, producing combined gross losses of $53,871.
    - All 303 order lines discounted by 50% or more were loss-making, with combined losses of $34,148.
    - This relationship warrants further investigation, although the analysis does not prove that discounting alone caused the losses.
    - Furniture produced substantial revenue but very little Profit.
    - Tables, Machines, Texas, Illinois, and the Central region require closer review.
    - Strong November Sales did not translate into an equally strong Profit Margin.
  Opportunities
    - Protect and expand profitable Technology Sales.
    - Investigate whether Copier performance can be repeated without relying on a small number of large transactions.
    - Review profitable Paper and Office Supplies products for scalable growth.
    - Evaluate high-revenue products using both Sales and Profit rather than revenue alone.
    - Investigate the commercial and cost conditions behind loss-making transactions before introducing discount restrictions.

Excel Skills Demonstrated

  - Data cleaning and preparation
  - Excel Tables and structured references
  - PivotTables and PivotCharts
  - Excel Data Model
  - Distinct counting of Order IDs
  - Dashboard design
  - KPI reporting
  - Interactive slicers
  - Geographic analysis
  - Conditional aggregation
  - Dynamic-array formulas
  - SUMIFS, COUNTIFS, FILTER, XLOOKUP, and MAXIFS
  - Measures of central tendency
  - Frequency distributions
  - Skewness analysis
  - Quartiles and interquartile range
  - Outlier detection
  - Business-focused interpretation
  - Translating analysis into management recommendations

Workbook Structure

Worksheet	                   Purpose
Project Overview	           Introduces the project and workbook navigation
Executive Dashboard	         Presents KPIs and interactive business visuals
US Summary	                 Summarizes the principal 2014 United States findings
Statistical Analysis	       Examines distributions, skewness, extremes, and outliers
Raw Data	                   Preserves the original transaction-level records
Data Model	                 Contains the structured analytical table and derived fields
Supporting Analysis	         Contains category, region, customer, product, and monthly PivotTables

## Download the Interactive Workbook

[⬇️ Download the completed Excel workbook](./Retail%20Sales%20Analytic%20Dashboard.xlsx)

The workbook should be downloaded and opened in the Microsoft Excel desktop application. Some features, including PivotCharts, slicers, structured references, and the Excel Data Model, may not function correctly in a browser or Google Sheets preview.

Data Limitations

  - The dataset is historical and ends in 2014.
  - The primary reporting scope is the United States in 2014.
  - No budget or target data was provided.
  - Branch-level information was not available.
  - Profit is the supplied dataset field and was not independently reconciled against a detailed cost model.
  - Statistical outliers are potential areas for investigation and are not automatically errors that should be removed.
  - The observed relationship between high discounts and losses does not, by itself, establish causation.

Project Outcome
  
  This project demonstrates an end-to-end Excel analysis workflow, beginning with transaction-level data and progressing through structured calculations, interactive reporting, statistical analysis, and business recommendations.
  
  The final workbook was designed to help a management audience move beyond headline revenue and evaluate the underlying drivers of profitability, risk, and future growth.
