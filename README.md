# Superstore- Streamlit Dashboard 
## Business Problem
Retail businesses need to monitor sales performance across regions, products, and customer segments in order to make data-driven decisions. This project aims to analyze data and build an interactive dashboard that helps stakeholders quickly identify trends, top-performing products, and areas of imporvement.
## Dashboard Preview 
### KPI Dashboard
<img src="Images/KPI.png" width="700">

### Sales by Category & Time
<img src="Images/Sales by category & time.png" width="700">

**Description:**
- Sales by Category chart analyzes the distribution across the three main product categories: Furniture, Office Supplies, and Technologies.
- Sales over time identify trends, fluctuations, and potential seasonal patterns.

**Key Insight:** 
For Sales by Category, Technology leads overall revenue sitting above 800k (roughly ~830k-840k), it outperforms the other two categories. Tighter competition between Furniture and Office Supplies, both sit in ~700k-740k band, with Furniture slightly ahead of Office Supplies. Furthermore, no single category dominates to the point of making others negligible, all three contribute substantial volume, so growth levers can work across the catalog while prioritizing higher-ticker Technology items. Therefore this is a relatively balanced mix.

The Sales Over Time chart reveals a highly volatile, event-driven revenue pattern rather than a smooth, steady trend. Because sales are plotted at a granular daily order level, the vast majority of activity clusters tightly between 0 and 5k, creating a dense baseline punctuated by sharp, isolated outliers. The most dramatic peak occurs early in the timeline, surging to roughly 28k, followed by secondary major spikes of around 18-19k in early 2017 and several 12-15k bursts scattered between 2016 and 2018. While these recurring high-value peaks suggest the presence of occasional bulk of orders, promotions, or seasonal surges, the high frequency of noise makes it difficult to determine whether the underlying baseline sales are actually growing or remaining flat over time.

### Sales by Region & Top 10 Products
<img src="Images/Sales by region & Top 10 products.png" width="700">

**Description:**
- Sales by Region chart examines the geographical distribution of sales across the four regions: West, East, Central, and South.
- Top 10 Products chart identifies the ten products generating the highest total sales.

**Key Insights:**
The **Sales by Region** chart reveals a clear geographical concentration, with the **West(31.4%)** and **East(29.6%)** regions acting as the primary revenue engines and collectively accounting **61%** of total sales. In contrast, the **Central(21.8%)** and **South(17.2%)** regions contribute significantly less, leaving a noticeable 14.2% gap between the top-performing West and lowest-performing South. This imbalance suggests that while the coastal markets are well-penetrated, there may be untapped growth opportunities or potential logistical and competitive barriers in the Central and South regions that warrant closer investigation.

The **Top 10 Products** chart is heavily skewed by a single standout performer: the **Canon imageCLASS 2200 Advanced Copier**, which leads the pack by a wide margin with sales surging past 60k. The remaining nine products—primarily high-ticket office equipment such as binding systems (GBC DocuBind models, Ibimaster), printers/copiers, a Cisco TelePresence videoconferencing unit, and HON task chairs—cluster much more tightly around the 15k to 25k range. This steep drop-off highlights a heavy reliance on one flagship technology item, making it important to protect stock and margins on the Canon copier while exploring ways to lift sales across the rest of the top-tier catalog.

### Sales by State 
<img src="Images/Sales by state.png" width="700">

### Sales by Customer Segment & Heatmap
<img src="Images/Sales by customer segment & heatmap.png" width="700">

### Monthly Sales Trend
<img src="Images/Monthly sales trend.png" width="700">

### Pareto Analysis (80/20 Rule)
<img src="Images/Pareto analysis.png" width="700">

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
# Advanced Analytics 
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
