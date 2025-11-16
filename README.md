# Week 2 – Exploratory Data Analysis (EDA) & Insights Generation

## Project Overview
This project is part of **NSP Nexus – Data Science Internship (Week 2)**.  
The goal is to perform **Exploratory Data Analysis (EDA)** on a real-world dataset, clean it, visualize patterns, and extract meaningful insights using Python.  
EDA helps to understand relationships, detect patterns, and summarize key trends in the data before applying any machine learning techniques.

## Objectives
- Clean and preprocess real-world data using Python  
- Handle missing values, duplicates, and inconsistent data  
- Perform descriptive and exploratory data analysis  
- Visualize data using Matplotlib and Seaborn  
- Derive actionable insights and summarize findings  
- Compare manual EDA with automated EDA reports using Pandas Profiling or Sweetviz  

## Dataset Description
The dataset used is **“Students Performance in Exams”** from Kaggle: [Students Performance Dataset](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams)

### Key Features:
- **gender** – Male or Female  
- **parental level of education** – Highest education level of the parent  
- **lunch** – Standard or free/reduced lunch  
- **test preparation course** – Completed or not completed  
- **math score, reading score, writing score** – Exam performance scores  

> The dataset contains 1000 rows and 7 columns.

## Tools & Technologies Used
- **Language:** Python  
- **Libraries:**  
  - Pandas → Data manipulation & cleaning  
  - NumPy → Statistical calculations  
  - Matplotlib → Basic plotting  
  - Seaborn → Advanced visualizations  
  - YData Profiling / Sweetviz → Automated EDA  
- **Platform:** Google Colab / Jupyter Notebook  
- **Version Control:** GitHub  

## Steps Performed

### 1. Data Cleaning
- Checked for missing values, duplicates, and inconsistencies  
- Renamed columns for clarity  
- Encoded categorical variables using `LabelEncoder`  
- Removed or imputed missing entries  

### 2. Exploratory Analysis
- Computed descriptive statistics using `.describe()`  
- Used `groupby()` and `pivot_table()` to summarize trends  
- Analyzed correlations between scores  

### 3. Data Visualization
Created 6+ plots for clear pattern visualization:
- Histogram – distribution of math scores  
- Bar chart – average scores by gender  
- Box plot – reading score vs lunch type  
- Scatter plot – math vs writing relationship  
- Heatmap – correlation among scores  
- Pairplot – multi-feature visualization  

### 4. Insights Generation
Extracted meaningful insights from both visual and numerical analysis.

## Key Insights
1. **Gender Impact:** Female students performed better in reading and writing, while males slightly outperformed in math.  
2. **Lunch Type:** Students with standard lunch consistently scored higher than those with free/reduced lunch.  
3. **Test Preparation:** Completing a test prep course increased scores by 8–12 points across all subjects.  
4. **Parental Education:** Students whose parents had higher education levels performed better overall.  
5. **Correlations:** Reading and writing scores show strong positive correlation (r ≈ 0.95).

## Optional Bonus – Automated EDA
Used **Pandas Profiling** (YData Profiling) to generate an interactive EDA report.  
The automated analysis confirmed similar trends found in manual EDA, validating that data cleanliness and relationships were correctly identified.

```python
from ydata_profiling import ProfileReport
profile = ProfileReport(df, title="Student Performance Report", explorative=True)
profile.to_notebook_iframe()
