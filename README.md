# Socio-Economic Stratification and Lifestyle Risk Factors 📊
**Statistical Analysis of Healthcare Access Barriers using CDC BRFSS Data**

Final project for the Statistical Theory course.

## 👥 Project Team
* **Natan Lerner** 
* **Yuval Nerson**

## 📝 Overview
This project analyzes the complex relationship between lifestyle risk factors (such as smoking, physical inactivity, and mental stress indicators) and the existence of financial barriers to accessing medical care (`NoDocbcCost`). The analysis is based on the CDC BRFSS survey data. 

The goal of the research is to neutralize income level as a confounding variable through strict stratification. By utilizing advanced tools from statistical theory, we aim to test significance and demonstrate that lifestyle independently impacts healthcare accessibility, even among established, higher socio-economic strata.

## 🛠️ Tech Stack
The project is written in Python and uses the following libraries for analysis and modeling:
* `pandas`, `numpy` - Data processing and cleaning.
* `statsmodels` - Multiple Linear Regression (OLS) models, hypothesis testing, and significance of interaction terms.
* `scikit-learn` - Building classification models (Logistic Regression), calculating evaluation metrics (ROC-AUC, Precision, Recall).
* `matplotlib`, `seaborn` - Data visualization and plotting.

## 🔬 Methodology & Data Journey
The research is structured progressively and includes 4 main stages:
1. **Exploratory Data Analysis (EDA):** Generating 21 cross-sectional comparisons to verify basic relationships between physiological metrics, mental stress, and lifestyle.
2. **Interactions and Predictive Modeling:** Proving a significant synergistic effect between smoking and physical activity on BMI using an OLS model, and training a logistic regression model to identify risk groups.
3. **Multiple Comparisons (Post-Hoc):** Performing Tukey's HSD test to examine significant differences in stress levels between all possible income pairs, while controlling the Family-Wise Error Rate (FWER).
4. **Income Stratification:** Isolating income brackets (1.0 to 8.0) and running Chi-Square tests and multiple regressions within each layer. The results of this stage prove the shifting dynamics of predictors between lower-income and higher-income populations.

## 📂 Repository Structure
* `brfss_dataset.zip` - The compressed original dataset (CDC BRFSS survey data). **Please extract this zip file before running the notebooks.**
* `notebooks/` - Jupyter Notebooks containing the full research code, data cleaning processes, and the execution of the statistical tests.
* `images/` - Output folder storing all 21 comparisons, OLS tables, and ROC curves.
* `report/` - LaTeX files for the final comprehensive research report.

## 🚀 How to Run
1. Clone the repository to your local environment:
   ```bash
   git clone https://github.com/YuvalNerson/stat-theory-final-project.git
2. Install the required dependencies:
   ```bash
   pip install pandas numpy scikit-learn statsmodels matplotlib seaborn
