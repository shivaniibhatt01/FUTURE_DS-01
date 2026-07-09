import zipfile
import os

pbix_path = 'task1 (2).pbix'
if os.path.exists(pbix_path):
    try:
        with zipfile.ZipFile(pbix_path, 'r') as z:
            print("Files inside PBIX:", z.namelist()[:10])
    except Exception as e:
        print("Error reading zip:", e)
else:
    print("File not found")
    readme_content = """# Facebook Ads & Student Feedback Analytics Dashboard

## 📊 Project Overview
An interactive, data-driven **Power BI Dashboard** designed to analyze, optimize, and visualize digital marketing performance (Facebook Ad Campaigns) alongside student enrollment and course feedback datasets. This project transforms fragmented marketing metrics and qualitative feedback into actionable operational insights, helping stakeholders maximize advertising ROI and improve course content quality.

---

## 🚀 Key Features & Highlights
- **Comprehensive Campaign Tracking:** Monitored key digital marketing indicators including Click-Through Rate (CTR), Cost Per Click (CPC), Cost Per Mille (CPM), and overall Conversion Rates.
- **Feedback & Sentiment Analysis:** Aggregated student satisfaction scores and survey responses to identify performance bottlenecks across various courses.
- **Proprietary "Success Score" Metric:** Developed a comprehensive, composite DAX measure that weights both marketing efficiency (conversions) and post-enrollment satisfaction (feedback score) to grade campaign quality.
- **Advanced Data Engineering:** Built clean, robust data models within Power Query by handling null values, standardizing mixed data types, and setting up relationships between disparate marketing and academic tables.

---

## 🛠️ Tech Stack & Tools
* **BI Platform:** Power BI Desktop
* **Data Transformation:** Power Query (M Formula Language)
* **Analytical Calculations:** DAX (Data Analysis Expressions)
* **Data Sources:** Facebook Ads Manager Export, Student Feedback Survey CSVs

---

## 📐 Data Modeling & Architecture
The dashboard relies on a clean **Star Schema** designed for optimal performance and filter propagation:
- **Fact Tables:**
  - `Fact_Facebook_Ads`: Core campaign performance metrics (Impressions, Clicks, Spend, Conversions).
  - `Fact_Student_Feedback`: Course ratings, text sentiment flags, and satisfaction grades.
- **Dimension Tables:**
  - `Dim_Courses`: Course metadata, categories, and duration details.
  - `Dim_Calendar`: Dedicated date table supporting time intelligence operations (MoM, YoY growth).
  - `Dim_Campaigns`: Marketing initiative details, target demographics, and regional tracking.

---
Cost Per Conversion = DIVIDE([Total Spend], [Total Conversions], 0)
CTR (%) = DIVIDE([Total Clicks], [Total Impressions], 0) * 100
Power Query Transformation Steps
To ensure high data integrity, the following data cleaning pipelines were established:

Type Standardization: Standardized raw ad-spend currency fields, dates, and alphanumeric course IDs.

Missing Value Imputation: Replaced blank feedback comments with "No Feedback Provided" and unrecorded spend values with 0.

Column Splitting & Extraction: Extracted target audience regions and platform types from unstructured campaign text strings.

Data Filtering: Excised test or corrupted internal campaign entries to maintain historical accuracy.

📋 Dashboard Pages & Layout
Executive Summary Dashboard: High-level KPIs showcasing Total Spend, Total Enrollments, Overall CAC, and average Student Satisfaction via visual cards, gauge charts, and historical trend lines.

Campaign Deep-Dive: Interactive matrix tables and scatter plots contrasting Campaign Budget vs. Actual Conversions, allowing stakeholders to identify high-performing ad sets instantly.
Feedback Analytics: Slicers grouped by course type, highlighting negative/positive feedback distributions using grouped bar charts and sentiment filters

## 🧪 Advanced DAX Measures (Examples)

### 1. Composite Success Score
