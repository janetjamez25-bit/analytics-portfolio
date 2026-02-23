# How to Add Your Own Data & Projects

## Quick Guide for Customizing Your Portfolio

### 📊 Adding Your Own Data to Charts

#### Step 1: Locate the Chart JavaScript File
Each project has its own chart file in the `js/` folder:
- `blockchain-charts.js` - Blockchain project charts
- Create similar files for other projects

#### Step 2: Update Chart Data
Open the JavaScript file and find the data arrays:

```javascript
// BEFORE (Sample Data)
data: [1250, 1580, 1820, 1650, 2100, 1950, 2300, 2180]

// AFTER (Your Real Data)
data: [your, actual, data, numbers, here]
```

#### Step 3: Update Labels
Change labels to match your data:

```javascript
// BEFORE
labels: ['Week 1', 'Week 2', 'Week 3']

// AFTER
labels: ['Jan 2024', 'Feb 2024', 'Mar 2024']
```

---

## 📁 Project Template Structure

When you have your dataset, follow this structure:

### 1. Data Preparation (Excel/SQL)
```
1. Import dataset
2. Clean data (remove duplicates, handle missing values)
3. Create summary statistics
4. Identify key metrics
5. Export for visualization
```

### 2. Analysis Framework

#### A) Blockchain Data
```
Metrics to analyze:
- Transaction volume over time
- Gas fees by time of day
- Wallet transaction frequency
- Network distribution
- Value transferred patterns

Tools: SQL for data extraction, Python for analysis
```

#### B) Sales & Customer Data
```
Metrics to analyze:
- Revenue trends
- Customer segmentation (RFM)
- Purchase frequency
- Product performance
- Customer lifetime value

Tools: Excel for initial analysis, Power BI for dashboards
```

#### C) Financial Data
```
Metrics to analyze:
- Revenue and profit margins
- Cost analysis
- Portfolio performance
- Risk metrics
- Forecast models

Tools: Excel for calculations, SQL for queries
```

#### D) Healthcare Data
```
Metrics to analyze:
- Patient outcomes
- Readmission rates
- Treatment effectiveness
- Operational efficiency
- Resource utilization

Tools: Python for statistical analysis, Tableau for viz
```

---

## 🔧 Step-by-Step: Adding a New Project

### Step 1: Prepare Your Analysis
1. Load your dataset
2. Perform exploratory data analysis
3. Calculate key metrics
4. Create visualizations
5. Write insights and recommendations

### Step 2: Create Project Page
1. Copy an existing project HTML file
2. Rename it (e.g., `sales-analysis.html`)
3. Update the content sections
4. Modify the gradient class in CSS

### Step 3: Add Charts
1. Create new JavaScript file (e.g., `sales-charts.js`)
2. Copy chart structure from existing files
3. Replace with your data
4. Link in HTML: `<script src="../js/sales-charts.js"></script>`

### Step 4: Update Main Page
In `index.html`, add your project card:

```html
<div class="project-card">
    <div class="project-icon sales-icon">
        <i class="fas fa-shopping-cart"></i>
    </div>
    <h3>Your Project Title</h3>
    <p class="project-description">
        Brief description of your analysis
    </p>
    <div class="project-tools">
        <span class="tool-tag">SQL</span>
        <span class="tool-tag">Python</span>
    </div>
    <a href="projects/your-project.html" class="btn btn-project">View Analysis</a>
</div>
```

---

## 📊 Sample SQL Queries for Your Data

### Blockchain Analysis
```sql
-- Transaction volume by day
SELECT 
    DATE(timestamp) as date,
    COUNT(*) as transaction_count,
    SUM(value) as total_value,
    AVG(gas_fee) as avg_gas_fee
FROM transactions
GROUP BY DATE(timestamp)
ORDER BY date;

-- Wallet activity analysis
SELECT 
    wallet_address,
    COUNT(*) as tx_count,
    AVG(transaction_value) as avg_value,
    MAX(timestamp) as last_active
FROM transactions
GROUP BY wallet_address
HAVING COUNT(*) > 10;
```

### Sales Analysis
```sql
-- Monthly revenue trend
SELECT 
    DATE_TRUNC('month', order_date) as month,
    SUM(total_amount) as revenue,
    COUNT(DISTINCT customer_id) as unique_customers,
    COUNT(*) as order_count
FROM sales
GROUP BY month
ORDER BY month;

-- Customer RFM segmentation
SELECT 
    customer_id,
    MAX(order_date) as last_order,
    COUNT(*) as frequency,
    SUM(total_amount) as monetary
FROM sales
GROUP BY customer_id;
```

