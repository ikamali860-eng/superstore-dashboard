# Superstore- Streamlit Dashboard 
## Business Problem
Retail businesses need to monitor sales performance across regions, products, and customer segments in order to make data-driven decisions. This project aims to analyze data and build an interactive dashboard that helps stakeholders quickly identify trends, top-performing products, and areas of imporvement.
## Dashboard Preview 
### KPI Dashboard
<img src="Images/KPI.png" width="700">

# 1. Key Performance Indicator (KPIs)

**Key Metrics:**

- **Total Sales:** $2,261,537
- **Total Orders:** 1230
- **Average Sale:** $230.77

**Key Insight:**
- The dashboard provides a high-level overview of the store’s sales performance through three key metrics. These indicators help monitor overall revenue, order volume, and average sales value, providing a quick snapshot of business performance.

# 2. Interactive Dashboard Filters

**Description:**
- The sidebar provides interactive filtering options that allow users to explore sales data based on selected regions and date ranges.

**Business Value:**
- These filters enable users to perform more focused analysis, compare sales performance across different regions and time periods, and identify relevant trends without manually modifying the dataset. 

### Sales by Category & Time
<img src="Images/Sales by category & time.png" width="700">

**Description:**
- Sales by Category chart analyzes the distribution across the three main product categories: Furniture, Office Supplies, and Technologies.
- Sales over time identify trends, fluctuations, and potential seasonal patterns.

**Key Insight:** 
- For **Sales by Category**, **Technology** leads overall revenue sitting above **800k** (roughly **~830k-840k**), it outperforms the other two categories. Tighter competition between **Furniture** and **Office Supplies**, both sit in **~700k-740k** band, with Furniture slightly ahead of Office Supplies. Furthermore, no single category dominates to the point of making others negligible, all three contribute substantial volume, so growth levers can work across the catalog while prioritizing higher-ticker Technology items. Therefore this is a relatively balanced mix.

- The **Sales Over Time** chart reveals a **highly volatile**, event-driven revenue pattern rather than a smooth, steady trend. Because sales are plotted at a **granular daily order level**, the vast majority of activity clusters tightly between **0 and 5k**, creating a dense baseline punctuated by sharp, isolated outliers. The most dramatic peak occurs early in the timeline, surging to roughly **28k**, followed by secondary major spikes of around **18-19k** in early **2017** and several **12-15k** bursts scattered between **2016 and 2018**. While these recurring high-value peaks suggest the presence of occasional bulk of orders, promotions, or seasonal surges, the high frequency of noise makes it difficult to determine whether the underlying baseline sales are actually growing or remaining flat over time.

### Sales by Region & Top 10 Products
<img src="Images/Sales by region & Top 10 products.png" width="700">

**Description:**
- Sales by Region chart examines the geographical distribution of sales across the four regions: West, East, Central, and South.
- Top 10 Products chart identifies the ten products generating the highest total sales.

**Key Insights:**
- The **Sales by Region** chart reveals a clear geographical concentration, with the **West(31.4%)** and **East(29.6%)** regions acting as the primary revenue engines and collectively accounting **61%** of total sales. In contrast, the **Central(21.8%)** and **South(17.2%)** regions contribute significantly less, leaving a noticeable 14.2% gap between the top-performing West and lowest-performing South. This imbalance suggests that while the coastal markets are well-penetrated, there may be untapped growth opportunities or potential logistical and competitive barriers in the Central and South regions that warrant closer investigation.

- The **Top 10 Products** chart is heavily skewed by a single standout performer: the **Canon imageCLASS 2200 Advanced Copier**, which leads the pack by a wide margin with sales surging past 60k. The remaining nine products—primarily high-ticket office equipment such as binding systems (GBC DocuBind models, Ibimaster), printers/copiers, a Cisco TelePresence videoconferencing unit, and HON task chairs—cluster much more tightly around the 15k to 25k range. This steep drop-off highlights a heavy reliance on one flagship technology item, making it important to protect stock and margins on the Canon copier while exploring ways to lift sales across the rest of the top-tier catalog.

### Sales by State 
<img src="Images/Sales by state.png" width="700">

**Description:**
- Sales by State map chart visualizes sales performance across US states using a geographical map.

**Key Insights:**
- The **Sales by State** map (covering **2015/01/02 – 2018/12/30** across **All** regions) shows that revenue is heavily concentrated in just a handful of key states rather than spread evenly across the country. **California** is the undisputed leader in the darkest shade of blue, approaching or exceeding **400k+**, followed by **New York** in the **~300k** range and **Texas** in the **~150k–200k** tier. A few secondary markets—such as **Washington**, **Pennsylvania**, **Florida**, **Illinois**, **Ohio**, and **Michigan** show moderate activity, while the vast majority of the central, mountain, and southern states remain very light blue, indicating relatively low sales volume. This stark geographic skew highlights a strong reliance on a few powerhouse coastal and major metro states, suggesting that while those core markets should be protected, there is substantial untapped potential or regional barriers to investigate—across much of the U.S. interior.

