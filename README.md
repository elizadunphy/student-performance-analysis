# 📊 Student Performance & Educational Analytics

## 📌 Overview

An educational analytics project exploring student academic outcomes using Python. The analysis examines relationships between assessment results, study habits, attendance, previous academic failures and family background.

The project demonstrates how educational data can be prepared, analysed and presented to support academic performance reporting, programme coordination and quality enhancement. It is an independent portfolio project based on publicly available secondary-school data, not institutional data from RCSI or ATU.

---

## 📁 Dataset

| Dataset information | Details |
| --- | --- |
| Source | UCI Machine Learning Repository |
| Dataset | Student Performance – Portuguese language |
| Context | Two secondary schools in Portugal |
| Student records | 649 |
| Variables | 33 |
| Primary outcome | Final grade (G3), measured on a 0–20 scale |
| Licence | CC BY 4.0 |

Source: Cortez, P. (2008). *Student Performance* [Dataset]. UCI Machine Learning Repository. [https://doi.org/10.24432/C5TG7T](https://doi.org/10.24432/C5TG7T).

[Dataset and variable documentation](https://archive.ics.uci.edu/dataset/320/student+performance)

---

## 🔍 Analysis Objectives

- Examine the distribution of final assessment results.
- Explore the relationship between study time and academic performance.
- Examine attendance patterns and final grades.
- Assess associations between previous academic failures and final results.
- Explore variation in outcomes by parental education.
- Compare earlier assessment grades with final grades.

## 🧰 Tools & Technologies

Python · Pandas · NumPy · Matplotlib · Seaborn · Google Colab

## 🛠️ Methodology

1. Import the semicolon-delimited dataset into a Pandas DataFrame.
2. Inspect data structure, variable types and completeness.
3. Generate descriptive statistics and grouped summaries.
4. Explore relationships through charts and a correlation heatmap.
5. Interpret the findings and consider their application to educational reporting.

---

## 📈 Key Findings

| Indicator | Result |
| --- | ---: |
| Student records | 649 |
| Mean first-period grade (G1) | 11.40 / 20 |
| Mean second-period grade (G2) | 11.57 / 20 |
| Mean final grade (G3) | 11.91 / 20 |
| Median final grade | 12 / 20 |
| Mean recorded absences | 3.66 |

- Earlier assessment grades show the clearest positive associations with final results among the variables compared in the correlation heatmap.
- Students reporting more study time tend to have modestly higher average grades.
- Students with prior academic failures have lower average final grades than those with none.
- Attendance alone does not consistently explain differences in final grades.
- Average results vary across parental education categories; these differences should be interpreted cautiously.

These findings are descriptive and do not establish causal relationships.

---

## 📊 Analysis & Visualisations

### Distribution of Final Grades
![Distribution of final grades](images/histogram_final_grades.png)

### Final Grades by Parental Education
![Final grades by parental education](images/parental_education_bar.png)

### Final Grades by Study Time
![Final grades by study time](images/studytime_boxplot.png)

### Average Final Grade by Study Time
![Average final grades by study time](images/studytime_average_bar.png)

### Absences vs Final Grades
![Absences and final grades](images/absences_vs_grades_scatter.png)

### Correlation Between Variables
![Correlation heatmap](images/correlation_heatmap.png)

---

## 🎓 Application to Educational Reporting

The approach could be adapted to academic reporting in higher and professional education, including assessment trends, cohort-level performance monitoring, programme evaluation and evidence-informed student support. A comparable institutional implementation would require relevant local data, appropriate permissions and validation.

## 🔐 Data Governance & Limitations

- The source dataset is publicly available and contains no direct student identifiers. No attempt is made to identify individuals.
- Use aggregate reporting and avoid drawing individual-level conclusions from demographic or family background characteristics.
- Results from two Portuguese secondary schools cannot be assumed to represent higher education or medical training populations.
- Earlier assessment grades are only available after those assessments have taken place; the analysis is not an early prediction model.
- Associations are not evidence of causation. No predictive model or intervention effectiveness assessment is included.

---

## 📄 Project Files & Reproducibility

- [Python analysis notebook](student_performance_analysis.ipynb)
- [Original project summary](student_performance_analysis_summary.pdf)
- [Chart images](images/)

To reproduce the existing notebook:

1. Download the Student Performance dataset from UCI and extract `student-por.csv` (the Portuguese language dataset).
2. Save a copy as `student_performance_data.csv` in the notebook's working directory, matching the filename expected by the existing code.
3. Open the notebook in Google Colab or Jupyter with Python, Pandas, NumPy, Matplotlib and Seaborn installed.
4. Run all cells in order and compare the results with the saved outputs.

---

**Elizabeth Dunphy** | [Professional Portfolio](https://elizadunphy.github.io/)
