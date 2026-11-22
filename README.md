# Socio-Economic Stratification and Lifestyle Risk Factors

A team project analyzing lifestyle risk factors and self-reported barriers to medical care using CDC Behavioral Risk Factor Surveillance System (BRFSS) data. The outcome of interest is `NoDocbcCost`, indicating that cost prevented a respondent from seeing a doctor.

## Research question

How do smoking, physical activity, stress, and income relate to health indicators and reported cost barriers to care? The project uses income-stratified analyses to examine how these associations vary across socioeconomic groups. Because BRFSS is observational survey data, the results describe associations and should not be interpreted as causal effects.

## Analysis

- Exploratory comparisons across lifestyle, stress, and health variables.
- OLS models with interaction terms, including analysis of smoking and physical activity in relation to BMI.
- Logistic regression for classifying groups with elevated risk of reporting a cost barrier.
- Tukey HSD post-hoc comparisons of stress across income groups, with family-wise error control.
- Chi-square tests and regression analyses within income strata.

## Repository contents

- [Analysis notebook](./notebooks/%D7%AA%D7%90%D7%95%D7%A8%D7%99%D7%94_%D7%A1%D7%98%D7%98%D7%99%D7%A1%D7%98%D7%99%D7%AA.ipynb) — data cleaning, analysis, and statistical tests.
- [`requirements.txt`](./requirements.txt) — Python dependencies.
- [`images/`](./images/) — generated comparisons, model tables, and plots.
- [`report/`](./report/) — final project report.
- [`brfss_dataset.zip`](./brfss_dataset.zip) — source dataset used by the notebook; extract it before running the analysis.

## Run

1. Clone the repository and extract `brfss_dataset.zip` in the repository root.
2. Install the dependencies with `pip install -r requirements.txt`.
3. Open the notebook in Jupyter and run its cells in order.

## Team

- Natan Lerner
- Yuval Nerson
