🚜 Agribusiness Data Intelligence: Agricultural Commodity Price Analysis
A four-week Python Data Science project exploring agricultural market-price data through data preprocessing, exploratory analysis, visualization, machine-learning-based price estimation, KPI evaluation, and strategic recommendations.

📌 Project Overview
This project uses the daily_price.csv dataset to understand reported agricultural commodity prices across Indian states, districts, and markets. It follows four stages of a typical data analytics workflow:
Week	Topic	Main focus
🧹 Week 1	Data Pre-processing, Exploration & Cleaning	Inspecting data quality, standardizing fields, validating price ranges, and flagging outliers
📊 Week 2	Data Visualization & Reporting	Comparing commodities and states, understanding price distributions, and creating interactive visualizations
🤖 Week 3	Predictive Analysis	Estimating modal prices from market and commodity attributes using Random Forest Regression
🎯 Week 4	Performance Evaluation & Strategic Recommendations	Calculating KPIs, comparing markets against commodity benchmarks, examining price spreads, and generating recommendations


Project title: Agribusiness Data Intelligence – Agricultural Commodity Price Analysis and Performance Evaluation
🧭 Four-Week Roadmap
- 🧹 Week 1: Prepare and clean the agricultural market-price data.
- 📊 Week 2: Explore price patterns through charts, tables, and interactive visuals.
- 🤖 Week 3: Build and evaluate a machine-learning model for modal-price estimation.
- 🎯 Week 4: Evaluate KPIs, compare market benchmarks, and develop recommendations.
🗂️ Dataset
File: daily_price.csv

The supplied dataset contains 5,557 records and 9 columns.
Column	Description
State	State associated with the reported market
District	District associated with the market
Market	Agricultural market name
Commodity	Agricultural commodity
Variety	Commodity variety
Grade	Reported quality grade
Min Price	Reported minimum price
Max Price	Reported maximum price
Modal Price	Reported modal price


🗂️ Dataset coverage
The file includes:
- 23 states
- 245 districts
- 531 markets
- 186 commodities
- 293 varieties
- 4 grades
Data limitation: The CSV does not contain a date/timestamp, arrivals or sales quantity, production volume, cultivated area, operating costs, revenue, or profit. The price currency and quantity unit are not specified in the file. For that reason, this project refers to values as dataset price units and does not assume a unit such as ₹/quintal. The absence of a date field also means that true historical trend, seasonal analysis, and future time-series forecasting cannot be performed from this file alone.

