# Data Jobs Analytics Dashboard (2024)

## Project Overview

This project provides a comprehensive analysis of the **2024 US data job market**. It transforms raw job posting data into a fully interactive, dual-page Power BI dashboard that allows users to navigate high-level industry trends and perform granular **Drill-Through** operations on specific roles.

---

## The Problem Solved

Data job seekers often struggle to identify market trends, salary benchmarks, and platform-specific opportunities across fragmented job boards. This dashboard centralizes that information, making it easy to visualize hiring patterns and requirements in real-time.

---

## Dashboard Features

### 1. Global Industry Insights (Main Page)

The primary interface provides a macro-view of the data field:

| Feature | Description |
|---------|-------------|
| **Key Performance Indicators (KPIs)** | Real-time tracking of total job volume (479K), median yearly salary ($113.25K), and median hourly rates ($47.62) |
| **Temporal Trends** | A monthly line chart titled "Jobs Trend in 2024 by Month" identifies peak hiring cycles throughout the year |
| **Salary vs. Hourly Correlation** | A scatter plot analyzes the relationship between yearly and hourly compensation across titles like Machine Learning Engineer and Data Analyst |
| **Market Demand** | A bar chart, "Job Count By Category," ranks roles to show which titles are most prevalent in the current market |

### 2. Job Title Drill-Through (Specialized Page)

Users can select a specific title to unlock a deep-dive analysis:

| Feature | Description |
|---------|-------------|
| **Role Focus** | Detailed breakdown for specific positions |
| **Salary Benchmarking** | A gauge visual displays the range of yearly salaries, highlighting the median |
| **Requirement Analysis** | Interactive donut charts visualize the percentage of postings that allow Work From Home, require a Degree, or offer Health Insurance |
| **Geographic Distribution** | A map visual pinpointing job locations across North America, Europe, and Asia |
| **Platform & Schedule Breakdown** | A bar chart displays the most active job search platforms (e.g., LinkedIn, Indeed), while a treemap categorizes roles by schedule type (Full-time, Contractor, Internship) |

---

## Technical Stack & Logic

- **Tool**: Microsoft Power BI
- **Interactivity**: Cross-filtering enabled between all visual elements for dynamic data exploration
- **Navigation**: Advanced Drill-Through logic implemented to pass context from the main dashboard to specialized job pages
- **Data Source**: Built using a real-world dataset of 2024 US job postings in the data field

---

## Key Metrics at a Glance

| Metric | Value |
|--------|-------|
| Total Job Postings | 479K |
| Median Yearly Salary | $113.25K |
| Median Hourly Rate | $47.62 |

---

## How to Use

1. Open the Power BI dashboard file (`.pbix`)
2. Use the **Main Page** to explore global industry insights and KPIs
3. Click on any job title to **Drill-Through** to the specialized page for detailed analysis
4. Interact with charts and visuals—cross-filtering updates all related visuals automatically

---

## Screenshots

![Dashboard Page 1](/Page%201%20picture.png)

![Dashboard Page 2](/Page%202%20picture.png)

---

## Author

Muhammad Hassan Khan Learned From (Luke Barousse)

---

## License

This project is for educational and analytical purposes.
