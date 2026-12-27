

# 🚕 NYC Taxi Trips – Exploratory Data Analysis

## 📌 Project Overview

This project explores New York City taxi trip data using Python, Pandas, NumPy and Matplotlib to identify patterns in customer demand, revenue, tipping behavior and operational performance.

The project follows a structured, step-by-step approach to exploratory data analysis (EDA), progressing from data inspection to intermediate statistical analysis, feature engineering, visualization and business reporting.

The primary goal is to strengthen practical data analysis skills while solving realistic business problems.

---

## 🎯 Business Objectives

The analysis aims to answer five key business questions:

1. When is taxi demand highest throughout the day and week?
2. Which boroughs and pickup zones generate the most trips and revenue?
3. How do distance, payment method, time of day and taxi type relate to tipping behavior?
4. How do Yellow and Green taxis differ in trip volume, fares and customer behavior?
5. Which unusual trips require further operational investigation?

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming and data analysis |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical and statistical operations |
| Matplotlib | Data visualization and dashboard creation |
| Jupyter Notebook | Interactive analysis and documentation |
| Excel | Business reporting and data export |

---

## 📂 Dataset Information

| Attribute | Description |
|-----------|-------------|
| Dataset | NYC Taxi Trips |
| File Name | `nyc_taxi_trips_1000_clean.csv` |
| Records | 1,000 taxi trips |
| Time Period | March 2019 |
| File Format | CSV |
| Dataset Type | Structured data |
| Industry | Transportation |

The dataset contains information about taxi trips, including:

- Trip identification
- Pickup and drop-off dates and times
- Pickup and drop-off locations
- Taxi types
- Trip distance and duration
- Fare amounts
- Tip amounts
- Payment methods

---

## 📚 Project Roadmap

### Phase 1 – Data Loading and Exploration

- Load the dataset into a Pandas DataFrame.
- Examine dataset dimensions and structure.
- Identify numerical and categorical columns.
- Generate descriptive statistics.
- Explore unique values and frequency distributions.
- Evaluate memory usage.

**Key Concepts**

`read_csv()` · `head()` · `tail()` · `sample()` · `shape` · `dtypes` · `info()` · `describe()` · `value_counts()` · `nunique()`

### Phase 2 – Data Quality and Data Types

- Identify missing values and duplicate records.
- Validate numerical values.
- Convert datetime columns.
- Optimize categorical data types.
- Verify data consistency and accuracy.

**Key Concepts**

`isna()` · `duplicated()` · `drop_duplicates()` · `astype()` · `to_datetime()` · `fillna()` · `replace()` · `copy()`

### Phase 3 – Data Selection and Filtering

- Select specific rows and columns.
- Apply single and multiple filtering conditions.
- Perform conditional data extraction.
- Identify top-performing and bottom-performing trips.
- Apply string-based filtering.

**Key Concepts**

`loc[]` · `iloc[]` · `query()` · `isin()` · `between()` · `str.contains()` · `nlargest()` · `nsmallest()`

### Phase 4 – NumPy and Statistical Analysis

- Convert Pandas columns into NumPy arrays.
- Perform vectorized mathematical operations.
- Calculate statistical measures.
- Apply conditional transformations.
- Analyze correlations and percentiles.
- Practice broadcasting and array operations.

**Key Concepts**

`np.array()` · `np.mean()` · `np.median()` · `np.std()` · `np.percentile()` · `np.where()` · `np.select()` · `np.clip()` · `np.corrcoef()`

### Phase 5 – Feature Engineering

- Create calculated columns.
- Extract datetime components.
- Categorize trips based on business conditions.
- Calculate additional performance metrics.
- Transform numerical and categorical variables.

**Key Concepts**

`assign()` · `apply()` · `map()` · `lambda` · `pd.cut()` · `pd.qcut()` · `.dt` · `.str`

### Phase 6 – Grouping and Aggregation

- Analyze revenue by borough and taxi type.
- Calculate trip counts and revenue contributions.
- Compare average fares and tipping behavior.
- Perform multi-column aggregations.
- Rank business performance.
- Create summary and pivot tables.

**Key Concepts**

`groupby()` · `agg()` · `transform()` · `filter()` · `rank()` · `pivot_table()` · `crosstab()` · `unstack()`

### Phase 7 – Time Series Analysis

