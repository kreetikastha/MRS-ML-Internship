# W01-T02 — Exploratory Data Analysis (EDA)

## Objective

The main goal of this task was to explore the Titanic dataset using Pandas, Matplotlib, and Seaborn. I wanted to understand the data, find useful patterns, and see which factors may have affected passenger survival.

## Work Completed

- Loaded the Titanic dataset using Pandas.
- Checked the dataset structure and looked for missing values.
- Created two histograms to understand the data distribution.
- Created two bar charts to compare survival rates.
- Used a box plot to compare the ages of survivors and non-survivors.
- Created a correlation heatmap to explore relationships between numerical columns.
- Calculated survival rates for different groups using `groupby()`.
- Wrote down five important findings from the analysis.
- Identified three features that could be useful for predicting survival.

## Key Insights

1. **Overall Survival Rate:** Around 38% of passengers survived the disaster.
2. **Survival by Sex:** Female passengers had a much higher survival rate than male passengers.
3. **Survival by Passenger Class:** Passengers in first class had better chances of survival than those in second and third class.
4. **Age and Survival:** The age distribution was different for survivors and non-survivors, suggesting that age may also have played a role.
5. **Survival by Embark Town:** Survival rates were different for passengers who boarded at different towns.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Seaborn
- Google Colab

## Dataset Source

[ Titanic Dataset – DataScienceDojo](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv)

## Conclusion

This task helped me get more familiar with the Titanic dataset and understand how to explore data using Python. By creating different charts and comparing survival rates, I was able to find some interesting patterns in the data.

From my analysis, sex, passenger class, and age seem to be useful features for predicting passenger survival in a future machine-learning model.