### Sales by Customer Segment & Sales Heatmap
<img src="Images/Sales by customer segment & heatmap.png" width="700">

**Description:** 
- Sales by Customer Segment Analysis chart compares sales contributions across Consumer, Corporate, and Home Office customer segments.
- Sales Heatmap chart examines sales distribution across product categories and months.

**Key Insights:**
- The **Sales by Customer Segment** shows the consumer is the dominant revenue driver generating roughly **$1.15M**, the Consumer segment accounts for more than half of total sales and clearly leads the business. The Corporate sits firmly in second at around **$0.7M** (~$690k-$700k), Corporate contributes a substantial share, though still well behind Consumer. For Home Office is the smallest contributor generating roughly **$0.43M**, Home Office trails both segments significantly less than half of Consumer's volume. Therefore, a clear concentration with revenue heavily skewed toward individual buyers, there is an opportunity to evaluate whether Corporate and Home Office accounts can be expanded through targeted B2B offers or bulk-purchase incentives.

- The **Sales Heatmap** groups months into three broad bucket (0–5, 5–10, and 10+), and the **middle column (5–10)** is unmistakably the darkest for every single category—reaching **300k+** in **Technology** and close to **~280k–300k** in both **Office Supplies** and **Furniture**. Technology leads early and stays competitive, in the first bucket (0–5), Technology stands out at around **~270k–280k**, while Office Supplies and Furniture sit much lower near the **~190k–210k** floor. In the final bucket (10+), sales moderate across all three categories, with Technology and Furniture settling in the mid-range (~230k–250k) and Office Supplies dropping to the lighter ~210k–220k band.

### Monthly Sales Trend
<img src="Images/Monthly sales trend.png" width="700">

**Description:**
- Monthly Sales Trend analyzes monthly sales patterns to identify recurring fluctuations throughout the year.

**Key Insights:**
- The **Monthly Sales** chart shows an **overall upward trend** in monthly sales, despite noticeable fluctuations throughout the year. Sales reach their lowest point in February, before experiencing a significant increase in March. After several ups and downs, sales rise considerably from July onwards, reaching their highest level in November at approximately **270,000**. However, sales decline slightly in December to around **245,000**. Overall, the second half of the year demonstrates stronger sales performance than the first half, suggesting positive business growth towards the end of the year.

### Pareto Analysis (80/20 Rule)
<img src="Images/Pareto analysis.png" width="700">

**Description:**
- Pareto Analysis demonstrates the cumulative contribution of individual products to total sales.

**Key Insights:**
- The **Pareto Analysis** reveals that product sales are unevenly distributed with a small number of products generating a significant proportion of total revenue. **The Canon imageCLASS 2200 Advanced Copier** stands out as the **best-selling product**, contributing substantially more sales than the other items. The remaining products show relatively lower and more evenly distributed sales, indicating a long-tail pattern. This suggests that the business should prioritize its top-performing products by maintaining sufficient inventory, ensuring product availability, and investing in targeted marketing strategies. At the same time, lower-performing products should be reviewed to identify opportunities for improvement, such as promotions, discounts, or product bundling. Overall, the analysis helps identify the products that have the greatest impact on revenue and supports more effective inventory and sales management.

## Objectives 
- Track overall sales performance using key metrics (KPIs)
- Identify top-performing products and categories
- Analyze sales distribution across regions
- Detect trends and seasonality in sales over time
- Apply the Pareto principle (80/20 rule) to understand revenue concentration
## Features 
## KPI (Key Metrics) 
- Total Sales
- Total Orders
- Average Sales
## Visualizations
- Sales by Category
- Sales by Region
- Sales Over Time
- Top 10 Products
## Interactive Filters
- Region Filter
- Date Range Filter
## Advanced Analytics 
- Customer Segment Analysis
- Sales Heatmap (Month vs Category)
- Monthly Sales Trend
- Pareto Analysis (80/20 rule)
## Tools
- Python
- Pandas
- Plotly
- Streamlit
## Dataset
The dataset used is the SuperStore Sales Dataset, which contains:
- Orders
- Products
- Customers
- Sales data
## Key Business Insights
- A small percentage of products contributes to the majority of total sales(Pareto principle)
- Sales performance varies significantly across regions, indicating potential market opportunities
- Certain product categories consistently outperform others
- Sales trends show seasonal patterns that can guide inventory and marketing startegies
- Customer segments contribute differently to revenue, highlighting target market opportunities
## Live Dashboard 
https://superstore-dashboard-mpsbd8hsa9yono4muxtbrw.streamlit.app/
## Impact 
This dashboard provides a clear and interactive way to:
- Support decision-making for sales and marketing teams
- Identify high-value products and regions
- Improve strategic planing based on data insights
## What I learned
- Building end-to-end data projects (from raw data to dashboard)
- Designing interactive dashboards for business users
- Applying real-world data analysis techniques
- Communicating insights effectively through visualization
## Contact 
Feel free to contact ikamali860@gmail.com for feedback or collaboration opportunities 
