# Yulu: Hypothesis Testing

## Business problem
Investigate factors associated with shared electric-cycle rental demand, including working day, holiday, season, and weather conditions.

## Tools and concepts
Python, Pandas, NumPy, Matplotlib, Seaborn, SciPy, Hypothesis Testing, t-test, ANOVA, Kruskal-Wallis, Chi-square

## Key findings
- The dataset contains 10,886 rows and 12 columns, with no missing values reported.
- The notebook tests differences in rental demand across working-day and holiday groups.
- It checks normality and equal-variance assumptions before comparing seasonal and weather-group demand.
- The notebook reports statistically significant differences in demand across seasons and weather conditions, while working-day and holiday comparisons are not statistically significant at the stated 5% level.

## Notebook
Open [`analysis.ipynb`](analysis.ipynb) to review the complete analysis, code, visualisations, and conclusions.

## How to run
1. Open `analysis.ipynb` in [Google Colab](https://colab.research.google.com/) or Jupyter Notebook.
2. Install the required Python libraries if they are not already available: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, and `statsmodels` (as needed by the notebook).
3. Make the dataset available at the path used in the notebook, or update the data-loading cell.
4. Run the notebook from top to bottom.

## Dataset notes
The notebook downloads `bike_sharing.csv` using `gdown`. Run in Google Colab or update the download and file path cells for your environment.

## Scope
This repository contains an educational case-study analysis. Findings describe the supplied dataset and should not be interpreted as causal conclusions.
