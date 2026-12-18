<div align="center">

# 🔎 GitHub Machine Learning Repositories Analysis

**Collecting, cleaning, storing, querying, and visualizing GitHub repository data**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Data%20Analysis-Pandas-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Matplotlib](https://img.shields.io/badge/Visualization-Matplotlib-11557C)](https://matplotlib.org/)
[![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

</div>

---

## 🎓 Academic Context

This project was developed as part of **Level 3 – Semester 2** of the **Digital Egypt Cubs Initiative (DECI)**, applying data analysis and programming concepts covered throughout the program.

## 📌 Project Overview

This project collects the **100 most-starred GitHub repositories** matching the *machine learning* search query using the GitHub REST API. It then transforms the raw API response into a structured dataset, cleans and prepares the data, stores it in CSV and SQLite formats, and explores it using Pandas and SQL.

The analysis focuses on repository popularity, programming languages, repository creation dates, and other useful repository metrics.

## ✨ Project Workflow & Features

### 1. Data Collection
- Connects to the GitHub Search Repositories API using Python `requests`.
- Retrieves the first 100 repositories matching `machine learning`, sorted by stars in descending order.
- Extracts repository name, owner, primary language, stars, forks, watchers, open issues, creation date, update date, and license.

### 2. Data Cleaning & Preparation
- Checks the dataset for missing values.
- Replaces missing programming languages with `Unknown`.
- Replaces missing licenses with `No License`.
- Checks for duplicate records and removes duplicates.
- Converts repository date fields to datetime format.
- Renames columns to make them easier to work with.

### 3. Data Storage
- Exports the cleaned dataset to `github_projects.csv`.
- Creates SQLite databases and stores the repository data in database tables.
- Reads the saved CSV file again to verify that the dataset was exported correctly.

### 4. SQL & Data Analysis
- Filters repositories by star count.
- Searches repository names using SQL `LIKE`.
- Applies logical operators such as `OR` and `NOT`.
- Sorts repositories by stars and selects the top 10 repositories.
- Calculates the total number of repositories and the average number of stars.
- Groups repositories by programming language using Pandas and SQL aggregate functions.

### 5. Data Visualization
- Creates a horizontal bar chart showing the top 10 most popular repositories.
- Creates a line chart showing repository creation counts by year.
- Uses the visualizations to explore popularity and creation-year patterns in the collected sample.

## 📊 Key Results

The included dataset contains **100 repositories** and **10 columns**.

| Metric | Result |
|---|---:|
| Total repositories | 100 |
| Average stars | 20,835 |
| Top repository by stars | `tensorflow` |
| Stars of the top repository | 197,629 |

### Most Represented Language Groups

The notebook displays language groups containing more than five repositories:

| Language | Repository Count |
|---|---:|
| Python | 30 |
| Unknown | 23 |
| Jupyter Notebook | 19 |
| C++ | 12 |

### Top 10 Most Popular Repositories

![Top 10 Most Popular Repositories](assets/top_10_most_popular_repositories.png)

### Repository Creation Trends Over Time

![Repository Creation Trends Over Time](assets/repository_creation_trends_over_time.png)

## 🛠️ Technologies & Libraries

- **Python** – Main programming language.
- **Pandas** – Data cleaning, manipulation, and analysis.
- **Requests** – Sending requests to the GitHub REST API.
- **SQLite3** – Creating and querying local SQL databases.
- **Matplotlib** – Creating data visualizations.
- **Jupyter Notebook** – Developing and documenting the workflow.
- **SQL** – Filtering, searching, sorting, and aggregating repository data.

## 📁 Project Structure

```text
GitHub_ML_Repositories_Analysis/
│
├── README.md
├── GitHub_ML_Repositories_Analysis.ipynb
├── github_projects.csv
├── github_projects.db
├── repositories.db
├── requirements.txt
│
└── assets/
    ├── top_10_most_popular_repositories.png
    └── repository_creation_trends_over_time.png
```

## ▶️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/x0-Yahia/My_Project.git
cd My_Project
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Notebook

```bash
jupyter notebook
```

Open `GitHub_ML_Repositories_Analysis.ipynb` and run the cells from top to bottom.

The notebook retrieves repository information through the GitHub API, performs the cleaning and analysis steps, saves the dataset, creates the SQLite databases, and generates the visualizations.

## 📂 Dataset Description

The `github_projects.csv` file contains the following columns:

| Column | Description |
|---|---|
| `name` | Repository name |
| `owner` | GitHub account that owns the repository |
| `language` | Main programming language |
| `stars` | Number of stars |
| `forks` | Number of forks |
| `watchers` | Number of watchers |
| `open_issues` | Number of open issues |
| `created_date` | Repository creation date |
| `updated_date` | Date of the latest repository update |
| `license` | Repository license |

## 🔗 Data Source

- [GitHub Search Repositories API](https://docs.github.com/en/rest/search/search#search-repositories)
- [Project Repository](https://github.com/x0-Yahia/My_Project)

---

<div align="center">

**Developed by Yahia Mohamed**  
*Digital Egypt Cubs Initiative (DECI) — Level 3, Semester 2*

</div>
