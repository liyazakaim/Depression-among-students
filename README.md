# Student Depression Detection — Exploratory Data Analysis (EDA)

## Project Overview
This project presents a comprehensive Exploratory Data Analysis (EDA) conducted for the **Introduction to Data Science** course at **Sapir Academic College** (Department of Data Science). The objective is to investigate demographic, academic, social, financial, and health factors associated with depression among university students, test hypotheses critically, verify conclusion robustness, and derive evidence-based recommendations.

### Core Research Questions
1. **Academic Performance vs. Depression:** Is there a meaningful difference in `CGPA` between students experiencing depression and those who do not, and does this pattern hold across health subgroups?
2. **Social Support & Relationships:** How are having a friend circle (`friend_circle`) and romantic relationship status (`Relationship_status`) associated with student depression rates?
3. **Financial & Socioeconomic Factors:** How do `Family_background` and `Living_style` relate to monthly non-tuition expenses (`Cost_without_study`), and how strongly do financial factors correlate with depression?

---

## Dataset Description
* **Dataset Name:** Student Depression Detection Dataset
* **Source & Link:** [Kaggle — Student Depression Detection Dataset](https://www.kaggle.com/datasets/mkhoirulmustaqim/student-depression-detection-dataset) (uploaded by `mkhoirulmustaqim`)
* **Dimensions:** **4,464 observations** and **13 variables** (4,422 valid observations after removing 42 records with impossible `Current_semester == 0`).
* **Key Variables:**
  * `Gender` (Categorical): Student gender (`Female`, `Male`).
  * `Age` (Numerical): Student age in years (17–28).
  * `Family_background` (Ordinal Categorical): Socioeconomic tier (`Lower Middle class`, `Middle class`, `Rich class`).
  * `Relationship_status` (Categorical): Romantic status (`Single`, `In a Relationship`, `Complicated`).
  * `Marital_status` (Categorical): Legal marital status (`Unmarried`, `Married`, `Separated`).
  * `Living_style` (Categorical): Living arrangement (`Bachelor`, `Family`).
  * `Current_semester` (Numerical): Current academic semester (1–13 after cleaning).
  * `CGPA` (Numerical): Cumulative Grade Point Average on a 4.00 scale (2.25–4.00).
  * `friend_circle` (Binary Categorical): Presence of an active friend circle (`Yes`, `No`).
  * `Health_condition` (Ordinal Categorical): Self-reported overall health (`Good`, `Normal`, `Abnormal`, `Critical`).
  * `Cost_without_study` (Numerical): Monthly living expenses excluding tuition in BDT (0–32,000).
  * `Home_division` (Categorical): Home administrative division in Bangladesh (8 divisions).
  * `Depression` (Binary Target): Whether the student experiences depression (`Yes`, `No`).

---

## Tools and Libraries
* **Language:** Python 3.10+
* **Environment:** Google Colab / Jupyter Notebook
* **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`

---

## Analysis Workflow
1. **Initial Data Exploration:** Audited schema, data types, summary statistics, and unique value counts across all 13 variables.
2. **Data Quality & Cleaning:** Checked for missing values (0 nulls), exact/near duplicates (0 duplicates), and domain anomalies—identifying and removing 42 impossible records where `Current_semester == 0` and verifying minimal impact on summary metrics.
3. **Univariate Descriptive Statistics & Outlier Analysis:** Calculated parametric (Mean, SD, Variance) and non-parametric (Median, Quartiles, IQR) statistics, visualized distributions, and compared **IQR**, **Z-score**, and **MAD** outlier detection methods.
4. **Bivariate & Subgroup Relationships:** Evaluated numerical pairs using Scatter Plots, **Pearson**, **Spearman**, and **Kendall** correlations, compared group distributions, and uncovered subgroup divergence across socioeconomic tiers.
5. **Robustness Testing:** Challenged the GPA–Depression conclusion via outlier removal, median substitution, and stratification by `Health_condition`.
6. **Custom Python Implementation:** Implemented arithmetic mean, population variance, and population standard deviation from scratch using explicit loops and compared outputs against `pandas`.

---

## Key Findings
1. **Health Condition Strongly Separates Depression Prevalence:** Overall depression prevalence is **26.96%**, ranging from **0.0%** (`Good` health) and **4.71%** (`Normal` health) to **54.74%** (`Abnormal` health) and **100.0%** (`Critical` health).
2. **Social Isolation & Single Status Correlate with Higher Depression:** Students without a friend circle report **34.35%** depression vs. **24.06%** for those with friends; `Single` students report **35.96%** depression compared to **11.54%** for students `In a Relationship`.
3. **High-Achieving Burnout Phenomenon:** Depressed students in `Critical` health maintain a high mean CGPA (**3.39**), nearly matching the overall average (**3.41**), showing that academic GPA alone fails to identify students in severe distress.

![Key Findings Summary](figures/key_findings.png)
---

## How to Run
1. Clone this repository or download the project files:
   ```bash
   git clone <your-repository-url>
   cd student-depression-era
   ```
2. Open `analysis.ipynb` in **Google Colab** (or Jupyter Notebook).
3. Ensure `Student_Depression_Dataset.csv` is uploaded to the working directory in Colab (or mounted from `data/Student_Depression_Dataset.csv`).
4. Install standard dependencies if running locally (`pip install pandas numpy matplotlib seaborn`) and run all cells sequentially (`Runtime -> Run all`).

---

## Limitations
* **No Temporal Variable:** The dataset lacks a date/timestamp column, preventing longitudinal analysis of how depression or GPA evolves over time.
* **Cross-Sectional & Observational:** All findings represent statistical associations rather than causal relationships.
* **Self-Report & Label Ambiguity:** Survey responses contain minor logical inconsistencies (e.g., 201 respondents marked as both `Married` and `Single`) and rely on self-reported health and depression categories without clinical diagnostic scales.
