# 📊 HR Analytics — Employee Engagement EDA

An Exploratory Data Analysis (EDA) project on HR employee engagement data sourced from Kaggle. This project analyzes and visualizes key HR metrics to help HR professionals evaluate employee performance, satisfaction, and engagement more effectively.

---

## 📌 Project Overview

Managing employee performance is one of the most challenging responsibilities for HR departments — and it only gets harder as the workforce grows. This project leverages the **HRDataset_v14** to uncover actionable insights around:

- Salary distribution
- Performance scores
- Recruitment sources
- Employee satisfaction
- Departmental engagement
- Termination patterns

---

## 📁 Dataset

| Detail | Value |
|--------|-------|
| **Source** | [Kaggle — HR Analytics Dataset](https://www.kaggle.com/) |
| **File** | `HRDataset_v14.csv` |
| **Rows** | 311 |
| **Columns** | 36 |

---

## 🛠️ Tech Stack

| Library | Purpose |
|---------|---------|
| `pandas` | Data manipulation & analysis |
| `numpy` | Numerical operations |
| `matplotlib` | Data visualization |
| `seaborn` | Statistical visualizations |

---

## 🔍 Analysis Performed

### 🧹 Data Cleaning
- Identified and filled null values
- Removed duplicate records
- Inspected data types

### 📈 Univariate Analysis
- **Top 10 highest salaries** — sorted and extracted
- **Performance Improvement Plan (PIP)** — identified employees needing special attention
- **Absence frequency** — distribution of employee absences
- **Marital status** — 187 unmarried vs. 124 married employees
- **Special projects** — 70 out of 311 employees assigned special projects
- **Employee satisfaction** — rated on a 1–5 scale; most common rating is **3**
- **Recruitment sources** — Indeed, LinkedIn, and Google Search are top channels

### 📊 Multivariate Analysis
- **Salary vs. Department** (Boxplot) — Executives earn the most; Production has the lowest salaries
- **Engagement Survey by Position** (Barplot)
- **Marital status by Gender** (Countplot)
- **Average engagement score by Department** (GroupBy)
- **Total absences + avg engagement per Department** (GroupBy + Aggregation)
- **Termination count + avg satisfaction by Department**
- **Median salary by Gender**
- **Max absences by Department**
- **Special projects count + avg absences by Gender**
- **Max salary + min days late by Position**
- **Earliest and latest hire dates per Manager's team**

---

## 💡 Key Insights

- **Indeed** is the most common recruitment source, followed by LinkedIn and Google Search.
- **Executive** roles command the highest salaries; **Production** staff earn the least.
- Most employees rated their satisfaction at **3 out of 5**.
- **70 employees** are assigned to special projects out of 311 total.
- The performance trend shows most employees fall in the **Fully Meets** category.

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn
```

### Run the Notebook

```bash
jupyter notebook EDA_HR-analytics-employees-engagement.ipynb
```

> Make sure `HRDataset_v14.csv` is in the same directory as the notebook.

---

## 📂 Project Structure

```
├── EDA_HR-analytics-employees-engagement.ipynb   # Main analysis notebook
├── HRDataset_v14.csv                              # Dataset (download from Kaggle)
└── README.md                                      # Project documentation
```

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to change.

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).