🛠️ Tech Stack
- 🐍 Python – programming language
- 🐼 Pandas – data loading, cleaning, grouping, and tabular analysis
- 🔢 NumPy – numerical calculations
- 📊 Matplotlib – static charts
- 🌊 Seaborn – statistical visualizations
- 📉 Plotly Express – interactive visualization
- 🤖 Scikit-learn – preprocessing, Random Forest Regression, baseline model, and evaluation metrics
- 📓 Jupyter Notebook / Google Colab – development environment
📁 Repository Structure
Keep the notebooks and dataset in the project root, or update the file paths in the notebooks to match your chosen folder layout.
Agribusiness-Data-Intelligence/
│
├── daily_price.csv
│
├── Data_pre_processing_(Week_1).ipynb
├── Data_Visualization_(Week_2).ipynb
├── Prediction_analysis_(Week_3).ipynb
├── Performance_evaluation_and_strategic_recommendation_(Week_4).ipynb
│
├── outputs/
│   ├── week1/
│   │   ├── records_for_quality_review.csv
│   │   ├── cleaned_daily_price.csv
│   │   └── data_quality_report.csv
│   │
│   ├── week2/
│   │   ├── top_commodities_by_records.png
│   │   ├── average_modal_price_by_commodity.png
│   │   ├── state_average_modal_price.png
│   │   ├── modal_price_distribution.png
│   │   ├── price_range_boxplot.png
│   │   ├── price_correlation_heatmap.png
│   │   ├── interactive_commodity_prices.html
│   │   ├── commodity_price_summary.csv
│   │   └── state_price_summary.csv
│   │
│   ├── week3/
│   │   ├── model_evaluation.csv
│   │   ├── actual_vs_estimated.csv
│   │   └── actual_vs_estimated.png
│   │
│   └── week4/
│       ├── overall_kpis.csv
│       ├── market_kpis.csv
│       ├── market_vs_commodity_benchmark.csv
│       ├── commodity_price_spread.csv
│       ├── market_benchmark_comparison.png
│       ├── strategic_recommendations.csv
│       ├── final_kpi_dashboard.png
│       └── project_summary.txt
│
└── README.md
The output files are created when the corresponding notebook cells are run. The folder structure above is a recommended layout based on the paths used in the notebooks.
⚙️ Installation
Install the required libraries:
pip install pandas numpy matplotlib seaborn plotly scikit-learn jupyter
For Google Colab, upload daily_price.csv to the session or mount Google Drive and update the input path accordingly.
▶️ How to Run
1. Clone or download this repository.
2. Place daily_price.csv in the location expected by the notebooks.
3. Open the notebooks in Jupyter Notebook or Google Colab.
4. Run the notebooks in the following order:
   - Data_pre_processing_(Week_1).ipynb
   - Data_Visualization_(Week_2).ipynb
   - Prediction_analysis_(Week_3).ipynb
   - Performance_evaluation_and_strategic_recommendation_(Week_4).ipynb
5. Review the generated charts, CSV summaries, model metrics, and recommendation outputs in the outputs/ directory.
Path note: The uploaded notebooks use /content/daily_price.csv, which is a Google Colab path. In a local Jupyter environment, change that path to daily_price.csv (or the correct relative/absolute path). Some notebooks create their output directories automatically when run.
📚 Weekly Work
🧹 Week 1 – Data Pre-processing, Exploration & Cleaning
🎯 Objective
To understand the structure of the agricultural market-price dataset, assess data quality, standardize fields, validate reported price values, and prepare a cleaned dataset for subsequent analysis.
🔧 Work Performed
- 📥 Loaded the CSV using Pandas.
- 🔎 Inspected the shape, column names, data types, first records, and descriptive statistics.
- 🧾 Checked missing values and exact duplicate rows.
- ✍️ Standardized column names to lowercase snake_case.
- 🧹 Trimmed whitespace from categorical fields.
- 🔢 Converted Min Price, Max Price, and Modal Price to numeric fields.
- Checked for invalid relationships:
  - Minimum price greater than maximum price
  - Modal price below minimum price
  - Modal price above maximum price
  - Zero or negative price values
- Removed records that violated the cleaning rules.
- 📐 Used the Interquartile Range (IQR) method to flag potential outliers in the three price columns.
- 💾 Exported a cleaned dataset and data-quality report.
📋 Week 1 Findings
Check	Result
Original records	5,557
Missing values	0
Exact duplicate rows	0
Minimum price greater than maximum	0
Modal price below minimum	0
Modal price above maximum	3
Rows containing any zero price	4
Rows containing any negative price	0
Cleaned records after stated rules	5,554
Records excluded	3


The IQR procedure flagged potential outliers for review:
Price field	Outlier flags
Minimum Price	274
Maximum Price	309
Modal Price	292