- Analyze daily and weekly demand.
- Calculate moving averages.
- Measure revenue growth and percentage changes.
- Identify peak operating hours.
- Calculate cumulative revenue.

**Key Concepts**

`resample()` · `rolling()` · `shift()` · `diff()` · `pct_change()` · `cumsum()` · `date_range()`

### Phase 8 – Data Combining and Reshaping

- Combine multiple DataFrames.
- Perform different types of joins.
- Compare actual revenue against business targets.
- Reshape data for reporting and visualization.
- Validate merged datasets.

**Key Concepts**

`merge()` · `join()` · `concat()` · `melt()` · `pivot()` · `stack()` · `unstack()`

### Phase 9 – Data Visualization and Dashboard

- Visualize revenue and demand trends.
- Analyze fare distributions.
- Examine relationships between numerical variables.
- Compare taxi performance across boroughs.
- Build a business performance dashboard.

**Chart Types**

- Bar Charts
- Line Charts
- Histograms
- Scatter Plots
- Box Plots
- Heatmaps
- Dual-Axis Charts
- KPI Dashboard

### Phase 10 – Final Analysis and Business Reporting

- Identify unusual trips and potential outliers.
- Summarize key business findings.
- Export analytical results.
- Present actionable business recommendations.
- Document data limitations.

---

## 📊 Key Performance Indicators (KPIs)

The following business metrics will be calculated throughout the project:

| KPI | Description |
|-----|-------------|
| Total Trips | Total number of taxi trips |
| Total Revenue | Total revenue generated |
| Average Fare | Average fare per trip |
| Average Trip Distance | Average distance traveled |
| Average Trip Duration | Average journey duration |
| Average Tip Percentage | Average recorded tipping percentage |
| Revenue per Mile | Revenue generated per mile |
| Revenue Share | Percentage contribution to total revenue |
| Average Speed | Distance traveled per hour |
| Daily Revenue Growth | Percentage change in daily revenue |
| 7-Day Moving Average | Average demand over seven days |

---

## 🧠 Learning Objectives

This project focuses on developing intermediate-level skills in:

- Exploratory Data Analysis (EDA)
- Data quality assessment
- Data manipulation and transformation
- Boolean indexing and filtering
- Vectorized operations
- Statistical analysis
- Feature engineering
- Grouping and aggregation
- Time series analysis
- Data merging and reshaping
- Outlier detection
- Data visualization
- Business intelligence and reporting
- Analytical problem-solving

---

## 📝 Learning Methodology

Each exercise follows a consistent structure:

1. **Business Requirement** – Define the problem.
2. **Objective** – Understand the purpose of the analysis.
3. **Implementation** – Write clean and readable Python code.
4. **Explanation** – Understand how and why the solution works.
5. **Output** – Examine and validate the results.
6. **Important Notes** – Review methods and common mistakes.
7. **Interview Preparation** – Review technical definitions and concepts.
8. **Business Finding** – Interpret the result from a business perspective.

The project emphasizes vectorized Pandas and NumPy operations and minimizes unnecessary row-by-row loops.

---




---


## 📈 Expected Deliverables

| Deliverable | Description |
|-------------|-------------|
| `taxi_eda.ipynb` | Documented exploratory data analysis |
| `trips_features.csv` | Dataset with engineered features |
| `flagged_trips.csv` | Unusual trips requiring investigation |
| `taxi_summary.xlsx` | Business summary tables |
| `Taxi_dashboard.png` | Business performance dashboard |
| `README.md` | Project documentation |

---

## ⚠️ Dataset Limitations

- The dataset contains 1,000 taxi trips from a single month.
- Cash tips are not recorded.
- Airport and outer-borough trips have limited sample sizes.
- Findings may not represent the entire NYC taxi industry.
- Correlation does not establish causation.

---

## 🚀 Project Progress

- [ ] Phase 1 – Data Loading and Exploration
- [ ] Phase 2 – Data Quality and Data Types
- [ ] Phase 3 – Data Selection and Filtering
- [ ] Phase 4 – NumPy and Statistical Analysis
- [ ] Phase 5 – Feature Engineering
- [ ] Phase 6 – Grouping and Aggregation
- [ ] Phase 7 – Time Series Analysis
- [ ] Phase 8 – Data Combining and Reshaping
- [ ] Phase 9 – Data Visualization and Dashboard
- [ ] Phase 10 – Final Analysis and Business Reporting

---

