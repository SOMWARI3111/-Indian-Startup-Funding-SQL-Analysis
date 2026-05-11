 Indian Startup Funding Analysis — SQL Project
BY-AYUSH KUMAR

# Project Overview
Analysis of India's startup funding ecosystem using 
PostgreSQL to uncover investment trends, identify 
key investors and evaluate city-wise startup health!

India is producing unicorns at record pace — yet most analysis focuses on top-tier cities and famous startups. This project digs deeper to find hidden patterns in 5 years of funding data that could guide both investors and founders!"

# Dataset
Source:Indian Startup Funding Dataset (2020–2025)	
Records: 1100 rows
Period: 2020-2025
Key columns:
 Startup, 
Industry, 
City, 
InvestmentAmount_USD, 
InvestmentType,
 Investor, 
 Year



# Tools Used
Tools: PostgreSQL, CSVFiddle
Techniques: CTEs, Window Functions, 
String manipulation, Date functions,
Subqueries, Conditional aggregations
Dataset: 1100 rows, 8 columns, 2020-2025




# Business Questions Answered

1. Top Funded Startups by Total Investment
Find the top 10 startups that received the highest total funding (sum of `InvestmentAmount_USD`) between 2020 and 2025. For each startup, also show the number of funding rounds they raised.

 2. Funding Trend by Year
Calculate the total funding amount, number of deals, and average funding per deal for each year from 2020 to 2025. Sort the results by year in ascending order.

3. Most Active Investors
Identify the top 10 most active investors who have participated in the maximum number of funding rounds.  
For each investor, show:
- Number of funding rounds
- Total amount invested

4. Industry-wise Funding Analysis
For each Industry, calculate:
- Total funding received
- Number of funding rounds
- Average funding per round
- Highest single round amount

Display only industries that received more than $50 Million in total funding. Rank them by total funding in descending order.

5. City-wise Startup Ecosystem (Basic + Advanced)

Basic Version
Rank the top 10  cities by total funding received. For each city, show:
- Total funding
- Number of unique startups
-Number of funding rounds
- Average funding per startup

Advanced Version
Improved the analysis by handling cases where the same startup name appears in different industries.  

For each city:
- Total funding received
- Number of unique startups (considering industry)
-Number of funding rounds
- Average funding per unique startup

Why Advanced? 
Prevents inflation of startup count when the same name operates in multiple sectors.
 6. Series-wise Funding Preference
Analyze funding patterns by InvestmentType (e.g. Private Equity, Seed Funding,Debt Funding). For each type, calculate:
- Total investment amount
- Number of deals
- Percentage of total market share

7. Super Investor Identification 
Identify the Top 5 Investors based on the breadth of their portfolio — i.e., investors supporting the highest number of  unique companies  across different industries.

8. Repeat Startups / Multiple Funding Rounds
Identify startups that have raised more than one funding round. For each such startup, display:
- Startup name
- Industry
- Number of funding rounds
- Total cumulative funding received

Sort by number of funding rounds in descending order and show the top startups with the highest number of rounds.



9.Funding Amount Distribution (Bucket Analysis)

Q9 was intentionally solved two ways — Q9A categorizes each funding round individually while Q9B first aggregates all rounds per startup then categorizes! The difference is striking — Q9A shows 526 seed ROUNDS while Q9B shows only 25 seed STARTUPS — meaning many startups raised multiple small rounds. More importantly Q9B reveals that just 107 companies captured 97% of all capital — a concentration story that Q9A alone could never tell!
Categorize all funding rounds into three size buckets:
- Seed Stage (< $1M)
- Mid-Scale ($1M to $50M)
- Large-Scale(> $50M)

For each bucket, calculate:
- Total investment amount
- Number of funding rounds
- Percentage share of total funding

Sort by total investment descending.

Q9:NOT SPECIFIED IN THE QUESTION WHETHER: 
 a startup may get 5 fundings of less than 1 million so we have to consider all 5 in the seed stage bucket or sum it up to 5  million and count in mid-scale ?
SO WE DO BOTH BECAUSE WE LOVE SQL!

9A: counting individually
&
9B.Group by startups the fundings, sum them up and then  categorize into the three buckets





10.The Year-to-Date (YTD) Growth Tracker
Generate a report that calculates the total funding raised per Month and Year. You were required to create a running total that shows cumulative growth but resets every time a new year begins.

11.Top Investors by Industry (Advanced)
For each Industry, find the top 3 investors who have invested the highest total amount in that industry.




12: The Ecosystem Robustness Report

Create a comprehensive "City Health Report" to evaluate the quality of startup hubs. You needed to calculate three key metrics for every city in the dataset.

Key Requirements:

Total Capital: Calculate the SUM(InvestmentAmount_USD) (converted to Millions for readability).

Founder Density: Count the DISTINCT Startup names to see how many individual companies are actually operating there.

Efficiency Metric: Calculate the Average Funding per Startup to see if the city's wealth is spread across many players or concentrated in one or two "unicorns."

Sorting: Order the results by the Unique Startup Count (descending) to highlight the most "robust" hubs first.


# Key Findings
→ Kolkata and Ahemdabad being the 2nd Tier City has surpassed the old legacy industrial hubs of India in the ongoing of wave of Startup Culture with Kolkata being the most ROBUST  hub across India.

→  “WorkPay” has emerged out as  the most successful startup in the past half-decade with most number of funding rounds raised.

→ New Startups are coming over in huge numbers as we can see that a total of 353 seed deals have been closed in the last 5 years.

→FoodTech industry is in the boom of the startup-era in the past half-decade showing the exponential growth of packaged foods consumption too. 



# Skills Demonstrated
- Subqueries
- CASE WHEN statements
- Date/Time analysis
- Advanced Aggregations (`GROUP BY`, `HAVING`)
- String Manipulation (`string_to_array`, `unnest`, `TRIM`)
- Window Functions (`DENSE_RANK()`, `SUM() OVER()`)
- CTEs (Common Table Expressions)
- Complex Business Logic & Insights


THE END
