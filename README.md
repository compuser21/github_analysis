# GitHub Machine Learning Repositories Analysis

**English** | [简体中文](README.zh.md)

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Processing-150458.svg)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243.svg)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![Github](https://img.shields.io/badge/API-GitHub-black.svg)
![Data Cleaning](https://img.shields.io/badge/Focus-Data%20Analysis-red.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)

## 📌 Project Overview

This project analyzes the **100 most starred Machine Learning repositories on GitHub** using data collected directly from the GitHub REST API.

The goal was to explore:

* Popular technologies in Machine Learning
* Repository popularity patterns
* Community engagement
* Ownership structure
* Topic distribution across the ML ecosystem

This project demonstrates practical skills in:

* API data collection
* JSON processing
* Data cleaning
* Feature engineering
* Exploratory Data Analysis (EDA)
* Data visualization

---

## 📂 Dataset

The dataset was collected from the GitHub REST API.

Each repository contains information such as:

* Repository name
* Description
* Creation date
* Programming language
* Stars
* Forks
* Open issues
* Topics
* Repository owner
* Activity indicators

Dataset size:

* 100 repositories
* 16 selected features
* 0 duplicate records

---

## 🛠 Technologies Used

| Tool             | Purpose              |
| ---------------- | -------------------- |
| Python           | Programming          |
| Requests         | API requests         |
| Pandas           | Data manipulation    |
| NumPy            | Numerical analysis   |
| Matplotlib       | Visualization        |
| Jupyter Notebook | Analysis environment |

---

## 🔄 Project Workflow

```text
GitHub API
     ↓
JSON Data
     ↓
Data Cleaning
     ↓
Feature Engineering
     ↓
EDA
     ↓
Visualizations
     ↓
Insights
```

---

## 🧹 Data Cleaning

The dataset was checked for:

* Missing values
* Duplicate records
* Data types consistency

Results:

✅ No duplicate records found

✅ Clean repository metadata

⚠️ Missing values only in the language column

---

## ⚙️ Feature Engineering

Additional metrics were created:

### Repository Age

```python
days_passed
```

Number of days since repository creation.

### Stars per Day

```python
stars_per_day
```

Normalized popularity metric:

```text
stars / repository_age
```

This allows fair comparison between older and newer repositories.

---

## 📊 Exploratory Data Analysis

### Programming Languages

The Machine Learning ecosystem is strongly dominated by Python.

Top languages:

* Python
* Jupyter Notebook
* C++
* JavaScript
* Go

---

### Repository Ownership

Distribution:

* User repositories → 56%
* Organization repositories → 44%

This suggests that both independent developers and organizations play major roles in open-source ML development.

---

### Archived Repositories

Only 5% of repositories have been archived.

This indicates that most highly-starred ML repositories remain actively maintained.

---

### Most Popular Topics

Top recurring topics:

* machine-learning
* deep-learning
* python
* data-science
* tensorflow
* pytorch

These results reflect the dominance of modern AI and deep learning technologies.

---

## 📈 Visualizations

### Top Languages

![Top Languages](graphics/top_languages.png)

---

### Repository Ownership

![Owner Distribution](graphics/owner_distribution.png)

---

### Stars Distribution

![Stars Distribution](graphics/stars_distribution.png)

---

### Stars vs Forks

![Stars vs Forks](graphics/stars_vs_forks.png)

---

### Stars vs Issues

![Stars vs Issues](graphics/stars_vs_issues.png)

---

### Top Topics

![Top Topics](graphics/top_topics.png)

---

## 🔍 Key Insights

### 1. Python Dominates Machine Learning

Python is by far the most commonly used language among the top repositories.

---

### 2. Jupyter Remains Essential

Jupyter Notebook appears in a significant portion of repositories, highlighting its importance for experimentation and research.

---

### 3. Open Source ML Is Not Controlled By Organizations Alone

Individual developers own 56% of repositories.

This demonstrates the strong contribution of the broader developer community.

---

### 4. Most Successful Projects Remain Active

Only 5% of repositories are archived.

Popular ML projects tend to receive long-term maintenance.

---

### 5. Deep Learning Dominates Modern AI Repositories

Topics such as:

* deep-learning
* tensorflow
* pytorch
* neural-network

appear frequently throughout the dataset.

---

### 6. Popular Projects Generate More Community Activity

Correlation between:

```text
Stars ↔ Open Issues
```

equals:

```text
0.64
```

This indicates a moderate-to-strong relationship between popularity and community engagement.

---

## 📁 Project Structure

```text
github-ml-analysis/
│
├── data/
│   └── repos_dataset.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── graphics/
│   ├── top_languages.png
│   ├── owner_distribution.png
│   ├── stars_distribution.png
│   ├── stars_vs_forks.png
│   ├── stars_vs_issues.png
│   └── top_topics.png
│
├── README.md
└── requirements.txt
```

---

## 🎯 Conclusion

The Machine Learning ecosystem on GitHub is heavily centered around Python and deep learning technologies.

Both organizations and independent developers contribute significantly to successful open-source projects.

Repository popularity is closely connected to community engagement, emphasizing the importance of active development and collaboration.

This project demonstrates a complete data analysis workflow, from API data collection to insight generation.

---

## Author
- Li Zhao (compuser21)
- Aspiring Data Analyst / ML Engineer
- Focus: Data Analysis, Machine Learning, and Real-world Data Projects
- [GitHub: @compuser21](https://github.com/compuser21)