Outlier flags were retained as indicators rather than automatically deleting these records. A high price may be a valid observation for a particular commodity, variety, grade, or market.
📦 Week 1 Outputs
- cleaned_daily_price.csv
- records_for_quality_review.csv
- data_quality_report.csv
📊 Week 2 – Data Visualization & Reporting
🎯 Objective
To communicate patterns in the agricultural market-price records through charts, summary tables, and an interactive visualization.
📈 Visualizations Created
1. Top 10 commodities by number of records – compares how frequently each commodity appears in the supplied dataset.
2. Average modal price for frequently reported commodities – compares the average modal price among the ten most frequently represented commodities.
3. State average modal price – compares average modal prices for states with at least 30 records.
4. Modal price distribution – uses a histogram and KDE curve to show the distribution of reported modal prices.
5. Minimum, modal, and maximum price boxplot – compares the distributions of the three reported price fields.
6. Price correlation heatmap – examines correlations between minimum, maximum, and modal price.
7. Interactive Plotly bar chart – allows users to inspect average modal prices for frequently reported commodities.
🔍 Main Observations
- Potato is the most frequently represented commodity in the supplied dataset, with 286 records.
- Uttar Pradesh is the most frequently represented state, with 1,944 records.
- The average modal price in the complete dataset is approximately 4,417.50 dataset price units.
- The median modal price is 3,000 dataset price units.
- The reported minimum, modal, and maximum prices show a wide range of values across records.
These are descriptive observations about the supplied file. Record frequency does not represent production volume, demand, or market share.
📦 Week 2 Outputs
- 🖼️ PNG charts saved under outputs/week2/
- 🖱️ interactive_commodity_prices.html
- commodity_price_summary.csv
- state_price_summary.csv
🤖 Week 3 – Predictive Analysis & Price Estimation
🎯 Objective
To develop and evaluate a supervised learning model that estimates a record's modal price from its available market and commodity attributes.
🧠 Modelling Approach
- Target variable: Modal Price
- Categorical features: State, District, Market, Commodity, Variety, and Grade
- Training/testing split: 80% training and 20% testing
- Preprocessing: SimpleImputer with most-frequent strategy and OneHotEncoder with unknown-category handling
- Model: RandomForestRegressor
- Model settings: 250 estimators, random_state=42, min_samples_leaf=2
- Baseline: DummyRegressor using the median strategy
📏 Evaluation Metrics
- MAE (Mean Absolute Error): average absolute difference between actual and estimated modal prices.
- RMSE (Root Mean Squared Error): error metric that penalizes larger errors more strongly.
- R² Score: indicates how much variation in the target is explained by the estimator relative to a mean-based reference.
- MAPE (Mean Absolute Percentage Error): percentage error, calculated only for non-zero actual values in the notebook.
📊 Model Results
Model	MAE	RMSE	R²	MAPE (non-zero actuals)
Median baseline	2,326.38	4,048.72	-0.088	691.74%
Random Forest price estimator	997.95	1,977.67	0.740	337.74%


On the notebook's random holdout split, the Random Forest estimator performed better than the median baseline on these metrics. However, the MAPE remains high, and further validation on independent/new data is necessary before practical use.
⚠️ Important Forecasting Limitation
The dataset has no date or timestamp column. Therefore, the implemented Random Forest model is a cross-sectional modal-price estimator, not a future-date forecasting model. The notebook's example prediction for a market/commodity feature combination is an estimate based on the learned relationships in the supplied records; it is not a prediction for a future day or month.

A genuine time-series forecasting project would require repeated dated price observations for the same market and commodity, followed by chronological train/test validation.
📦 Week 3 Outputs
- 📏 model_evaluation.csv
- 📊 actual_vs_estimated.csv
- 🖼️ actual_vs_estimated.png
🎯 Week 4 – Performance Evaluation & Strategic Recommendations
🎯 Objective
To assess market-price performance using dataset-supported KPIs, compare market prices against same-commodity reference benchmarks, examine price spreads, and develop recommendations for further investigation.
📐 KPIs Calculated
KPI	Calculation / purpose
Number of records	Count of market-price records
Number of states	Unique state count
Number of districts	Unique district count
Number of markets	Unique market count
Number of commodities	Unique commodity count
Average modal price	Mean of Modal Price
Median modal price	Median of Modal Price
Average price spread	Mean of Max Price - Min Price
Market-level average and median	Summary by state, district, and market
Commodity benchmark difference	Market average modal price compared with same-commodity median
Price spread percentage	(Max Price - Min Price) / Modal Price × 100


