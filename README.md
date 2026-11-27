# Students Scores Analysis
### Statistical Research Report | Mathematics, Probability & Linear Algebra

<p align="center">
  <strong>Exploratory analysis of student academic performance using Python, descriptive statistics, probability, probability distributions, and linear algebra.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white" alt="Python 3.9+" />
  <img src="https://img.shields.io/badge/Analysis-Statistics-6A5ACD" alt="Statistics" />
  <img src="https://img.shields.io/badge/Domain-Education%20Analytics-2E8B57" alt="Education Analytics" />
  <img src="https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white" alt="Jupyter" />
</p>

---

## Project Overview

**Students Scores Analysis** is a mini research project that explores academic performance across a dataset of 5,000 student records. It combines statistical theory with practical Python analysis to examine score distributions, study-time patterns, pass probabilities, and relationships between subjects.

The project is organized into two parts:

- **Theory:** concise explanations of core concepts in descriptive statistics, probability, distributions, and linear algebra.
- **Practical analysis:** calculations, statistical tests, visualizations, and interpretations based on the supplied dataset.

### Research Questions

1. How are student scores distributed, and what do their measures of central tendency and dispersion reveal?
2. What proportion of students pass?
3. How does the observed pass rate differ between students who study more than five hours and those who study five hours or less?
4. How closely do Math, Science, and English scores follow a normal distribution?
5. What do vector norms, the dot product, and the angle between score vectors tell us about Math and Science scores?
6. What additional patterns can be observed through correlation and covariance-matrix eigenvalue analysis?

---

## Repository Structure

```text
Students-Scores-Analysis/
│
├── Students_Scores_Analysis.ipynb
├── Students_Scores_Report.pdf
├── students_scores.csv
├── images/
│   ├── 01_central_tendency_dispersion.png
│   ├── 02_probability_contingency.png
│   ├── 03_math_histogram_normal_curve.png
│   ├── 04_science_skew_kurtosis.png
│   ├── 05_qqplot_english.png
│   ├── 06_vectors_dot_angle.png
│   └── 07_correlation_heatmap.png
├── requirements.txt
└── README.md
```

Running the notebook reproduces the analysis and generates the charts in the `images/` directory.

---

## Dataset

The project uses `students_scores.csv`, a synthetic dataset containing **5,000 student records**. The supplied dataset has no missing values and no duplicate student IDs.

| Column | Description |
|---|---|
| `Student_ID` | Unique student identifier (`S0001` to `S5000`) |
| `Age` | Student age (15–22) |
| `Math_Score` | Mathematics score (0–100) |
| `Science_Score` | Science score (0–100) |
| `English_Score` | English score (0–100) |
| `Hours_Studied` | Study hours (0–12) |
| `Pass_Fail` | Pass indicator: `1` = Pass, `0` = Fail |

> **Dataset note:** The records are AI-generated and are intended for learning and demonstrating analytical methods. Results should not be interpreted as evidence about a real student population.

---

## Analysis Workflow

### Part A — Statistical Theory

The theory section covers:

- Mean, median, and mode
- Variance and standard deviation
- Normal distribution
- Skewness and kurtosis
- Empirical and theoretical probability
- Independent and dependent events
- Bayes' theorem
- Eigenvalues and eigenvectors

### Part B — Practical Analysis

| # | Analysis | Methods |
|---:|---|---|
| 1 | Central tendency and dispersion | Mean, median, mode, range, variance, standard deviation |
| 2 | Probability and study-time comparison | Pass probability, contingency table, conditional probability, chi-square independence test |
| 3 | Distribution analysis | Histogram, fitted normal curve, skewness, kurtosis, Q-Q plot |
| 4 | Linear algebra | Dot product, L1 norm, L2 norm, angle between Math and Science score vectors |
| 5 | Additional analysis | Correlation heatmap and eigenvalues of the score covariance matrix |

---

## Key Findings

The following results are reported by the project notebook.

### Descriptive Statistics and Probability

| Metric | Result |
|---|---:|
| Math score — mean | **65.90** |
| Math score — median | **66** |
| Math score — mode | **66** |
| Science score — range | **74** (26–100) |
| Science score — variance | **134.59** |
| Science score — standard deviation | **11.60** |
| Overall pass probability | **0.6806 (68.06%)** |
| Probability of studying more than 5 hours | **0.5126** |
| Pass probability when study hours > 5 | **0.8572 (85.72%)** |
| Pass probability when study hours ≤ 5 | **0.4949 (49.49%)** |

### Distribution and Linear Algebra Results

