# SkillMap: Tech Job Market Intelligence & Hiring Trends Dashboard

**Author:** Sonvi Chaudhary
**Tools Used:** Python, BeautifulSoup, SQLite, Pandas, Power BI

---

## Project Overview

SkillMap is a data analytics project designed to analyze technology hiring trends and skill demand across job postings. The project collects job market data through web scraping, processes it using an ETL pipeline, and presents actionable insights through an interactive Power BI dashboard.

The goal is to help aspiring professionals, recruiters, and analysts understand which technical skills are most in demand, how hiring patterns vary across roles, and which competencies offer the greatest career opportunities.

---

## Key Features

### Automated Data Collection

* Built a web scraping pipeline using Python and BeautifulSoup.
* Extracted information from 5,000+ job postings including job title, company, location, and required skills.
* Stored structured data in a SQLite database for analysis .

### ETL Pipeline

* Cleaned and standardized raw job posting data.
* Removed duplicates and handled missing values.
* Created reusable data processing workflows using Pandas.

### Interactive Power BI Dashboard

The dashboard provides insights into:

* Most in-demand technical skills
* Hiring trends across job roles
* Skill gap analysis
* Salary and demand patterns (where available)
* Technology popularity rankings
* Role distribution across industries

---

## Key Insights

* Python, SQL, and Power BI emerged among the most frequently requested skills.
* Data Analyst, BI Analyst, and Data Scientist roles showed significant overlap in skill requirements.
* Several high-demand skills demonstrated strong market demand but relatively lower candidate availability.
* Hiring demand varied considerably across different technical domains and experience levels.

---

## Tech Stack

| Category        | Tools         |
| --------------- | ------------- |
| Programming     | Python        |
| Web Scraping    | BeautifulSoup |
| Data Processing | Pandas        |
| Database        | SQLite        |
| Visualization   | Power BI      |
| Version Control | Git, GitHub   |

---

## Project Workflow

1. Collect job posting data through web scraping.
2. Clean and validate datasets.
3. Load processed data into SQLite.
4. Perform exploratory data analysis.
5. Build interactive Power BI visualizations.
6. Generate hiring trend and skill demand insights.

---

## Dashboard Highlights

* Top Skills Demand Analysis
* Hiring Trend Monitoring
* Skill Gap Identification
* Job Role Distribution
* Market Intelligence Reporting

---

## Future Improvements

* Add automated daily data refresh.
* Expand coverage to additional job portals.
* Integrate salary prediction models.
* Build recommendation systems for skill development.

---

## Repository Structure

```text
data/
scripts/
dashboard/
notebooks/
images/
README.md
```

---

## Author

**Sonvi Chaudhary**

* LinkedIn: https://www.linkedin.com/in/sonvi-chaudhary-263085313
* GitHub: https://github.com/sonvichaudhary07-source
