# 📊 Student Performance Analysis

## 📌 Project Overview

This project focuses on analyzing student academic performance using Python and popular data analysis libraries.

The goal is to explore student scores, clean the dataset, calculate statistical metrics, identify performance patterns, and visualize the results.

This project demonstrates fundamental data analysis skills, including data preprocessing, exploratory data analysis (EDA), statistical calculations, and data visualization.

## 🛠️ Technologies & Libraries

- **Python** — Programming language
- **Pandas** — Data manipulation and analysis
- **NumPy** — Numerical calculations
- **Matplotlib** — Data visualization
- **Seaborn** — Statistical data visualization
- **Jupyter Notebook** — Interactive development environment

## 📁 Project Structure

```text
Student-Performance-Analysis/
│
├── student_analysis.ipynb
├── student_scores.csv
└── README.md
```

## 🔍 Project Workflow

### 1. Data Loading and Exploration
- Imported the required Python libraries.
- Loaded the dataset using Pandas.
- Explored dataset dimensions and information.
- Generated descriptive statistics using `describe()`.

### 2. Data Cleaning
- Checked for missing values.
- Identified and removed duplicate records.
- Replaced missing subject scores with the mean of each subject.

### 3. Feature Engineering
- Calculated the total score for each student.
- Created a `Result` column:
  - Pass: Total score greater than 150.
  - Fail: Total score less than or equal to 150.

### 4. Exploratory Data Analysis (EDA)
- Calculated average scores for each subject.
- Analyzed academic performance by gender.
- Identified the top 5 students.
- Counted Pass and Fail results.
- Filtered high-performing students (Total > 200).
- Identified students who failed.

### 5. Statistical Analysis with NumPy
Calculated:
- Mean
- Standard deviation
- Median

### 6. Data Visualization

Created four visualizations:

**Average Scores by Subject**
- Bar chart showing average scores in Math, Science, and English.

**Distribution of Total Scores**
- Histogram showing the distribution of students' total scores.
- Added frequency labels above each bar.

**Pass vs Fail**
- Pie chart showing the percentage of students who passed and failed.

**Correlation Matrix**
- Seaborn heatmap showing correlations between Math, Science, and English scores.

## 📈 Key Findings

After data cleaning and preprocessing:

- **100 student records** remained after removing duplicates.
- **94 students passed** the assessment.
- **6 students failed** the assessment.
- **57 students** achieved a total score above 200.

### Average Scores by Subject

| Subject | Average Score |
|---|---:|
| Math | 66.27 |
| Science | 67.22 |
| English | 68.40 |

### Correlation Analysis

| Subjects | Correlation |
|---|---:|
| Math & Science | -0.19 |
| Math & English | -0.023 |
| Science & English | -0.029 |

The correlation analysis shows very weak negative linear relationships between the three subjects in this dataset.

## 🎯 Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Manipulation with Pandas
- Numerical Analysis with NumPy
- Data Visualization
- Statistical Analysis
- Working with CSV files
- Python Programming

## 🚀 How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/Student-Performance-Analysis.git
```

2. Navigate to the project directory:

```bash
cd Student-Performance-Analysis
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Start Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `student_analysis.ipynb` and run the cells.

Make sure `student_scores.csv` is in the same directory as the notebook.

## 📚 What I Learned

Through this project, I practiced working with real-world-style tabular data, handling missing values and duplicates, performing statistical analysis, and creating visualizations to communicate insights.

This project is part of my journey toward becoming a Data Analyst and eventually an AI/ML Engineer.

---

**Author:** Anuar

**Project:** Student Performance Analysis

**Tools:** Python | Pandas | NumPy | Matplotlib | Seaborn