| Metric | Result |
|---|---:|
| Science score skewness | **0.19** |
| Science score excess kurtosis | **0.05** |
| English score Q-Q plot | Approximately normal |
| Math–Science dot product (first 5 students) | **21,189** |
| Math vector L1 norm (first 5 students) | **322** |
| Math vector L2 norm (first 5 students) | **147.40** |
| Angle between Math and Science vectors (first 5 students) | **5.39°** |

### Interpretation

- The Math mean, median, and mode are close, indicating that the centre of the observed Math score distribution is similar across these measures.
- The observed pass rate is **68.06%**.
- In this dataset, the pass rate is higher among students reporting more than five study hours: **85.72%**, compared with **49.49%** among students reporting five hours or less.
- Science scores have slight positive skewness (**0.19**) and excess kurtosis close to zero (**0.05**).
- The English score Q-Q plot is reported as approximately linear, which is consistent with an approximately normal distribution.
- The angle between the first five Math and Science score vectors is **5.39°**. This describes those two selected vectors; it should not by itself be generalized to all students.

---

## Visualizations

The notebook produces the following charts. They are included here for quick review.

### 1. Central Tendency & Dispersion

![Central tendency and dispersion](images/01_central_tendency_dispersion.png)

Compares central tendency measures for Math scores and dispersion measures for Science scores.

### 2. Probability & Contingency Table

![Probability and contingency table](images/02_probability_contingency.png)

Shows pass outcomes and the comparison between study-hour groups.

### 3. Math Score — Histogram with Normal Curve

![Math histogram with normal curve](images/03_math_histogram_normal_curve.png)

Visualizes the Math score distribution alongside a fitted Normal curve.

### 4. Science Score — Skewness & Kurtosis

![Science skewness and kurtosis](images/04_science_skew_kurtosis.png)

Summarizes the shape of the Science score distribution.

### 5. English Score — Q-Q Plot

![Q-Q plot of English score](images/05_qqplot_english.png)

Compares observed English score quantiles with theoretical normal quantiles.

### 6. Linear Algebra — Vectors, Dot Product & Angle

![Vectors dot product and angle](images/06_vectors_dot_angle.png)

Illustrates vector operations using the first five Math and Science scores.

### 7. Correlation Heatmap

![Correlation heatmap](images/07_correlation_heatmap.png)

Displays pairwise correlations among the available numerical variables.

---

## Key Takeaways

1. **Study-time association:** Students in the more-than-five-hour group have a higher observed pass rate in this dataset. The chi-square independence test is included in the notebook to examine the relationship between study-time group and pass outcome.
2. **Overall performance:** The dataset's overall pass rate is approximately **68%**.
3. **Score distributions:** The reported descriptive statistics and plots suggest that Math and English scores are approximately normal, while Science scores show only slight positive skewness.
4. **Vector comparison:** The first five Math and Science score vectors form a small angle, indicating similar direction for those selected observations.
5. **Further investigation:** The correlation heatmap and covariance-matrix eigenvalues provide additional ways to examine relationships and structure in the score data.

> **Interpretation caution:** These are descriptive findings from a synthetic dataset. The observed association between study hours and passing does not establish that additional study time causes a higher pass rate.

---


## Tools & Technologies

- **Python 3.9+** — programming language
- **Pandas** — data loading and manipulation
- **NumPy** — numerical operations and linear algebra
- **SciPy** — statistical functions and tests
- **Statsmodels** — statistical analysis and Q-Q plot utilities
- **Matplotlib** — plotting and visualization
- **Seaborn** — statistical charts
- **Jupyter Notebook** — interactive analysis

---

## Project Files

- [`Students_Scores_Analysis.ipynb`](Students_Scores_Analysis.ipynb) — practical notebook with theory, code, charts, and interpretations.
- [`Students_Scores_Report.pdf`](Students_Scores_Report.pdf) — formatted report containing theory and practical results.
- [`students_scores.csv`](students_scores.csv) — dataset used for the analysis.
- [`images/`](images/) — generated visualizations.
- [`requirements.txt`](requirements.txt) — Python dependencies.

---

## Limitations

- The dataset is synthetic and should not be used to make claims about real students or schools.
- The dataset covers 5,000 records, but the source and generation process may not represent a real-world sampling design.
- A statistical association between study hours and pass outcomes does not establish causation.
- The vector angle is calculated using the first five students only and is not a population-level measure.
- Distribution assessments and statistical tests should be interpreted in the context of the dataset and their assumptions.

---

## Author

**Pratik Patil**

GitHub: [@Pratik-Patil-AI](https://github.com/Pratik-Patil-AI)


---

<p align="center">
  <strong>Thank you for exploring this project.</strong><br/>
  If you find it useful for learning statistics, probability, or data analysis, consider giving the repository a star.
</p>
