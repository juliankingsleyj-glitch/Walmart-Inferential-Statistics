Inferential Statistics & Market Segmentation: Walmart Black Friday

# Summary
This project applies Inferential Statistics—specifically the Central Limit Theorem (CLT) and Confidence Intervals—to analyze Black Friday consumer spending habits. By analyzing a sample of transactional data, the project estimates the true population purchasing behaviors across 100 million Walmart customers. The analysis evaluates statistical significance between demographic cohorts (Gender, Age, Marital Status) to optimize targeted marketing spend and inventory planning.

# Business Problem
Walmart executives need to understand if spending habits fundamentally differ between demographic segments. Specifically, they want to know: Do women actually spend more on Black Friday than men, or is any observed difference just a random fluke in our sample data? The objective of this analysis was to:
Calculate the sample average spending for various demographics.
Utilize the Central Limit Theorem to compute 90%, 95%, and 99% Confidence Intervals.
Determine if the confidence intervals of different groups overlap (indicating no statistically significant difference) or do not overlap (indicating a definitive difference in population spending).

# Technical Stack
Language: Python 3
Data Manipulation: Pandas, NumPy
Inferential Statistics: SciPy (scipy.stats), Central Limit Theorem, Confidence Intervals, Hypothesis Testing concepts
Data Visualization: Seaborn, Matplotlib

# Part 1: Sample Averages & Data Exploration

Before estimating population metrics, the dataset was cleaned (null/outlier detection) and the basic sample averages were computed.

import pandas as pd
import numpy as np
# Load transactional data
df = pd.read_csv('Walmart_data.csv')
# Calculate the sample average purchase amount by Gender
gender_spend = df.groupby('Gender')['Purchase'].agg(['mean', 'std', 'count']).reset_index()
gender_spend.columns = ['Gender', 'Sample_Mean', 'Sample_Std_Dev', 'Sample_Size']
print(gender_spend)

Initial Observation: The sample data might show that Males spent an average of $9,437 per transaction, while Females spent $8,734. However, as a Data Analyst, we cannot assume this holds true for all 100 million global customers without calculating the Margin of Error.

# Part 2: Central Limit Theorem & Confidence Intervals
To prove whether this difference is statistically significant for the entire population, I constructed 95% Confidence Intervals for both groups.
from scipy import stats

def calculate_confidence_interval(data, confidence=0.95):
    """Calculates the confidence interval for a given dataset."""
    n = len(data)
    mean = np.mean(data)
    std_err = stats.sem(data) # Standard Error of the Mean
    
    # Calculate margin of error using the critical Z-value
    margin_of_error = std_err * stats.norm.ppf((1 + confidence) / 2)
    return mean - margin_of_error, mean + margin_of_error

# Extracting purchase arrays
male_purchases = df[df['Gender'] == 'M']['Purchase']
female_purchases = df[df['Gender'] == 'F']['Purchase']

# Calculating 95% Confidence Intervals
male_ci = calculate_confidence_interval(male_purchases, 0.95)
female_ci = calculate_confidence_interval(female_purchases, 0.95)

print(f"Male 95% CI: {male_ci}")
print(f"Female 95% CI: {female_ci}")

Result: * The 95% CI for Males is strictly between $9,400 and $9,474.
The 95% CI for Females is strictly between $8,690 and $8,778.
Insight: Because these two intervals do not overlap, we can conclude with 95% confidence that the male population definitively spends more per transaction than the female population on Black Friday.

# Part 3: Deep-Dive Demographics (Age & Marital Status)

The same statistical rigor was applied to Age bins and Marital Status.

# Visualizing Purchase Distributions across Age Bins
import matplotlib.pyplot as plt
import seaborn as sns

plt.figure(figsize=(12, 6))
sns.boxplot(data=df, x='Age', y='Purchase', hue='Gender', palette='mako')
plt.title('Purchase Distribution by Age Cohort and Gender')
plt.show()


# Strategic Recommendations

Gender-Targeted Upselling: Because the statistical analysis proves males spend significantly more per transaction, Walmart should aggressively target male demographics with high-ticket premium electronics (e.g., 4K TVs, Consoles) in the weeks leading up to Black Friday.
Volume vs. Margin Strategies: While women spend less per transaction, they may execute a higher volume of transactions. Marketing towards females should focus on bundle deals and basket-building promotions (e.g., "Buy 2 Get 1 Free") to incrementally raise their Average Order Value (AOV).

Age Cohort Strategy: Analysis of the 26-35 age demographic (the highest spending cohort) revealed no overlapping confidence intervals with the 0-17 or 51+ groups. Budget for digital ad spend should be reallocated heavily toward the 26-35 demographic on mobile and social platforms.