📊 Overall KPI Results
KPI	Result
Records	5,557
States	23
Districts	245
Markets	531
Commodities	186
Average modal price	4,417.50
Median modal price	3,000.00
Average price spread	584.40


All price figures are in dataset price units because the CSV does not specify the currency/quantity unit.
🎯 Benchmark Method
The notebook calculates the median modal price for each commodity and compares it with the average modal price for each market–commodity group. Groups with fewer than three records are excluded from the benchmark comparison.

The notebook flags market averages at least 20% above or below the same-commodity median for further investigation. These flags do not prove that a market is more efficient, cheaper, more expensive in a comparable sense, or more profitable.
💡 Strategic Recommendations
- 🔍 Verify commodity, variety, grade, unit, and record comparability before acting on market price differences.
- 🏪 Investigate markets with prices substantially above or below the same-commodity median.
- 📉 Review commodities with large minimum-to-maximum price spreads.
- 📅 Add date and arrivals/traded quantity fields to support time-based market and supply analysis.
- 💰 Collect sales volume, purchase cost, transport cost, storage cost, and revenue data before calculating profitability.
- 🔄 Refresh data periodically and document actions taken following KPI reviews.
📦 Week 4 Outputs
- overall_kpis.csv
- market_kpis.csv
- market_vs_commodity_benchmark.csv
- commodity_price_spread.csv
- market_benchmark_comparison.png
- strategic_recommendations.csv
- final_kpi_dashboard.png
- project_summary.txt
💡 Key Learnings
Through this four-week project, I gained practical experience in:
- Loading and profiling real-world tabular data.
- Cleaning categorical and numerical fields with Pandas.
- Validating business rules and identifying potential data-quality issues.
- Applying IQR-based outlier detection.
- Selecting and creating suitable visualizations.
- Building reproducible preprocessing and machine-learning pipelines.
- Training and evaluating a Random Forest regression model.
- Interpreting MAE, RMSE, R², and MAPE.
- Calculating KPIs and designing internal benchmark comparisons.
- Converting analytical observations into practical recommendations.
- Identifying dataset limitations and the additional data needed for stronger analysis.
⚠️ Limitations & Future Scope
The current dataset is suitable for cross-sectional market-price analysis but has several limitations:
1. No date field: prevents historical trend analysis, seasonality analysis, and genuine time-series forecasting.
2. Unspecified price unit: currency and quantity basis should be confirmed from the original data source before external comparisons.
3. No quantity or arrivals data: prevents analysis of traded volume, supply, or demand.
4. No cost and revenue fields: prevents profitability, margin, or cost-efficiency calculations.
5. Model validation: the random holdout evaluation should be supplemented by grouped or time-based evaluation when suitable independent or dated data becomes available.
Future work can add dated market observations, arrivals quantity, weather data, commodity supply indicators, and business cost/revenue records. This would support more robust price forecasting, supply analysis, and operational performance evaluation.
✅ Conclusion
This four-week project demonstrates an end-to-end Python workflow for agricultural commodity market-price analysis. It begins with data preprocessing and quality checks, moves into exploratory visualization and reporting, develops a supervised modal-price estimation model, and concludes with KPI evaluation, internal market benchmarking, and strategic recommendation candidates.

The project highlights how Python-based analytics can organize market information and support evidence-based investigation. It also demonstrates the importance of aligning conclusions with the fields actually available in a dataset. With additional dated observations, quantity measures, and financial information, this foundation can be extended into a more complete agribusiness market-intelligence and forecasting system.
👤 Author
Bhargava Sood
B.Tech – Artificial Intelligence and Data Science
🙏 Acknowledgement
This project was completed as a four-week applied learning exercise using the supplied daily_price.csv dataset and Python data science libraries.
