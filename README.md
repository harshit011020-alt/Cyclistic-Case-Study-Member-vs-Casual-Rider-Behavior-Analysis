
# 🚴 Cyclistic Case Study: Member vs Casual Rider Behavior Analysis

## 📌 Project Overview

This project analyzes behavioral differences between **annual members** and **casual riders** of Cyclistic, a fictional bike-share company in Chicago.

The business objective was to answer:

> **How do annual members and casual riders use Cyclistic bikes differently?**

The ultimate goal is to provide data-driven recommendations to help convert casual riders into annual members.

This project follows the complete data analysis lifecycle:
**Ask → Prepare → Process → Analyze → Share → Act**

---

# 🧠 Business Problem

Cyclistic’s marketing team believes that long-term growth depends on increasing annual memberships. Financial analysis shows that annual members are significantly more profitable than casual riders.

Instead of targeting new customers, the company wants to:

✔ Understand behavioral differences  
✔ Identify patterns in usage  
✔ Design targeted marketing strategies  

---

# 🗂 Data Preparation (Python)

## 🔹 Raw Data Structure

The dataset was provided as:

- 12 separate CSV files  
- Each file representing one month of trip data  
- Containing ride details such as:
  - ride_id
  - rideable_type
  - started_at
  - ended_at
  - member_casual

---

## 🔹 Data Engineering Process (Python - Pandas)

All data preparation and cleaning was performed using **Python**.

### 1️⃣ Loading & Merging Data

- Used `glob` to load all 12 monthly CSV files
- Appended them vertically using `pd.concat()`
- Created a single consolidated dataset

This ensured a full-year behavioral view.

---

### 2️⃣ Data Cleaning

Performed the following steps:

- Converted `started_at` and `ended_at` to datetime format
- Created `ride_length` (duration of ride)
- Converted duration to minutes
- Removed:
  - Negative ride durations
  - Rides longer than 24 hours (outliers)
- Checked and removed duplicate `ride_id`
- Handled missing values appropriately

---

### 3️⃣ Feature Engineering

Created additional analytical columns:

- `ride_length_minutes`
- `day_of_week`
- `month`
- `hour`
- `day_type` (Weekday vs Weekend)

These columns were essential for behavioral segmentation.

---

### 4️⃣ Exported Clean Dataset

The cleaned and transformed dataset was exported as:

```
cyclistic_cleaned_data.csv
```

This file was then used in Power BI for visualization and analysis.

---

# 📊 Data Visualization & Analysis (Power BI)

Power BI was used to perform descriptive analysis and build interactive dashboards.

---

## 🔹 Measures Created

### Core Measures

```DAX
Total Rides = COUNT(cyclistic_cleaned_data[ride_id])

Avg Ride Length =
AVERAGE(cyclistic_cleaned_data[ride_length_minutes])

Member Rides =
CALCULATE([Total Rides], cyclistic_cleaned_data[member_casual] = "member")

Casual Rides =
CALCULATE([Total Rides], cyclistic_cleaned_data[member_casual] = "casual")
```

---

## 🔹 Additional Calculated Columns (Power BI)

- `Day Number` (for proper weekday sorting)
- `Month Number` (for chronological month sorting)
- `Day Type` (Weekend vs Weekday)

---

# 📈 Dashboard Structure

The dashboard is divided into three structured pages:

---

## 🟢 Page 1 – Behavioral Overview

KPIs:

- Total Rides
- Member Rides
- Casual Rides
- Average Ride Length

Visuals:

- Ride distribution by member type
- Ride count by day of week
- Average ride duration comparison

Purpose:
Identify high-level behavioral differences.

---

## 🟡 Page 2 – Usage Patterns & Trends

Visuals:

- Monthly Ride Trend (Seasonality)
- Hourly Ride Trend (Commute vs Leisure)
- Average Ride Length Trend
- Weekend vs Weekday Comparison

Purpose:
Reveal deeper temporal and seasonal usage patterns.

---

## 🔵 Page 3 – Executive Insights & Strategic Recommendations

### Key Behavioral Insights

- Members demonstrate strong weekday and commute-hour usage patterns.
- Casual riders show significantly higher weekend activity.
- Casual ride duration is nearly double that of members.
- Casual usage spikes sharply during summer months.

---

### Strategic Recommendations

1. Launch targeted weekend-to-membership conversion campaigns.
2. Promote commuter benefits during weekday peak hours.
3. Introduce limited-time summer membership offers to convert seasonal demand into long-term subscriptions.

---

# 📊 Key Findings

✔ Members primarily use bikes for commuting  
✔ Casual riders use bikes for leisure and recreation  
✔ Casual rides are longer in duration  
✔ Seasonal demand strongly affects casual riders  

These insights directly support data-driven marketing strategies.

---

# 🛠 Tools Used

- **Python (Pandas, NumPy)** – Data cleaning & transformation
- **Power BI** – Data modeling, DAX, and visualization
- **GitHub** – Version control & portfolio presentation

---

# 🎯 Business Impact

This project demonstrates:

- End-to-end data analysis workflow
- Data engineering using Python
- BI dashboard design
- Behavioral segmentation
- Business recommendation framing

It showcases the ability to translate raw data into strategic business insights


# 🚀 Conclusion

This analysis successfully answers the core business question:

> How do annual members and casual riders use Cyclistic bikes differently?

The insights generated provide clear direction for targeted marketing strategies aimed at increasing annual memberships.

---

If you found this project interesting, feel free to connect or explore other analytics projects in my portfolio.
