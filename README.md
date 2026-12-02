# Fitness & Lifestyle Data Analysis Dashboard (Power BI)

## 📌 Project Overview
An interactive Power BI dashboard analyzing a fitness and lifestyle dataset of **2,000 individuals** (`970` Males and `1,030` Females, with an average age of `49.11` years). The project explores key relationships between demographics, physical activity, nutrition quality, smoking habits, and overall fitness status.

## 📊 Key Insights
- **Fitness Distribution by Gender:** Males show a higher proportion of being fit (`458` Fit vs. `512` Not Fit) compared to females (`341` Fit vs. `689` Not Fit).
- **Activity Index Across Age Groups:** Grouping ages into 10-year bins (`age bins`) with a trend line shows that the average activity index remains fairly stable around **3.0** across age groups (ranging from `2.88` to `3.13`).
- **Nutrition Quality & Smoking:** Average nutrition quality stays consistent around **5.0** across both genders regardless of smoking status (`5.08` vs. `5.04` for males; `4.99` vs. `5.04` for females).

## 🛠️ Tools & Techniques Used
- **Power BI Desktop:** Interactive dashboard design, Slicers, KPI Cards, Clustered Column Charts, and Trend Lines.
- **DAX (Data Analysis Expressions):** Custom measures (`Sample size`, `Number of Male`, `Number of Female`, `Average of Age`).
- **Data Grouping (Binning):** Created 10-year age bins (`age (bins)`) to reduce noise and visualize clear age trends.
- **Data Cleaning:** Pre-cleaned dataset (`fitness_dataset_cleaned`) prepared for accurate aggregation (`Average` vs. `Count`).

## 📁 Repository Contents
- `fitness_dataset.pbix` — The complete Power BI report file.
- `fitness_dataset_cleaned.csv` — The cleaned dataset used in the analysis.
- `dashboard_preview.png` — Screenshot of the final interactive dashboard.