### Financial Analysis
```sql
-- Profitability analysis
SELECT 
    category,
    SUM(revenue) as total_revenue,
    SUM(cost) as total_cost,
    SUM(revenue - cost) as profit,
    ROUND((SUM(revenue - cost) / SUM(revenue)) * 100, 2) as margin_pct
FROM financial_data
GROUP BY category;
```

---

## 🐍 Sample Python Code for Your Analysis

### Data Loading and Cleaning
```python
import pandas as pd
import numpy as np

# Load your data
df = pd.read_csv('your_dataset.csv')

# Basic cleaning
df = df.drop_duplicates()
df = df.dropna(subset=['important_column'])
df['date'] = pd.to_datetime(df['date'])

# Summary statistics
print(df.describe())
print(df.info())
```

### Visualization
```python
import matplotlib.pyplot as plt
import seaborn as sns

# Time series plot
plt.figure(figsize=(12, 6))
df.groupby('date')['value'].sum().plot()
plt.title('Value Over Time')
plt.xlabel('Date')
plt.ylabel('Total Value')
plt.show()

# Distribution plot
plt.figure(figsize=(10, 6))
sns.histplot(df['value'], bins=30)
plt.title('Value Distribution')
plt.show()
```

### Statistical Analysis
```python
from scipy import stats

# Correlation analysis
correlation = df[['metric1', 'metric2', 'metric3']].corr()
print(correlation)

# Trend analysis
from sklearn.linear_model import LinearRegression

X = df[['date_numeric']].values
y = df['value'].values
model = LinearRegression()
model.fit(X, y)

print(f"Trend coefficient: {model.coef_[0]}")
```

---

## 📈 Excel Formulas for Common Analyses

### Statistical Measures
```excel
Average: =AVERAGE(A2:A100)
Median: =MEDIAN(A2:A100)
Standard Deviation: =STDEV.S(A2:A100)
Correlation: =CORREL(A2:A100, B2:B100)
```

### Business Metrics
```excel
Growth Rate: =(B2-A2)/A2*100
Moving Average: =AVERAGE(A2:A8)
Year-over-Year: =(B2-B14)/B14*100
Cumulative Sum: =SUM($A$2:A2)
```

### Conditional Analysis
```excel
SUMIF: =SUMIF(Category_Range, "Electronics", Sales_Range)
COUNTIF: =COUNTIF(Status_Range, "Active")
AVERAGEIF: =AVERAGEIF(Region_Range, "North", Revenue_Range)
```

---

## 🎨 Customization Tips

### Changing Colors
Edit `css/style.css` and modify the `:root` variables:

```css
:root {
    --primary-color: #your-color;
    --secondary-color: #your-color;
}
```

### Adding New Sections
Copy an existing section structure:

```html
<section class="your-section">
    <div class="container">
        <h2 class="section-title">Your Title</h2>
        <!-- Your content -->
    </div>
</section>
```

### Updating Skills
In `index.html`, find the skills section and update:

```html
<div class="skill-item">
    <div class="skill-info">
        <span>Your Skill</span>
        <span>85%</span>
    </div>
    <div class="skill-bar">
        <div class="skill-progress" style="width: 85%"></div>
    </div>
</div>
```

---

## ✅ Checklist Before Sharing

- [ ] All personal information updated
- [ ] Charts display correctly
- [ ] All links work properly
- [ ] Mobile-responsive (test on phone)
- [ ] No placeholder text remaining
- [ ] Contact information is accurate
- [ ] Projects reflect your actual work
- [ ] Grammar and spelling checked
- [ ] Tested in multiple browsers

---

## 🆘 Common Issues & Solutions

### Charts Not Loading
**Problem:** Charts appear blank  
**Solution:** Check internet connection (Chart.js needs CDN access)

### Broken Links
**Problem:** Project links don't work  
**Solution:** Verify file paths are correct (use relative paths)

### Layout Issues
**Problem:** Content looks misaligned  
**Solution:** Check that all HTML tags are closed properly

### Mobile Display Problems
**Problem:** Doesn't look good on phone  
**Solution:** Clear browser cache and test in multiple browsers

---

## 📚 Resources for Learning More

### SQL
- Mode Analytics SQL Tutorial
- SQLZoo
- LeetCode SQL problems

### Python
- Kaggle Learn
- Real Python tutorials
- DataCamp courses

### Visualization
- Tableau Public Gallery
- Power BI Community
- Chart.js documentation

---

**Remember:** Start with one complete project using real data, then add more as you complete analyses. Quality over quantity!

Good luck with your data analysis journey! 🚀